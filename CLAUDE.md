# Notes pour Claude — dépôt « appsmobile »

Lis ce fichier, puis le `NOTES.md` du dossier de l'appli concernée, avant toute modification.

## À propos de ce dépôt
- Petites applis web pour téléphone (Android), une par dossier : `nom-de-l-appli/index.html`.
- Publiées avec **GitHub Pages**, depuis la branche **`master`**, dossier `/ (root)`.
  Adresse d'une appli : `https://nadeemils-coder.github.io/appsmobile/<dossier>/`.
  La racine `…/appsmobile/` n'a volontairement pas de page (404).
- Une branche `main` existe en double (créée par erreur) : ne pas l'utiliser, toujours pousser sur `master`.

## Façon de travailler avec la propriétaire du dépôt
- Toujours répondre **en français**, simplement : elle n'est pas à l'aise avec GitHub et le déploiement.
- **Proposer avant de faire** quand elle le demande (« propose-moi d'abord »).
- Après chaque changement : tester, pousser sur `master`, puis lui dire en une ou deux phrases ce qui a changé.
- **À chaque évolution visible d'une appli**, ajouter une entrée EN HAUT de son `CHANGELOG` (nouveau numéro de version, date, phrases courtes qui s'adressent à l'élève en la tutoyant). Elle s'affichera toute seule à l'ouverture.
- Commits signés `nadeemils-coder <nadeemils-coder@users.noreply.github.com>`.

## Règles de confidentialité (le dépôt est public)
- **Aucune donnée personnelle** dans le dépôt : pas de nom de famille, prénom d'enfant, école, ville, adresse e-mail.
- Pas de service extérieur : pas de Google Fonts, pas de statistiques, pas de publicité, pas de serveur.
  Les données des utilisatrices restent dans le navigateur du téléphone (localStorage).
- Chaque page garde `<meta name="robots" content="noindex, nofollow">`.

## Applis
- `english-quest/` : jeu pour apprendre l'anglais (collège → lycée). Voir `english-quest/NOTES.md`.
