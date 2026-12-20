# English Quest — notes de conception

Jeu pour apprendre l'anglais sur téléphone, pensé pour une élève de 4e qui apprend vite.
Il doit rester **évolutif** : on ajoute du contenu et des modes au fil des échanges.

## Fichiers
| Fichier | Rôle |
|---|---|
| `index.html` | Toute l'appli (HTML + CSS + JS + données), un seul fichier, sans bibliothèque |
| `sw.js` | Mode hors ligne : réseau d'abord, copie en cache si pas de réseau |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | Installation comme une appli (plein écran, icône) |

Le manifeste et le service worker ne sont activés que sur `*.github.io` (et `localhost` pour les tests).
À chaque changement de la liste de fichiers dans `sw.js`, monter `CACHE` (`english-quest-v2`, …).

## Principes
- Tout le texte est en français et **s'adresse directement à l'élève (tutoiement)**. Interface au féminin (Débutante, Exploratrice…).
- Les listes vont **du plus utile au quotidien vers le plus rare**.
- Polices du téléphone uniquement (`--fd`, `--fb`). Aucun appel réseau extérieur.
- Réponses à variantes (`got/gotten`, `learnt/learned`) : `okVar()` accepte une variante, ou plusieurs séparées par `/`, `,`, `ou`, `or`. L'affichage utilise `fmt()` (« got ou gotten »).
- Voix : `say()` utilise `AndroidTTS` (ancien projet APK) sinon `speechSynthesis` en `en-GB`.
- Sauvegarde doublée : `save()` écrit aussi `englishquest_v2_secours`. Au chargement, si la sauvegarde principale est vide ou illisible, la copie de secours est reprise ; une sauvegarde illisible est mise de côté, jamais écrasée.
- **Attention** : l'aperçu dans Claude (lien claude.ai) et l'adresse GitHub ont chacun leur propre sauvegarde ; seule l'adresse GitHub compte pour l'élève.
- Progression dans `localStorage`, clé `englishquest_v2`. **Ne jamais changer la clé** sans le demander :
  ça remet la progression à zéro (on l'a fait une fois volontairement, v1 → v2).

## Thèmes (accueil)
1. **Verbes irréguliers** — `VERBS` : 6 niveaux (5e → Terminale), 152 verbes `[base, prétérit, participe, français]`
   (variantes avec `/`). `SENT` : phrases à compléter (verbes des niveaux 1 à 3), **sans indiquer le temps**.
   `TRAPS` : verbes pièges (fall/feel, bring/buy, lie/lay…). Modes : flashcards, quiz (question « 3 formes »
   = 2 cases prétérit + participe), chrono 60 s.
2. **Phrasal verbs** — `PHRASAL` : 6 niveaux × 20 `[pv, sens, "complément|pronom", séparable 0/1, [[forme, phrase]…]]`.
   Questions : sens, phrase à compléter, particule, verbe conjugué, place du pronom. Réponses écrites dès le niveau 3.
   `PTRAPS` : pièges. Familles (`famMap`) par verbe, sur les niveaux débloqués.
3. **Vocabulaire en images** — `THEMES` : 12 thèmes × 3 niveaux (tous les jours / collège / lycée), 470 mots
   `[emoji ou "", anglais (variantes /), français]`. Le thème « Ma journée » (routine : get undressed,
   put on your pyjamas…) est en premier. Modes : quiz (image, écoute, dictée, lettres mélangées), chrono, memory.
   Spéciaux : Mes mots de la semaine (`S.my`), Pendu, Faux amis (`FAUX`), Pluriels irréguliers (`PLUR`).
4. **Phrases du quotidien** — `SITUATIONS` : 7 situations, phrases `[français, anglais|variante|…]`.
   Quiz : mots à remettre dans l'ordre, choix, écoute, phrase à écrire (contractions acceptées via `normS`).
   L'élève peut **créer ses situations** (`S.sit`) et **ajouter des phrases** aux situations existantes (`S.extra`).

## Moteur commun
- Chaque thème est un objet piste `T = {id, kind, name, data:[niveaux], lv:[noms], unit, parent}` ; `ALL` les liste.
- `run(cfg)` = moteur de quiz ; `makeQ(T, it, pool, l)` choisit le type de question selon `kind`.
- Répétition espacée (Leitner) : `S.box["<T.id>:<id>"] = {b, d}`, intervalles 0/1/2/4/7/15 jours, maîtrisé si `b >= 3`.
- Déblocage : 2 étoiles (80 %) au niveau précédent. Erreurs à réviser : `S.wrong`.
- Mini aides : `HELP` (une par thème et par mode spécial), ouvertes automatiquement la première fois (`S.seen`), puis bouton « ? ».

## Mon bilan
Bouton « 📊 Mon bilan » sur l'accueil (`bilan()`) : XP, rang, série, % de bonnes réponses sur 7 jours,
barres des 7 derniers jours, étoiles et mots maîtrisés par thème, mots à revoir (`S.wrong`).
« Envoyer mon bilan » : partage natif (`navigator.share`), sinon copie du texte (`bilanText()`).
Journal d'activité : `S.log["AAAA-M-J"] = {q, g, xp}` (60 jours gardés), alimenté par `logAct(ok)` et `gain()`.

## Traductions après chaque réponse
`FR` : traduction française de chaque phrase d'exemple (clé = phrase anglaise à trou, 372 phrases : `SENT`, `TRAPS`, `PHRASAL`, `PTRAPS`).
**Toute nouvelle phrase d'exemple doit avoir sa traduction dans `FR`.**
`addFr()` ajoute `q.fr` (liste de lignes) à chaque question de `makeQ` ; pièges, familles, faux amis et pluriels la remplissent eux-mêmes.
Affichée dans le retour, juste ou faux (`.trad`).

## Nouveautés
`CHANGELOG` (en haut du moteur) : liste des versions, la plus récente en premier `{v, d, t, l:[…]}`.
À l'ouverture, si `S.ver` ≠ dernière version, la fenêtre « Quoi de neuf ? » montre les versions manquées (`checkNews()`).
Nouvelle utilisatrice : seulement l'aide de bienvenue. Menu « 🆕 Nouveautés » sur l'accueil = tout l'historique.
**Ajouter une entrée à chaque mise à jour visible.** Version actuelle : 1.7.

## Récompense « That's insane, Édouard! »
Écran plein avec voix et confettis (`addDing` / `flushDing`), réservé aux vrais caps :
niveau débloqué, 3 étoiles, pièges/faux amis/pluriels parfaits, record chrono ≥ 10, série de 3/7/14/30… jours,
nouveau rang, chaque palier de 25 mots maîtrisés, 5 pendus d'affilée. Version « légendaire » pour les gros caps.
La phrase reste toujours « That's insane, Édouard! » (demande de la propriétaire).

## Idées proposées, pas encore faites
- **Prévu (validé, à faire plus tard)** : sauvegarder / restaurer la progression avec un code à copier.
- Mode **battle** (proposé, mis de côté par la propriétaire) : défi par code partagé, mêmes 10 questions sur deux téléphones, sans serveur. Le duel en direct demanderait un service en ligne (refusé pour la confidentialité).
- Nouvelles situations du quotidien (téléphone, vacances, demander de l'aide).
- Défi chrono pour les phrases du quotidien.

## Tester
`python3 -m http.server` à la racine du dépôt, puis ouvrir `http://localhost:8000/english-quest/`
(mode hors ligne actif sur localhost).
