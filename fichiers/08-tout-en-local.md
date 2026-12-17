# Tout faire en local : le tutoriel complet

Reproduire l'outil entièrement sur votre ordinateur : LM Studio fait tourner le modèle, le site s'ouvre depuis un fichier, et aucune image ni aucun texte ne sort de la machine. Comptez environ 30 minutes la première fois, dont le téléchargement du modèle.

## 1. Le matériel

| Élément | Minimum | Conseillé (notre configuration) |
|---|---|---|
| Carte graphique | 6 à 8 Go de mémoire vidéo | NVIDIA RTX 4070 Super, 12 Go |
| Mémoire vive | 16 Go | 32 Go |
| Espace disque libre | 10 Go | 20 Go |
| Système | Windows 10 ou 11, macOS sur puce Apple, ou Linux | |
| Navigateur | Chrome ou Edge | |

Sans carte graphique, tout fonctionne sur le processeur : comptez une à plusieurs minutes par image.

## 2. Récupérer le projet et ranger ses dossiers

1. Téléchargez `partenaire-creatif.zip` et décompressez-le dans Documents.
2. Le dossier est déjà rangé (chaque sous-dossier contient un `LISEZMOI.txt`) :

```text
Documents/
  partenaire-creatif/
    index.html            le site : double-cliquez pour l'ouvrir
    README.md
    LICENSE
    fichiers/             consignes et modèles (00 à 08)
    captures/             les vidéos du tutoriel
    mes-images/
      1-j-aime/           8 à 20 images
      2-je-n-aime-pas/    4 à 20 images
      3-loin-de-mon-style/       4 à 20 images
      4-mes-creations/    3 à 20 images
    mes-fiches/
    seances/              une séance par dossier (ex. 2026-12-17-basilic)
    exports/              vos sauvegardes du site (.json)
```

3. Noms de fichiers sans espaces ni accents : `trame-noire.jpg`, pas `Trame noire (1).jpg`. Formats acceptés : JPG, PNG, WebP, GIF, AVIF, BMP, SVG (HEIC et TIFF à convertir en JPG).

## 3. Installer LM Studio

1. Téléchargez LM Studio sur https://lmstudio.ai (gratuit) et installez-le.
2. Au premier lancement, passez l'écran d'accueil sans télécharger le modèle proposé.
3. En bas de la fenêtre, passez en mode Power User ou Developer pour voir l'onglet Developer et tous les réglages.

## 4. Télécharger le bon modèle

Onglet de recherche (la loupe) : `Qwen3-VL-8B-Instruct`.

| Mémoire vidéo | Modèle | Version | Taille |
|---|---|---|---|
| 12 Go ou plus | Qwen3-VL-8B-Instruct | Q6_K (plus précis) ou Q4_K_M (plus rapide) | 7 Go ou 5 Go environ |
| 8 Go | Qwen3-VL-8B-Instruct | Q4_K_M | 5 Go environ |
| 6 Go ou moins, ou sans carte | Qwen3-VL-4B-Instruct | Q4_K_M | 3 Go environ |

Vérifiez la mention Vision (icône d'œil). Les modèles se rangent seuls dans `.lmstudio/models` (ex. `C:\Users\votre-nom\.lmstudio\models\`) : ne les déplacez pas.

## 5. Charger le modèle avec les bons réglages

| Réglage | Valeur | Pourquoi |
|---|---|---|
| Context Length | 16 384 avec 12 Go, 8 192 à 12 288 avec 8 Go, 8 192 sur une petite carte | Trop haut, la mémoire déborde de la carte et tout ralentit |
| GPU Offload | au maximum (36 / 36 pour le 8B) | Tout le modèle sur la carte |
| Flash Attention | activé, si l'option existe | Réduit la mémoire du contexte |
| Keep Model in Memory | activé | Évite de recharger le modèle |
| Remember settings | coché | Garde ces réglages |

Pour vérifier, ouvrez le Gestionnaire des tâches, onglet Performances, GPU, pendant une réponse. La mémoire dédiée doit rester sous le maximum, la mémoire partagée proche de zéro. Sinon, baissez le Context Length.

## 6. Démarrer le serveur local

1. Onglet Developer : Status sur Running.
2. Réglages du serveur : Server Port 1234, Enable CORS activé, Serve on Local Network désactivé, Just-in-Time Model Loading au choix.
3. Adresse : `http://localhost:1234`. Vérifiez en ouvrant `http://localhost:1234/v1/models` dans le navigateur.

## 7. Ouvrir et régler le site

1. Double-cliquez sur `partenaire-creatif/index.html` (adresse en `file:///`), ajoutez-la aux favoris.
2. À la première visite, la configuration s'ouvre juste après l'animation d'ouverture (ensuite, elle se rouvre avec le bouton puce en haut à droite) : vérifiez la carte détectée, cliquez sur Tester, choisissez le niveau. Équilibré pour 12 Go, Léger pour une petite carte, Approfondi seulement avec 32 768 de contexte.
3. Le site en ligne marche aussi : https://svergnaudpuccio-eng.github.io/partenaire-creatif/. Au premier test, Chrome et Edge demandent d'autoriser l'accès au réseau local : répondez Autoriser. Firefox ne demande rien. Safari refuse : utilisez un autre navigateur ou le fichier.

## 8. Les réglages utilisés par l'outil

| Usage | Température | top_p | Longueur maximale |
|---|---|---|---|
| Analyse d'image : observation (temps 1) | 0,1 | 0,8 | 700 tokens |
| Analyse d'image : fiche (temps 2) | 0,1 | 0,8 | 900 tokens, réponse en JSON |
| Le Cartographe (01 Profil, 06 Bilan) | 0,2 | 0,9 | 1 500 / 2 500 / 4 000 selon le niveau |
| L'Archiviste (02 Pistes) | 0,6 | 0,9 | idem |
| Le Contradicteur (03 Décision) | 0,7 | 0,9 | idem |
| Le Critique (05 Critique) | 0,3 | 0,9 | idem |

Image envoyée : 1 536 px (12 Go et plus), 1 280 px (8 Go), 1 024 px (petite carte ou niveau Léger), 896 px (sans carte). Lecture en deux temps à partir de 12 Go ou en niveau Approfondi. Consignes complètes : fichiers `01` et `04` à `07`.

## 9. Sauvegarder

- Les données restent dans le navigateur de cet ordinateur : même dossier, même navigateur.
- Après chaque séance : engrenage en haut à droite, Exporter mon projet, puis rangez le fichier dans `exports/` (ex. `2026-12-17-basilic.json`).
- Sur un autre ordinateur : copiez le dossier, ouvrez `index.html`, engrenage, Importer.
- Autre possibilité : engrenage, « Retrouver mon travail sur un autre appareil », avec un fichier `partenaire-creatif.json` rangé dans un dossier synchronisé (Chrome et Edge).

## 10. Si ça ne marche pas

| Ce que vous voyez | Cause probable | Que faire |
|---|---|---|
| « LM Studio ne répond pas » | Serveur arrêté ou mauvaise adresse | Passer le serveur sur Running, vérifier `http://localhost:1234` |
| « LM Studio bloque le site » | CORS désactivé | Activer Enable CORS, redémarrer le serveur |
| « Ce modèle ne lit pas les images » | Modèle sans vision | Charger Qwen3-VL (mention Vision) |
| Erreur 400 | Demande refusée | Le site réessaie seul ; sinon mettre LM Studio à jour |
| « Channel Error » | Mémoire de la carte saturée | Baisser le Context Length, recharger le modèle |
| Réponses très lentes | Le modèle déborde de la carte | Context Length ≤ 16 384, GPU Offload au maximum, fermer les logiciels lourds |
| Le site en ligne ne trouve pas LM Studio | Autorisation « réseau local » refusée, ou Safari | Autoriser l'accès au réseau local dans les paramètres du site, ou ouvrir `index.html` |

## 11. Sur un Mac à processeur Intel

LM Studio ne fonctionne pas sur ces Mac. Suivez `09-avec-ollama.md` : Ollama le remplace, et le site sait lui parler.

## 12. Le code source

Tout le projet est sur GitHub : https://github.com/svergnaudpuccio-eng/partenaire-creatif

---

Partenaire Créatif, par Charlotte, Stan et Elisa (L3 Design, Université Bordeaux Montaigne, décembre 2026). Licence CC BY-SA 4.0.
