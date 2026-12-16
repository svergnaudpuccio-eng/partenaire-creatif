# Tout faire en local : installation et dossiers

Ce guide sert à travailler **entièrement sur votre ordinateur**, sans passer par le site en ligne : le site s'ouvre depuis un fichier, et LM Studio tourne à côté. Rien ne sort de la machine.

## 1. Récupérer le projet

1. Téléchargez `partenaire-creatif.zip` (onglet Démarche, partie « Fichiers », ou sur GitHub).
2. Décompressez-le dans **Documents** (clic droit → « Extraire tout… » sous Windows, double-clic sur Mac).
3. Vous obtenez ce dossier, déjà rangé :

```text
Documents/
└── partenaire-creatif/
    ├── index.html                ← le site : double-cliquez pour l'ouvrir
    ├── README.md
    ├── LICENSE
    ├── fichiers/                 ← consignes et modèles (00 à 08)
    ├── mes-images/
    │   ├── 1-j-aime/             ← 8 à 20 images
    │   ├── 2-je-n-aime-pas/      ← 4 à 20 images
    │   ├── 3-hors-champ/         ← 4 à 20 images
    │   └── 4-mes-creations/      ← 3 à 20 images
    ├── mes-fiches/               ← méthode sans le site : une fiche par image
    ├── seances/                  ← une séance par dossier
    └── exports/                  ← vos sauvegardes du site (.json)
```

**Règles de nommage** : pas d'espaces ni d'accents dans les noms de dossiers et de fichiers (`affiche-festival-01.jpg`, pas `Affiche Festival (1).jpg`). Une fiche porte le même nom que son image : `mes-images/1-j-aime/trame-noire.jpg` → `mes-fiches/trame-noire.md`.

## 2. Installer LM Studio et le modèle

1. Téléchargez LM Studio sur [lmstudio.ai](https://lmstudio.ai), installez-le, ouvrez-le.
2. Onglet de recherche (la loupe) : `Qwen3-VL-8B-Instruct`, version **Q4_K_M** (ou **Q6_K** pour plus de précision si la carte a 12 Go).
   Les modèles sont rangés par défaut dans le dossier `.lmstudio/models` de votre dossier utilisateur (ex. `C:\Users\votre-nom\.lmstudio\models\`). Ne les déplacez pas à la main : LM Studio les gère.
3. Chargez le modèle : **Context Length** 16 384, **GPU Offload** au maximum.
4. Onglet **Developer** : serveur sur **Running**, et cochez **Enable CORS** dans ses réglages. L'adresse affichée est en général `http://localhost:1234`.

## 3. Ouvrir le site depuis le dossier

1. Double-cliquez sur `partenaire-creatif/index.html`. Il s'ouvre dans votre navigateur, avec une adresse qui commence par `file:///`.
2. Utilisez **Chrome ou Edge** (ce sont eux qui gèrent le mieux la connexion à LM Studio et le fichier de synchronisation).
3. Ajoutez la page à vos favoris pour la retrouver.
4. Dans l'accueil, étape 3, cliquez sur **Tester** : le site trouve LM Studio, le modèle et sa mémoire.

**Où sont vos données ?** Dans le navigateur, sur cet ordinateur. Pour ne rien perdre :
- gardez le dossier **au même endroit** et ouvrez-le toujours avec **le même navigateur** ;
- après chaque séance : Réglages → **Exporter mon projet**, et rangez le fichier dans `exports/` (ex. `exports/2026-12-17-basilic.json`) ;
- pour reprendre ailleurs : copiez tout le dossier, ouvrez `index.html`, puis Réglages → **Importer**.
- Option : Réglages → « Retrouver mon travail sur un autre appareil » → créez `exports/partenaire-creatif.json` : le site y écrit tout seul à chaque modification.

## 4. Les assistants en préréglages dans LM Studio (méthode sans le site)

Pour ne pas recoller les consignes à chaque fois, enregistrez-les comme **préréglages** (presets) dans LM Studio :

1. Nouvelle conversation, collez le prompt de l'assistant (fichiers `04` à `07`) dans le **System Prompt**, réglez la température indiquée.
2. Enregistrez le préréglage avec ces noms, pour les retrouver dans l'ordre :
   - `Partenaire 0 · Analyse d'image` (fichier `01`, température 0,1)
   - `Partenaire 1 · Cartographe` (température 0,2)
   - `Partenaire 2 · Archiviste` (température 0,6)
   - `Partenaire 3 · Contradicteur` (température 0,7)
   - `Partenaire 4 · Critique` (température 0,3)
3. À chaque séance, ouvrez une conversation par préréglage et nommez-la avec la date : `2026-12-17 · Archiviste`.

## 5. Une séance sans le site, rangée dans un dossier

Créez un dossier par séance, avec la date et le projet :

```text
seances/
└── 2026-12-17-basilic/
    ├── 00-brief.md            ← titre, brief, format, public, contraintes
    ├── 01-profil.md           ← réponse du Cartographe
    ├── 02-pistes.md           ← réponse de l'Archiviste
    ├── 03-decision.md         ← la piste choisie + réponse du Contradicteur
    ├── 04-fabrication/        ← vos essais (essai-01.png, essai-02.png…)
    ├── 05-critique.md         ← réponse du Critique sur un essai
    ├── 06-bilan.md            ← réponse du Cartographe sur le journal
    └── journal.md             ← ce que vous gardez, écartez, et pourquoi
```

Ce que vous recopiez d'un fichier à l'autre (la piste choisie, l'essai montré), c'est **vous** qui le choisissez : c'est le cœur de la méthode. Le détail des étapes est dans `00-methode-sans-le-site.md`.

---
Partenaire Créatif · Charlotte, Stan et Elisa · L3 Design, Université Bordeaux Montaigne · licence CC BY-SA 4.0
