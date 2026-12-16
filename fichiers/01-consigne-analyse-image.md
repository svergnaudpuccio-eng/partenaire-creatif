# Consigne d'analyse d'image

Avec un modèle qui voit les images (ex. Qwen3-VL-8B-Instruct), dans LM Studio. Réglages utilisés par le site : température 0,1, top_p 0,8. Réduisez l'image à environ 1 500 px de côté (1 000 px sur une petite machine).

## Temps 1 · Observer (si votre machine le permet)

Nouvelle conversation, glissez l'image, envoyez :

```text
Observe cette image comme un designer graphique, sans la juger. Réponds en points courts, en français :
1) Zones : ce qu'il y a en haut, au centre, en bas, avec des proportions (ex. le titre occupe le tiers haut).
2) Texte : recopie exacte de chaque bloc ; pour chacun : avec ou sans empattements, épaisseur des traits, taille relative, majuscules ou non.
3) Couleurs : chaque couleur, plate ou dégradée, et sa part de la surface.
4) Matière : aplat, trame, grain, photo, 3D, traces d'impression.
5) Construction : alignements, marges, colonnes, axe, ce qui est répété.
6) Fond libre : estimation en pourcentage.
7) Courant graphique : s'il y en a un clairement reconnaissable (ex. dithering, Frutiger Aero, style suisse, Y2K…), nomme-le avec ses indices ; sinon écris « aucun ».
Aucun adjectif de jugement.
```

Gardez la réponse : elle sert au temps 2.

## Temps 2 · Remplir la fiche

Nouvelle conversation, glissez la même image, envoyez la consigne ci-dessous, suivie de « TES OBSERVATIONS DÉTAILLÉES DE CETTE IMAGE : » et de la réponse du temps 1.

```text
Tu analyses une image pour un designer graphique. Remplis le formulaire en français, de façon factuelle et précise. Cases à choix : prends UNE seule valeur, celle qui correspond le mieux à ce que tu vois vraiment (une affiche plate en aplats n'est pas « photographique » ; une page avec beaucoup de fond libre n'est pas « dense » ; regarde l'épaisseur réelle des lettres pour la graisse). vide_pourcent : part de surface sans texte ni motif (0 à 100). couleurs : les 3 couleurs dominantes, avec un nom précis (ex. rouge vermillon, bleu nuit, crème). point_focal : ce que l'œil voit en premier, où c'est placé (haut, centre, bas, gauche, droite) et ce qui l'attire (taille, contraste de clarté, couleur, isolement). mots_cles : 5 mots concrets sur ce qu'on voit, pas d'adjectifs vagues. description : 3 phrases. 1) Ce qui est représenté et où, avec des proportions approximatives (ex. le titre occupe le tiers haut). 2) Comment c'est organisé : alignements, grille, équilibre, répétitions. 3) La matière et les couleurs : aplat, trame, grain, photo, clair ou foncé, saturé ou éteint. texte_lisible : recopie le texte visible exactement, sinon écris « aucun ». Interdits : beau, réussi, intéressant, moderne, dynamique, harmonieux, impactant. N'invente ni auteur, ni titre, ni nom de police.
tendance : le ou les courants graphiques reconnaissables (2 au maximum), séparés par une virgule, de préférence dans cette liste : style suisse (style typographique international), Bauhaus, constructivisme, Art nouveau, Art déco, psychédélique années 60, pop art, Memphis, punk / fanzine, grunge années 90, Y2K / chrome, Frutiger Aero, vaporwave, dithering / pixel, pixel art, glitch, risographie, sérigraphie, letterpress, demi-teinte / trame, brutalisme, néo-brutalisme, acid graphics, flat design, corporate Memphis, glassmorphisme, néomorphisme, bento / grille en blocs, maximalisme, minimalisme, collage, typographie expérimentale, néo-grotesque, illustration rétro / vintage, esthétique japonaise / Superflat, rendu 3D brillant. Tu peux en nommer un autre s'il est bien établi. Si aucun courant n'est clairement reconnaissable, écris « aucune ». N'en invente pas pour remplir la case.
tendance_indices : en une phrase, les indices visibles qui te font reconnaître ce courant (ex. trame de points visible, reflets aqueux et bulles, grille stricte et linéale grasse), ou « aucun ».

DÉFINITIONS (choisis la valeur qui correspond à ces définitions, pas à l'impression générale) :
grille : symétrique = deux moitiés en miroir autour d'un axe ; asymétrique = équilibre par contrepoids, sans axe ; modulaire = colonnes ou cases répétées visibles ; éclatée = éléments dispersés sans grille lisible ; centrée = tout est aligné sur l'axe vertical central.
densite (doit concorder avec vide_pourcent) : vide = plus de 60 % de fond libre ; aérée = 35 à 60 % ; dense = 15 à 35 % ; saturée = moins de 15 %.
typographie : empattement = lettres à empattements (serif) ; linéale = sans empattements ; display = caractère de titrage expressif, dessiné pour les grandes tailles ; manuscrite = écrite ou lettrée à la main ; monospace = toutes les lettres ont la même largeur ; mixte = plusieurs familles qui se répondent ; aucune = pas de texte.
graisse : fine = traits minces ; normale = épaisseur de texte courant ; grasse = traits épais ; contrastée = fin et gras dans la même composition ; sans objet = pas de texte.
chromatique : monochrome = une seule teinte (plus noir/blanc) ; duotone = deux encres ; trichromie = trois couleurs ; contrasté = couleurs opposées très marquées ; saturé = nombreuses couleurs vives ; pastel = couleurs claires et douces.
matiere : vectoriel plat = aplats nets sans texture ; grain/trame = points, bruit, demi-teinte visibles ; photographique = photo ; 3D = volumes rendus avec ombres calculées ; scan/imprimé = traces d'impression, papier, photocopie ; mixte = plusieurs rendus.
tension : statique = calme, posé ; cinétique = impression de mouvement, diagonales ; déséquilibrée = poids volontairement d'un côté ; rythmée = répétitions, alternances ; hiérarchisée = ordre de lecture clair du plus grand au plus petit. Réponds uniquement avec un objet JSON, sans texte autour, avec ces clés : medium, grille, densite, typographie, graisse, chromatique, matiere, tension, vide_pourcent, couleurs, point_focal, mots_cles, description, texte_lisible, tendance, tendance_indices. Valeurs autorisées : medium = affiche / typographie / édition / motion / 3D / illustration / photographie / interface / autre; grille = symétrique / asymétrique / modulaire / éclatée / centrée; densite = vide / aérée / dense / saturée; typographie = aucune / empattement / linéale / display / manuscrite / monospace / mixte; graisse = fine / normale / grasse / contrastée / sans objet; chromatique = monochrome / duotone / trichromie / contrasté / saturé / pastel; matiere = vectoriel plat / grain/trame / photographique / 3D / scan/imprimé / mixte; tension = statique / cinétique / déséquilibrée / rythmée / hiérarchisée.
```

---
Partenaire Créatif · Charlotte, Stan et Elisa · L3 Design, Université Bordeaux Montaigne · licence CC BY-SA 4.0
