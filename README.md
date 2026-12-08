# CompEval – Évaluer par compétences en EPS

Application de l'ensemble **MesAppsEPS Prof** : créer ses propres grilles d'évaluation par compétences et évaluer les élèves d'un simple clic.

Adresse : https://vinztoc.github.io/CompEval_EPS/

Thème : couleurs du logo (bleu roi `#025198`, bleu nuit `#012953`, orange `#fc8e01`, doré `#f5bd22`, cyan `#67d8fd`).

## Fonctionnement
1. **Mes grilles** : créer une grille en choisissant le nombre de **compétences** (lignes) et de **niveaux** (colonnes), puis saisir les indicateurs de réussite dans chaque case.
   - Couleur de chaque colonne (niveau).
   - Barème au choix :
     - **% du total** : chaque compétence vaut un nombre de points, chaque niveau rapporte un pourcentage de ces points ;
     - **Points** : chaque niveau rapporte un nombre de points (réglé pour toute la colonne, ajustable case par case).
   - Note ramenée sur une valeur choisie (ex. /20) et arrondi (0,1 · 0,25 · 0,5 · 1).
   - Dupliquer, exporter / importer une grille (.json) pour la partager avec des collègues.
2. **Évaluer** : choisir la grille, la classe et la date, puis cliquer sur la case du niveau atteint par l'élève (un second clic annule). Statut Présent / Absent / Dispensé, commentaire facultatif, navigation élève précédent / suivant.
3. **Transfert vers SuiviProf EPS** : bouton « ➡️ Transférer vers SuiviProf » ; les évaluations de la classe/du groupe à la date choisie sont écrites dans la séance de même date du carnet SuiviProf (même navigateur, même adresse vinztoc.github.io), dans une colonne « Grille CompEval ». Absents/dispensés → colonnes Appel/Dispense si vides. Séance créée si un cycle couvre la date.
   Sens inverse : une évaluation saisie dans SuiviProf (colonne « Grille CompEval ») est recopiée dans CompEval à la date de la séance (grille ajoutée si besoin), puis enregistrée dans MesAppsEPS Prof par CompEval (liste `pendEPS`).
4. **Changer la date d'une séance** : bouton « 📅 Changer la date » sous la date ; les évaluations de la séance sont déplacées vers la nouvelle date (CompEval + MesAppsEPS Prof).
   **Supprimer une séance** : bouton « 🗑 Supprimer la séance » sous les dates ; efface les évaluations de la séance dans CompEval et dans MesAppsEPS Prof.
5. **Résultats** : tableau de la classe (niveau par compétence, note, %), répartition des niveaux par compétence, moyenne, export .xlsx et impression.

## Intégration à MesAppsEPS Prof (eps-core.js v2.4)
- Identifiant d'application : `compeval`.
- Élèves : `EPS.all()` ; si la base est vide, bouton « Charger la liste » (`EPS.importFile`, .xlsx ou .csv de MesAppsEPS Prof).
- Enregistrement en mode « lignes » : une ligne par élève, par grille et par date, mise à jour à chaque clic (`EPS.setExt('compeval', id, {lignes})`). Colonnes : `Date`, `Évaluation`, `Activité`, `Statut`, `1. <compétence>` … (nom du niveau atteint), `Note`, `Sur`, `Réussite`, `Items évalués`, `Commentaire`.
- Export : `EPS.exportXLSX({ids, apps:['compeval']})` → feuille `compeval` du classeur MesAppsEPS Prof.
- Les saisies déjà présentes dans MesAppsEPS Prof (autre appareil, fichier compilé importé) sont reprises automatiquement dans CompEval.

Les définitions de grilles sont conservées dans le navigateur (localStorage). Aucune donnée n'est envoyée sur Internet.

## Images dans les cases
Bouton « 🖼 Image » dans chaque case de l'éditeur : l'image (réduite à 240 px, WebP/JPEG) est stockée dans `items[i].img[j]` (data URL). Elle s'affiche au-dessus du texte, ou seule si le texte est vide. Les images ne sont pas copiées dans SuiviProf EPS (mémoire).

## Saisies des élèves (AutoCompEval)
L'appli élève AutoCompEval affiche un QR code (module QRX, `biblio-qr.js`) : `{app:'autocompeval', type:'resultats', v:1, grilles:[…], res:[{gi,date,mode:'auto'|'obs',cible,obs,c,com}]}`.
Bouton « 📷 QR élève » → élève reconnu par nom/prénom/classe (sinon choix dans la liste) → rangé dans `S.ext[grille][date][élève]` (à part des évaluations du professeur), « ↩ Reprendre » pour l'adopter.
Une grille partagée depuis CompEval porte `grille.ref` (identifiant d'origine) : AutoCompEval la renvoie avec les résultats.

