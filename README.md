# Partenaire Créatif

Une page web qui fait d'un modèle d'IA installé sur votre ordinateur (LM Studio) un partenaire de réflexion pour designers graphiques : fiches d'images, profil, duels et quatre assistants (le Cartographe, l'Archiviste, le Contradicteur, le Critique). Il ne crée rien à votre place : il vous aide à y voir plus clair.

La page ne contient aucune IA et n'envoie rien sur Internet. Elle parle seulement au LM Studio de votre ordinateur.

- Le site : https://svergnaudpuccio-eng.github.io/partenaire-creatif/
- Le code : https://github.com/svergnaudpuccio-eng/partenaire-creatif

## Utilisation

1. Ouvrez le site en ligne, ou le fichier `index.html` téléchargé, dans Chrome, Edge ou Firefox.
2. À la première visite, la configuration s'affiche juste après l'animation d'ouverture. Ensuite, elle se rouvre avec le bouton puce en haut à droite : votre matériel, le modèle conseillé, la connexion à LM Studio (serveur démarré, Enable CORS coché) et le niveau de détail.
3. Sur le site en ligne, Chrome et Edge demandent d'autoriser l'accès au réseau local au premier test : répondez Autoriser. Safari refuse cette connexion : utilisez un autre navigateur ou le fichier `index.html`.
4. Ajoutez vos images, vérifiez les fiches, parlez de vous, faites des duels, puis lancez une séance.

Sur un Mac à processeur Intel, où LM Studio ne fonctionne pas, le site marche avec Ollama : choisissez-le dans la configuration et suivez `fichiers/09-avec-ollama.md`.

Vos données restent dans votre navigateur. Exportez votre projet après chaque séance (engrenage en haut à droite).

## Le profil est compté, pas deviné

Une seule mesure : le score d'une valeur = part de vos images J'aime qui l'ont, moins part de vos images Je n'aime pas qui l'ont. +30 ou plus : votre signature. −30 ou moins : ce que vous évitez. Votre profil : la valeur au meilleur score pour chaque caractéristique. Les assistants reçoivent ces résultats déjà calculés, ainsi que l'écart de chaque image : le modèle local n'a jamais à compter.

## Dossiers

- `fichiers/` : tout pour suivre la méthode sans le site, avec LM Studio seul (consigne d'analyse d'image, modèle de fiche, modèle « Moi et mes goûts », les prompts des quatre assistants, le tutoriel complet, et la version Ollama pour les Mac Intel).
- `captures/` : les vidéos du tutoriel. Les noms attendus sont dans `captures/LISEZMOI.txt`.

La documentation complète (situation et intention, tutoriel, fichiers, services, carnet de recherche, analyse critique) est dans les onglets Tuto et Documentation du site.

## Crédits

Projet réalisé par Elisa (l'idée et la référence), Charlotte (le site, du point de vue de l'utilisateur) et Stan (la technique), dans le cadre du workshop « Designers du nouveau monde industriel » (L3 Design, Université Bordeaux Montaigne, décembre 2026), avec Anthony Ferretti.

Référence : Anthony Masure, *Design sous artifice : la création au risque du machine learning*, HEAD – Publishing, 2023.

Contenus générés : le code du site et les premiers jets de la documentation ont été générés avec Claude (Anthropic), puis relus et corrigés par l'équipe. Dans l'outil, les descriptions et les réponses sont générées par Qwen3-VL-8B-Instruct (Q4_K_M) dans LM Studio, ou par Qwen3-VL-4B-Instruct dans Ollama sur Mac Intel. Aucune image n'est générée.

## Licences

- Code (`index.html`) : GNU GPL v3.0, voir `LICENSE`.
- Documentation (ce README, les fichiers, les vidéos) : Creative Commons BY-SA 4.0.
