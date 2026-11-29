# Gestionnaire de Priorite Reseau (IPv4)

Utilitaire PowerShell pour choisir l'ordre dans lequel Windows utilise vos interfaces reseau (ex: **Wi-Fi** avant **Ethernet**, puis le dock USB...) en modifiant les metriques d'interface et de route.

L'application a deux vues (onglets) :
- **Simple** (par defaut) : vous classez les interfaces, l'application calcule et applique les metriques pour toutes.
- **Avance** : vous reglez chaque parametre, interface par interface.

| Vue Simple | Vue Avance |
|------------|------------|
| ![Vue Simple](docs/screenshots/vue-simple.png) | ![Vue Avance](docs/screenshots/vue-avance.png) |

---

## Prerequis

### 1. Droits Administrateur (Obligatoire)
Le script doit etre execute en tant qu'administrateur. Il demandera automatiquement l'elevation si necessaire.

### 2. Fichiers
Gardez ces fichiers dans le **meme dossier**, et copiez-les **toujours ensemble** (meme version) : sinon l'application refuse de demarrer et indique les deux versions trouvees.
- `CHOIX_RESEAU.ps1` : l'application (interface graphique)
- `NetIfaceSwitch.Core.ps1` : la logique (calcul des metriques, application, sauvegarde)
- `RESET_RESEAU.ps1` : remise a zero sans interface graphique

### 3. Creation du Raccourci
1. Clic-droit sur le bureau > **Nouveau** > **Raccourci**.
2. Entrez la cible suivante (adaptez le chemin si necessaire) :
    ```
    powershell.exe -WindowStyle Hidden -ExecutionPolicy Bypass -File "CHOIX_RESEAU.ps1"
    ```
    Ajoutez `-Vue Avance` a la fin pour ouvrir directement la vue Avance.
3. Nommez-le **"Gestionnaire Reseau"**.
4. Clic-droit sur le raccourci > **Proprietes** > **Avance** > cochez **Executer en tant qu'administrateur**.

---

## Vue Simple : choisir l'ordre des connexions

La vue Simple ne montre aucun reglage technique : juste vos connexions, dans l'ordre ou Windows doit les utiliser.

1. Lancer l'application : la liste affiche vos connexions (colonne **Connexion et raccordement** : nom, precede d'une icone Wi-Fi, cable ou autre) et deux colonnes d'etat :

   | Carte reseau | Signification | | Statut (si la carte est connectee) | Signification | |
   |--------------|---------------|-|------------------------------------|---------------|-|
   | **CONNECTEE** | cable branche ou Wi-Fi associe | vert | **INTERNET** | acces a Internet verifie par Windows | vert |
   | **DECONNECTEE** | cable debranche ou Wi-Fi non connecte | rouge | **RESEAU LOCAL** | adresse et passerelle, sans acces a Internet | orange |
   | **DESACTIVEE** | carte desactivee dans Windows | rouge | **SANS RESEAU** | pas d'adresse IP utilisable | orange |
   | **NON BRANCHEE** | carte absente (dock, adaptateur USB...) | rouge | | | |

   Le reste de la ligne prend la couleur d'ensemble (vert : Internet, orange : connectee sans Internet, rouge : carte non connectee). Une infobulle sur la ligne rappelle la signification. Windows peut mettre quelques secondes a confirmer l'acces a Internet apres une connexion ; l'affichage se met a jour tout seul.
2. Mettre en haut la connexion a utiliser en priorite :
   - glisser-deposer une ligne sur une autre,
   - ou boutons **Monter** / **Descendre** (raccourcis Alt+M / Alt+D),
   - ou clavier : selectionner une ligne puis **Ctrl+Haut** / **Ctrl+Bas**.
3. Cliquer sur **Appliquer cet ordre** et confirmer.
4. Une phrase indique par quelle connexion passe Internet (ex: *Internet passe par « Wi-Fi », comme prevu par votre ordre*). Le bouton **Verifier la connexion Internet** fait un vrai test. Une note rappelle que l'icone reseau de la barre des taches, elle, n'est pas fiable pour le savoir.

- Une connexion **non connectee** ou **non branchee** (dock debranche...) garde sa place : elle reprend son rang des qu'elle revient. **Retirer de la liste** supprime une connexion non branchee dont vous ne vous servez plus.
- L'ordre est memorise et reaffiche au prochain lancement.
- **Revenir au choix automatique de Windows** annule tout : Windows choisit de nouveau lui-meme, et l'ordre est oublie.
- En cas de probleme, tout est remis comme avant ; les details techniques sont dans l'onglet **Avance** (journal).

### Cable et Wi-Fi branches en meme temps

Par defaut, Windows **limite les connexions simultanees** : des qu'un cable Ethernet relie a Internet est branche, il met le Wi-Fi en veille (il reste affiche *Connecte* mais ne recoit plus le trafic), **quelles que soient les metriques**. Sans correction, un Wi-Fi place avant le cable n'est donc utilise que lorsque le cable est debranche.

- Quand une connexion Wi-Fi est classee avant une connexion cable, la vue Simple affiche un bandeau jaune et propose **Autoriser les connexions simultanees**.
- Ce bouton ecrit la strategie Windows `fMinimizeConnections = 0` (cle `HKLM\SOFTWARE\Policies\Microsoft\Windows\WcmSvc\GroupPolicy`), apres confirmation.
- **Un redemarrage est necessaire** (menu Demarrer > *Redemarrer* : *Arreter* avec le demarrage rapide ne suffit pas). Tant qu'il n'a pas eu lieu, le bandeau le rappelle, meme apres avoir ferme et rouvert l'application.
- L'onglet **Avance** affiche l'etat du reglage et permet de **retablir le defaut Windows** (la valeur est supprimee).
- Sur un PC d'entreprise, une strategie de groupe du domaine peut reimposer une autre valeur.
- Equivalent manuel : `gpedit.msc` > Configuration ordinateur > Modeles d'administration > Reseau > Windows Connection Manager > *Reduire le nombre de connexions simultanees a Internet ou a un domaine Windows* > Active, option *0 = Autoriser les connexions simultanees*.

### Comment ca marche (details techniques)

L'ordre est traduit en metriques pour toutes les connexions classees :

| Rang | Metrique d'interface | Metrique de route (0.0.0.0/0) | Metrique totale |
|------|----------------------|-------------------------------|-----------------|
| 1    | 10                   | 0                             | **10**          |
| 2    | 20                   | 10                            | **30**          |
| 3    | 30                   | 20                            | **50**          |
| N    | 10 x N               | 10 x (N - 1)                  | **20 x N - 10** |

- Windows utilise la route dont la **metrique totale** (interface + route) est la plus petite : les totaux sont strictement croissants et espaces de 20, donc la 1re connexion disponible est toujours utilisee, puis la suivante, etc.
- Une connexion non connectee recoit quand meme ses metriques ; une connexion non branchee garde son rang sans etre modifiee.
- Options de la vue Simple (onglet **Avance**, en haut) :
  - **inclure les cartes virtuelles** : ajoute VPN, Hyper-V/WSL... a la liste (sinon elles ne sont pas modifiees) ;
  - **meme ordre pour IPv6** (coche par defaut) : la metrique d'interface IPv6 recoit la meme valeur (10, 20, 30...).
- L'ordre est enregistre dans `%APPDATA%\network-iface-switch\order.json` ; les connexions sont reconnues par leur identifiant (GUID), meme renommees.
- Revenir au choix automatique = toutes les interfaces en metrique automatique (IPv4 et IPv6), metriques de route par defaut a 0, ordre oublie. Le script `RESET_RESEAU.ps1` fait la meme chose en standalone.

---

## Vue Avance : tous les parametres

Le tableau affiche une ligne par interface (cocher **Toutes les cartes** pour voir aussi les cartes virtuelles). Le journal des actions est affiche en bas de cet onglet.

| Colonne | Role |
|---------|------|
| Metrique auto | Cochee : Windows calcule la metrique selon le debit. Decochee : la valeur saisie est utilisee. |
| Metrique interface (IPv4) | 1 a 9999 (modifiable si "Metrique auto" est decochee). |
| Metrique route 0.0.0.0/0 | Metrique de la route par defaut de la carte (0 a 9999). Vide et grisee si la carte n'a pas de route par defaut (deconnectee). |
| Total effectif | Metrique d'interface + metrique de route : c'est cette valeur que Windows compare. |
| IPv6 active | Active/desactive IPv6 sur la carte. |
| Metrique IPv6 | Vide = automatique, sinon 1 a 9999. |

- Les lignes modifiees sont surlignees en jaune ; rien n'est applique avant d'avoir clique sur un bouton.
- **Appliquer la ligne** : applique uniquement la ligne selectionnee.
- **Appliquer tout** : applique toutes les lignes.
- **Forcer la ligne en priorite** : ancien mode "une seule interface prioritaire" (10 + 0 pour la ligne, 1000 + 1000 pour les autres cartes physiques).
- **Reinitialiser (automatique)** : comme *Revenir au choix automatique de Windows* dans la vue Simple.
- Le cadre **Etat actuel des routes** liste les routes par defaut de la plus prioritaire a la moins prioritaire (interface + route = total), et l'interface utilisee vers Internet.
- Les boutons **(i)** expliquent les metriques et l'IPv6.

### IPv6
Desactiver l'IPv6 peut aider a forcer la priorite car Windows utilise parfois l'IPv6 pour router le trafic, contournant les metriques IPv4. Le changement est fait au clic sur **Appliquer** (et non plus immediatement au clic sur la case).

---

## Securite des modifications

- **Validation complete avant d'appliquer** : toutes les valeurs de toutes les interfaces sont verifiees (nombres, limites, interface toujours presente...) ; s'il y a une erreur, rien n'est modifie.
- **Confirmation** : la liste exacte des modifications est affichee avant d'appliquer. Seules les valeurs qui changent sont modifiees.
- **Pas de configuration a moitie appliquee** : si une modification echoue, toutes celles deja faites sont annulees (retour aux valeurs d'origine) et un compte rendu par interface est affiche.
- **Journal** : chaque action (et son resultat) est affichee dans le cadre Journal (onglet Avance).

---

## Version
La date et la version sont affichees en petit, en noir, en haut a droite de la fenetre (ex. *29/11/2026 · v1.5.3*). Le detail des versions est dans [CHANGELOG.md](CHANGELOG.md) (versionnage semantique).

---

## Mode apercu
`CHOIX_RESEAU.ps1 -Apercu` ouvre l'application en lecture seule, sans demander l'elevation (boutons de modification desactives). Pratique pour consulter l'etat ou faire une capture d'ecran.

---

## Tests (developpeurs)
La logique (`NetIfaceSwitch.Core.ps1`) est testee avec Pester 5, les cmdlets reseau etant simulees (aucune modification du systeme) :
```
Install-Module Pester -MinimumVersion 5.5 -Scope CurrentUser
Invoke-Pester ./tests
```
Fonctionne sous Windows PowerShell 5.1 et PowerShell 7 (y compris Linux).

---

## Notes techniques
- **Metrique IP** : plus le chiffre est **bas**, plus la connexion est **prioritaire**.
- **Metrique totale** = metrique d'interface + metrique de route. Les deux sont modifiees par le script.
- **Compatibilite** : Windows 10/11, Windows PowerShell 5.1, sans dependance externe. Seul le bouton Tester envoie un ping (8.8.8.8).
- **Icone Windows 11** : l'icone du system tray ne reflete pas le routage reel. C'est un comportement normal.
- **Fins de ligne** : le fichier `.gitattributes` force les fins de ligne Windows (CRLF) pour les `.ps1` et `.md`.
