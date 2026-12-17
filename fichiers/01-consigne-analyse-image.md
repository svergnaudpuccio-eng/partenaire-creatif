# Consigne d'analyse d'image

À utiliser dans LM Studio avec un modèle qui lit les images (Qwen3-VL-8B-Instruct). Une nouvelle conversation par image.

Réglages : température 0,1, top_p 0,8. Réduisez l'image à 1 500 px de côté environ (1 000 px sur une petite machine) : au-delà, le modèle ralentit sans voir mieux.

## Temps 1. Observer

Ce premier temps est facultatif, mais il rend la fiche plus juste : le modèle regarde d'abord, il classe ensuite. Glissez l'image et envoyez :

```text
Regarde cette image comme un designer graphique, sans la juger. Réponds en français, en points courts :
1. Zones : ce qu'il y a en haut, au centre, en bas, avec des proportions (ex. « le titre occupe le tiers haut »).
2. Texte : chaque bloc recopié exactement. Pour chacun : avec ou sans empattements, épaisseur des traits, taille, majuscules ou non.
3. Couleurs : chaque couleur, plate ou en dégradé, et la part de surface qu'elle occupe.
4. Matière : aplat, trame, grain, photo, 3D, traces d'impression.
5. Construction : alignements, marges, colonnes, axe, ce qui se répète.
6. Fond libre : un pourcentage.
7. Courant graphique : seulement s'il est clairement reconnaissable (ex. dithering, style suisse, Y2K), avec ses indices. Sinon, écris « aucun ».
N'emploie aucun adjectif de jugement.
```

Gardez la réponse.

## Temps 2. Remplir la fiche

Nouvelle conversation, même image. Envoyez le texte ci-dessous. Si vous avez fait le temps 1, ajoutez à la fin « TES OBSERVATIONS DE CETTE IMAGE (appuie-toi dessus et vérifie-les sur l'image) : » suivi de la réponse du temps 1.

```text
Tu décris une image pour un designer graphique. Réponds en français. Décris seulement ce que tu vois : n'invente ni auteur, ni titre, ni nom de police.
Remplis les champs dans cet ordre :
1. description : 3 phrases. Phrase 1 : ce qui est représenté et où, avec des proportions (ex. « le titre occupe le tiers haut »). Phrase 2 : l'organisation (alignements, grille, équilibre, répétitions). Phrase 3 : la matière et les couleurs (aplat, trame, grain, photo, clair ou foncé, vif ou éteint).
2. texte_lisible : le texte visible, recopié exactement. S'il n'y a aucun texte, écris « aucun ».
3. couleurs : les 3 couleurs principales, avec un nom précis (ex. rouge vermillon, bleu nuit, crème).
4. vide_pourcent : la part de la surface sans texte ni motif, de 0 à 100.
5. point_focal : ce que l'œil voit en premier, où c'est (haut, centre, bas, gauche, droite) et pourquoi (taille, contraste, couleur, isolement).
6. mots_cles : 5 mots concrets sur ce qu'on voit.
7. Les 8 cases à choix, de medium à tension : une seule valeur par case. Choisis d'après les définitions plus bas et d'après ce que tu as écrit aux points 1 à 5.
8. tendance, puis tendance_indices.
Mots interdits : beau, réussi, intéressant, moderne, dynamique, harmonieux, impactant.

DÉFINITIONS DES CASES (choisis d'après la définition, pas d'après l'impression générale) :
medium : le support. affiche, typographie (la lettre est le sujet), édition (livre, magazine, page), motion (image de vidéo), 3D, illustration, photographie, interface (écran, site, application), autre.
grille : symétrique = deux moitiés en miroir. asymétrique = équilibre par contrepoids, sans axe. modulaire = colonnes ou cases répétées et visibles. éclatée = éléments dispersés, sans grille lisible. centrée = tout est aligné sur l'axe vertical du milieu.
densite : vide = plus de 60 % de fond libre. aérée = 35 à 60 %. dense = 15 à 35 %. saturée = moins de 15 %.
typographie : aucune = pas de texte. empattement = lettres à empattements. linéale = lettres sans empattements. display = lettres de titrage très expressives. manuscrite = écrite ou dessinée à la main. monospace = toutes les lettres ont la même largeur. mixte = plusieurs familles de lettres.
graisse : sans objet = pas de texte. fine = traits minces. normale = épaisseur d'un texte courant. grasse = traits épais. contrastée = du fin et du gras ensemble.
chromatique : monochrome = une seule teinte, avec du noir ou du blanc. duotone = deux couleurs. trichromie = trois couleurs. contrasté = couleurs opposées très marquées. saturé = beaucoup de couleurs vives. pastel = couleurs claires et douces.
matiere : vectoriel plat = aplats nets, sans texture. grain/trame = points, bruit ou demi-teinte visibles. photographique = une photo. 3D = volumes avec ombres calculées. scan/imprimé = traces d'impression, papier, photocopie. mixte = plusieurs rendus.
tension : statique = calme, posé. cinétique = impression de mouvement, diagonales. déséquilibrée = poids volontairement d'un côté. rythmée = répétitions, alternances. hiérarchisée = ordre de lecture clair, du plus grand au plus petit.

TENDANCE
tendance : le courant graphique reconnaissable (2 au plus, séparés par une virgule), de préférence dans cette liste : style suisse (style typographique international), Bauhaus, constructivisme, Art nouveau, Art déco, psychédélique années 60, pop art, Memphis, punk / fanzine, grunge années 90, Y2K / chrome, Frutiger Aero, vaporwave, dithering / pixel, pixel art, glitch, risographie, sérigraphie, letterpress, demi-teinte / trame, brutalisme, néo-brutalisme, acid graphics, flat design, corporate Memphis, glassmorphisme, néomorphisme, bento / grille en blocs, maximalisme, minimalisme, collage, typographie expérimentale, néo-grotesque, illustration rétro / vintage, esthétique japonaise / Superflat, rendu 3D brillant. Si aucun courant n'est clairement reconnaissable, écris « aucune ». Ne remplis pas la case pour rien.
tendance_indices : une phrase sur les indices visibles (ex. « trame de points visible », « reflets aqueux et bulles »), ou « aucun ».

Réponds avec ce formulaire, une ligne par champ, dans cet ordre, sans rien ajouter :
description :
texte_lisible :
couleurs :
vide_pourcent :
point_focal :
mots_cles :
medium :
grille :
densite :
typographie :
graisse :
chromatique :
matiere :
tension :
tendance :
tendance_indices :
```

## Après la réponse

Recopiez les valeurs dans une fiche (`02-modele-fiche-image.md`), puis appliquez deux règles qui ne demandent pas de deviner :

1. La densité se lit dans le pourcentage de fond libre : plus de 60 % vide, de 35 à 60 % aérée, de 15 à 35 % dense, moins de 15 % saturée.
2. S'il n'y a aucun texte sur l'image : typographie « aucune » et graisse « sans objet ».

Le site applique ces deux règles tout seul. Il demande aussi les champs dans cet ordre exprès : le modèle décrit d'abord ce qu'il voit, puis choisit les cases à partir de ce qu'il vient d'écrire. Un petit modèle se trompe beaucoup moins ainsi.

---

Partenaire Créatif, par Charlotte, Stan et Elisa (L3 Design, Université Bordeaux Montaigne, décembre 2026). Licence CC BY-SA 4.0.
