# Organisation des fichiers d'un projet d'application

Ce document décrit le rangement des projets du dossier « = app coding » : jeux, petites applications web, applications avec une étape de construction. Pour les sites web, voir `PROJECT_STRUCTURE.md` dans « = web design » : les deux documents partagent les mêmes règles pour `assets/` et `archive/`.

## Le principe

Beaucoup de ces projets sont publiés tels quels depuis la racine de leur dépôt GitHub. Déplacer le jeu dans un sous-dossier changerait son adresse. La règle est donc l'inverse de celle des sites : **le produit reste à la racine, et c'est tout le reste qu'on range**.

## L'arborescence

```
nom-du-projet/
├── …                      Le produit, selon sa famille (voir plus bas)
├── assets/                La matière première. N'est jamais chargée par le produit.
│   ├── input/             Ce que je fournis. On le lit, on n'y écrit jamais.
│   │   ├── images/        Photos, logos, dessins que j'apporte
│   │   ├── data/          Fichiers CSV, listes, tableaux
│   │   └── documents/     Briefs, consignes, documents de référence
│   └── generated/         Ce qui sort d'un outil (Higgsfield, Nano Banana, Blender…), en pleine définition
│       ├── images/
│       ├── videos/
│       ├── audio/
│       └── SOURCES.md     Pour chaque fichier : outil, date, ce que c'est, où il sert
├── docs/                  La documentation qui ne tient pas dans le README
│   └── captures/          Captures d'écran et vidéos de démonstration
├── archive/               Ce qui ne sert plus : anciennes versions, essais abandonnés
├── README.md              Présentation, comment lancer, lien vers la version en ligne
├── CHANGELOG.md           Journal des versions, la plus récente en haut
├── VERSIONING.md          Règles de numérotation et de publication du projet
├── APP_STRUCTURE.md       Ce document
└── .claude/               Réglages de Claude Code pour le projet
```

## Le produit, selon la famille du projet

### Jeu ou application en un dossier

Exemples : Gapper, Phoenix.

```
├── index.html             Le point d'entrée, à la racine
├── css/
├── js/
└── media/                 Images, sons et polices chargés par le jeu, déjà réduits
```

- Tout ce que le jeu charge est dans `css/`, `js/` et `media/`. Rien ne vient d'`assets/`.
- Un service qui accompagne le jeu (tableau des scores, par exemple) a son propre dossier à la racine, nommé d'après ce qu'il fait : `scores-worker/`.

### Comparaison entre plusieurs IA

Exemples : Frisoccer, Styx, Outlaws, Vespa Greeter.

```
├── index.html             La page d'accueil qui mène à chaque version
├── claude/
├── chatgpt/
└── gemini/
```

- Un dossier par IA, **toujours en minuscules** : `claude/`, `chatgpt/`, `gemini/`. Une variante porte un suffixe : `claude-blender/`.
- Chaque dossier est jouable seul : il contient son `index.html`, ses scripts, ses médias, son `README.md` et son `CHANGELOG.md`. Aucun chemin ne sort du dossier.
- Chaque dossier garde une capture, `screenshot.jpg`, à côté de son `README.md`. Les autres captures vont dans `docs/captures/`.
- La consigne donnée aux IA est une source que je fournis : elle va dans `assets/input/documents/`.
- Chaque version se numérote séparément, avec une étiquette préfixée, comme le dit `VERSIONING.md`.

### Application avec une étape de construction

Exemples : Jolis Mots, Capitales.

```
├── apps/                  Une application par cible : web, desktop, android
├── packages/              Le code partagé entre les applications
├── scripts/               Les scripts du projet : mise à jour des données, captures
├── tools/                 Les outils ponctuels : import, conversion
├── donnees/               Les données que l'application charge
├── package.json  tsconfig…
```

- Ce que la construction produit (`dist/`, `build/`, `node_modules/`) n'est jamais publié sur GitHub.
- Les données que l'application charge restent dans leur dossier de données. `assets/input/data/` ne reçoit que les fichiers bruts que je fournis, avant leur transformation.

## Les règles communes

### `assets/` : la matière première

- Deux sous-dossiers, selon **qui a fait le fichier** : `input/` pour ce que je fournis, `generated/` pour ce qui sort d'un outil, même si c'est moi qui ai lancé l'outil.
- `assets/input/` est un dépôt : les fichiers y restent tels que je les ai donnés. On ne les modifie pas, on ne les renomme pas, on n'y ajoute rien d'autre.
- `assets/generated/` garde les originaux en pleine définition, enregistrés dès leur création. `SOURCES.md` dit pour chacun l'outil, la date, ce qu'il représente et où il sert.
- Le produit ne charge jamais un fichier d'`assets/` : il utilise une copie réduite, rangée avec lui.
- `assets/` est hors de GitHub par défaut. On ne le publie que si le projet le décide, et jamais `assets/input/` quand il contient des fichiers privés ou des documents d'autres auteurs.

### `docs/` : la documentation

- Les captures d'écran et les vidéos de démonstration vont dans `docs/captures/`, pas à la racine.
- Les documents de conception (plans, décisions) y ont leur place, un sous-dossier par sujet.

### `archive/` : ce qui ne sert plus

- Tout ce qu'on garde pour mémoire sans en avoir besoin. Le projet doit fonctionner si on supprime ce dossier.
- Le dossier s'appelle `archive/`, sans numéro ni tiret bas. Une ancienne version y a son sous-dossier : `archive/v1.5.1/`.
- Un fichier `LISEZ-MOI.txt` y explique ce que contient chaque sous-dossier.
- Pas de dossier `versions/` : les étiquettes et les publications GitHub jouent ce rôle.

### La racine du projet

- Elle ne contient que le produit, les dossiers ci-dessus et les documents. Aucun fichier de travail n'y traîne : ni capture, ni vidéo, ni brouillon de consigne.
- Les fichiers temporaires (essais, captures de contrôle, scripts jetables) vivent hors du projet ou sont supprimés à la fin de la tâche.
- Les noms de dossiers sont en minuscules, sans espace.

## Appliquer ces règles à un projet existant

- On ne renomme pas un dossier déjà publié sans le décider projet par projet : passer de `Claude/` à `claude/` change l'adresse du jeu en ligne et casse les liens déjà partagés.
- On commence par ce qui ne change aucune adresse : ranger les captures dans `docs/captures/`, trier `assets/` en `input/` et `generated/`, renommer l'archive.
- Chaque lien d'un `README.md` vers une capture déplacée est corrigé dans le même changement.

## Pour démarrer un nouveau projet

1. Choisir la famille du projet et poser le produit à la racine.
2. Créer `assets/input/`, `assets/generated/` et `docs/captures/`.
3. Copier ce document, créer `README.md`, `CHANGELOG.md` et `VERSIONING.md`.
4. Déposer les sources dans `assets/input/`. Chaque original généré en route est enregistré dans `assets/generated/` et noté dans `SOURCES.md`.
5. À la première publication : version 1.0.0, entrée dans le journal, étiquette et publication sur GitHub.
