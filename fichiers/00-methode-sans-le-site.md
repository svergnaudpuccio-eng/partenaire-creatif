# La méthode sans le site

Le site ne fait qu'automatiser une méthode. On peut la suivre à la main avec LM Studio et un tableur. C'est plus long, mais tout est visible : vous voyez exactement ce que le modèle reçoit.

## Ce qu'il faut

- LM Studio (gratuit, lmstudio.ai) et le modèle Qwen3-VL-8B-Instruct en Q4_K_M, qui lit les images. Le fichier `08-tout-en-local.md` explique l'installation. Sur un Mac à processeur Intel, LM Studio ne fonctionne pas : prenez Ollama et `qwen3-vl:4b-instruct` (fichier `09-avec-ollama.md`).
- Vos images rangées en quatre dossiers : `1-j-aime` (8 à 20 images), `2-je-n-aime-pas` (4 à 20), `3-loin-de-mon-style` (4 à 20), `4-mes-creations` (3 à 20).
- Les fichiers `01` à `07` de ce dossier.

## Étape 1. Décrire chaque image

Suivez `01-consigne-analyse-image.md`, une conversation par image. Recopiez la réponse dans une fiche (`02-modele-fiche-image.md`), corrigez ce qui est faux, puis écrivez le pourquoi avec vos mots. C'est l'étape qui compte le plus : le reste ne vaut que ce que valent vos fiches.

## Étape 2. Écrire « Moi et mes goûts »

Remplissez `03-modele-moi-et-mes-gouts.md`. Ce sont vos goûts dits avec vos mots, pas déduits par la machine.

## Étape 3. Compter son profil, sans IA

Le modèle ne compte pas : vous comptez, avec un tableur. Une seule mesure, le score.

Pour chaque caractéristique (médium, grille, densité, typographie, graisse, système chromatique, matière, tension) et pour chaque valeur :

```text
score = (images J'aime qui ont la valeur ÷ nombre d'images J'aime)
      − (images Je n'aime pas qui ont la valeur ÷ nombre d'images Je n'aime pas)
```

Multipliez par 100 : le score va de −100 à +100. Ensuite :

| Résultat | Règle |
|---|---|
| Ma signature | score de +30 ou plus, et la valeur est dans au moins 2 images J'aime |
| Ce que j'évite | score de −30 ou moins, et la valeur est dans au moins 2 images Je n'aime pas |
| Mon profil | pour chaque caractéristique, la valeur des J'aime qui a le meilleur score |
| Jamais dans mes images aimées | les valeurs vues dans les autres familles, mais jamais dans les J'aime |

Exemple, pour la matière, avec 10 images J'aime et 5 Je n'aime pas :

| Valeur | J'aime | Je n'aime pas | Score | Résultat |
|---|---|---|---|---|
| grain/trame | 7 sur 10 = 70 % | 1 sur 5 = 20 % | +50 | signature, et mon profil pour la matière |
| vectoriel plat | 2 sur 10 = 20 % | 3 sur 5 = 60 % | −40 | j'évite |
| photographique | 1 sur 10 = 10 % | 1 sur 5 = 20 % | −10 | rien |

Une image qui compte double (une référence très importante) se compte deux fois. Une image que vous retirez ne se compte pas.

Écrivez le résultat dans un fichier `mon-profil.md`, dans cet ordre : une ligne « MON PROFIL : Médium = … ; Grille & Espace = … » avec les 8 valeurs, puis MA SIGNATURE, CE QUE J'ÉVITE et JAMAIS DANS MES IMAGES AIMÉES, avec les scores.

Enfin, ajoutez à chaque fiche sa ligne d'écart : sur combien des 8 caractéristiques elle diffère de votre profil. Le modèle n'a plus qu'à la lire.

## Étape 4. La séance, une conversation par assistant

Pour chaque assistant, ouvrez une nouvelle conversation et collez dans le System Prompt le texte de son fichier (`04` à `07`). Collez vos documents à l'endroit indiqué : Moi et mes goûts, mon profil, puis les fiches demandées. Réglez la température indiquée.

| Étape | Assistant | Ce que vous lui donnez en plus |
|---|---|---|
| Profil | Le Cartographe (`04`) | rien |
| Pistes | L'Archiviste (`05`) | rien |
| Décision | Le Contradicteur (`06`) | la piste que vous avez choisie, recopiée depuis l'étape Pistes |
| Fabrication | vous, sans IA | |
| Critique | Le Critique (`07`) | une image de votre essai et ce que vous avez voulu faire |
| Bilan | Le Cartographe (`04`) | votre journal de séance |

Ce que vous recopiez d'une conversation à l'autre, c'est vous qui le choisissez. C'est le cœur de la méthode.

## Étape 5. Le journal

Pendant toute la séance, notez dans un fichier ce que vous gardez, ce que vous écartez et pourquoi. Il sert au bilan, et il garde la trace de ce qui n'a pas été délégué.

---

Partenaire Créatif, par Charlotte, Stan et Elisa (L3 Design, Université Bordeaux Montaigne, décembre 2026). Licence CC BY-SA 4.0.
