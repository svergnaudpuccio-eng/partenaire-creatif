# Partenaire Créatif

Une page web qui fait d'un modèle d'IA installé sur votre ordinateur (LM Studio) un partenaire de réflexion pour designers graphiques : fiches d'images, profil, duels et quatre assistants (Archiviste, Contradicteur, Critique, Cartographe). Il ne crée pas à votre place : il vous aide à y voir plus clair.

La page ne contient aucune IA et n'envoie rien sur Internet : elle parle uniquement au LM Studio de votre ordinateur.

## Utilisation

1. Ouvrez le site (GitHub Pages) ou le fichier `index.html` dans Chrome, Edge ou Firefox.
2. Suivez la « Configuration de l'outil » sur la page d'accueil : votre matériel, le modèle conseillé, la connexion à LM Studio (serveur démarré, **Enable CORS** coché), le niveau de détail.
3. Ajoutez vos images, parlez de vous, faites des duels, puis lancez une séance.

Vos données restent dans votre navigateur. Exportez votre projet après chaque séance (Réglages → Sauvegarde).

## Crédits

Projet réalisé par Charlotte, Stan et Elisa, dans le cadre du workshop « Designers du nouveau monde industriel » (L3 Design, Université Bordeaux Montaigne, décembre 2026), avec Anthony Ferretti.

Référence : Anthony Masure, *Design sous artifice : la création au risque du machine learning*, HEAD – Genève, 2023.

## Licences

- Code (`index.html`) : GNU GPL v3.0, voir `LICENSE`.
- Documentation (ce README, tutoriels, captures) : Creative Commons BY-SA 4.0.

## Documentation et fichiers

La documentation complète (situation et intention, tutoriel complet en local, fichiers, services, carnet de recherche, analyse critique) est dans l'onglets **Tuto** et **Documentation** du site.

Le dossier [`fichiers/`](fichiers/) contient tout pour reproduire la méthode **sans le site**, avec LM Studio seul : consigne d'analyse d'image, modèle de fiche, modèle « Moi et mes goûts », prompts des quatre assistants, guide complet.

**Contenus générés :** le code du site et les premiers jets de la documentation ont été générés avec Claude (Anthropic), puis relus et corrigés par l'équipe. Dans l'outil, les descriptions et réponses sont générées par Qwen3-VL-8B-Instruct (Q4_K_M) dans LM Studio. Aucune image n'est générée.
