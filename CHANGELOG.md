# Journal des versions

Versionnage semantique (MAJEUR.MINEUR.CORRECTIF) :
- **MAJEUR** : changement incompatible (comportement, fichiers ou options supprimes) ;
- **MINEUR** : nouvelle fonctionnalite compatible ;
- **CORRECTIF** : correction sans nouvelle fonctionnalite.

La version et la date sont definies dans `NetIfaceSwitch.Core.ps1` (`$NisVersion`, `$NisReleaseDate`) et rappelees dans `CHOIX_RESEAU.ps1` (`$appVersion`) ; les deux doivent etre identiques. Elles sont affichees en haut a droite de la fenetre (date puis version).

## 1.5.3 - 2026-11-29
- Vue Simple : note rappelant que l'icone reseau de la barre des taches n'indique pas la connexion utilisee pour Internet.

## 1.5.2 - 2026-11-29
- La fenetre ne reste plus toujours au-dessus des autres : elle s'ouvre au premier plan, puis se comporte normalement.

## 1.5.1 - 2026-11-29
- Date et version affichees en noir (au lieu de gris).

## 1.5.0 - 2026-11-29
- Vue Simple : la colonne Type est remplacee par une icone (Wi-Fi, cable, autre) a gauche du nom ; la colonne s'appelle desormais « Connexion et raccordement ». Le type reste indique dans l'infobulle.
- Liste dessinee par l'application : couleurs de fond sans marge blanche, ligne selectionnee encadree en bleu (ses couleurs de statut restent visibles).

## 1.4.1 - 2026-11-29
- Affichage de la version : la date est placee avant la version (*29/11/2026 · v1.4.1*).

## 1.4.0 - 2026-11-29
- Vue Simple : deux colonnes de statut, en majuscules et en gras, avec une infobulle explicative :
  - **Carte reseau** : CONNECTEE (vert), DECONNECTEE, DESACTIVEE ou NON BRANCHEE (rouge) ;
  - **Statut** (acces evalue par Windows, si la carte est connectee) : INTERNET (vert), RESEAU LOCAL ou SANS RESEAU (orange).
- L'actualisation automatique se declenche aussi quand l'acces Internet d'une connexion change.

## 1.3.0 - 2026-11-29
- Versionnage semantique, version et date affichees dans la fenetre.
- Verification au demarrage : `CHOIX_RESEAU.ps1` et `NetIfaceSwitch.Core.ps1` doivent etre de la meme version, sinon l'application refuse de demarrer en indiquant les deux versions.

## 1.2.1 - 2026-11-29
- Actualisation automatique : nouvelles relectures 3 s et 10 s apres un changement (Windows publie routes et etats avec un decalage), relecture complete toutes les 30 s.
- Une cellule restee en edition dans l'onglet Avance ne bloque plus l'actualisation de l'onglet Simple.

## 1.2.0 - 2026-11-29
- Actualisation automatique des vues quand l'etat reseau change ; bouton *Actualiser la liste* retire.

## 1.1.0 - 2026-11-29
- Detection de la mise en veille du Wi-Fi quand un cable est branche (strategie Windows `fMinimizeConnections`) : bandeau, bouton *Autoriser les connexions simultanees*, rappel de redemarrage, etat et bouton dans l'onglet Avance.
- Liste de la vue Simple : etat en majuscules et en gras, fond vert (connectee) ou rouge (non connectee).

## 1.0.0 - 2026-11-15
- Vue Simple (classement de N interfaces) et vue Avance (tous les parametres par interface).
