# La méthode sans le site

Le site automatise la méthode, mais on peut la suivre entièrement à la main, avec **LM Studio seul** et un éditeur de texte. C'est plus long, mais rien n'est caché : vous voyez tout ce que le modèle reçoit.

## Ce qu'il faut

- Un ordinateur avec une carte graphique d'au moins 8 Go de mémoire (nous avons utilisé une RTX 4070 Super, 12 Go). Sans carte graphique, ça fonctionne, mais beaucoup plus lentement.
- [LM Studio](https://lmstudio.ai) (gratuit).
- Un modèle qui voit les images : **Qwen3-VL-8B-Instruct**, quantification **Q4_K_M** (environ 5 Go).
- Vos images rangées en quatre familles : `mes-images/1-j-aime/`, `mes-images/2-je-n-aime-pas/`, `mes-images/3-hors-champ/`, `mes-images/4-mes-creations/` (le zip contient ces dossiers, voir `08-tout-en-local.md`).
- Les fichiers de ce dossier (`01` à `07`).

## 1. Charger le modèle

1. Dans LM Studio, onglet **Discover**, cherchez `Qwen3-VL-8B-Instruct` et téléchargez la version **Q4_K_M**.
2. Chargez-le avec un **Context Length** de 16 384 (ou 32 768 si votre carte le permet).

## 2. Décrire chaque image (une conversation par image)

1. Nouvelle conversation. Collez le contenu de `01-consigne-analyse-image.md` dans le **System Prompt**. Température : 0,1.
2. Glissez une image, envoyez « Analyse cette image. ».
3. Copiez la réponse dans une fiche (`02-modele-fiche-image.md`). **Vérifiez et corrigez** ce qui est faux, puis écrivez le **Pourquoi** avec vos mots.
4. Recommencez pour chaque image. Rangez chaque fiche dans `mes-fiches/` avec le nom de son image (`trame-noire.md`), puis rassemblez-les dans un seul fichier `mes-fiches/toutes-les-fiches.md` à coller aux assistants.

## 3. Écrire « Moi et mes goûts »

Remplissez `03-modele-moi-et-mes-gouts.md`. C'est le contrepoids de vos fiches : vos goûts dits avec vos mots, pas déduits par la machine.

## 4. Calculer son profil (sans IA)

Pour chaque caractéristique (grille, densité, typographie…), comptez la valeur la plus fréquente dans vos images **J'AIME**, puis dans vos **JE N'AIME PAS**. Ce qui revient souvent chez les aimées et rarement chez les rejetées est votre **signature**. Un tableur suffit. Le site fait exactement ce calcul, sans IA.

## 5. La séance, une étape à la fois

Une **conversation par assistant**. Pour chacune :

1. Collez dans le **System Prompt** le prompt du fichier de l'assistant (`04` à `07`), **puis** à la suite : votre texte « Moi et mes goûts », votre profil et vos fiches.
2. Réglez la température indiquée dans le fichier.
3. Commencez par une des demandes proposées.

Dans l'ordre :

| Étape | Assistant | Ce qu'on lui donne en plus |
|---|---|---|
| 01 Profil | Cartographe (`04`) | — |
| 02 Pistes | Archiviste (`05`) | — |
| 03 Décision | Contradicteur (`06`) | **la piste que vous avez choisie**, copiée depuis l'étape 02 |
| 04 Fabrication | **vous, sans IA** | — |
| 05 Critique | Critique (`07`) | une image de votre essai + votre décision |
| 06 Bilan | Cartographe (`04`) | votre journal de séance |

Ce que vous recopiez d'une conversation à l'autre, c'est **vous** qui le choisissez : c'est le cœur de la méthode.

## 6. Le journal

Tout au long de la séance, notez dans un fichier : ce que vous gardez, ce que vous écartez, et pourquoi. C'est lui qui sert au bilan, et c'est la trace de ce qui n'a **pas** été délégué.

---
Partenaire Créatif · Charlotte, Stan et Elisa · L3 Design, Université Bordeaux Montaigne · licence CC BY-SA 4.0
