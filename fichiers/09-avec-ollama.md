# Avec Ollama : la deuxième option, pour les Mac Intel

LM Studio ne fonctionne que sur les Mac à puce Apple. Sur un Mac à processeur Intel, Ollama le remplace : il est gratuit, libre, et le site sait lui parler. Il marche aussi sur Windows et Linux.

Sur un Mac Intel, l'IA tourne sur le processeur : c'est lent, une à plusieurs minutes par image. On prend donc un modèle plus petit et le niveau Léger. Comptez 20 minutes la première fois.

## 1. Le matériel

| Élément | Minimum | Conseillé |
|---|---|---|
| Système | macOS 14 Sonoma ou plus récent | |
| Mémoire | 8 Go | 16 Go ou plus |
| Espace disque libre | 5 Go | 10 Go |
| Navigateur | Chrome, Edge ou Firefox | Safari seulement avec le fichier `index.html` |

## 2. Installer Ollama

Téléchargez Ollama sur https://ollama.com/download, ouvrez le fichier et glissez l'application dans le dossier Applications. Ouvrez-la : une petite icône de lama apparaît dans la barre des menus. Si Ollama propose d'installer sa commande dans le Terminal, acceptez.

## 3. Autoriser le site

Par défaut, Ollama refuse les demandes d'une page web. Ouvrez le Terminal (Applications, Utilitaires) et tapez :

```text
launchctl setenv OLLAMA_ORIGINS "*"
```

Quittez Ollama (icône lama, Quit Ollama) et rouvrez-le. La commande est à refaire après chaque redémarrage du Mac.

Sur Windows : Paramètres, « Modifier les variables d'environnement pour votre compte », nouvelle variable `OLLAMA_ORIGINS` avec la valeur `*`, puis relancez Ollama.

## 4. Télécharger le modèle

Dans le Terminal, tapez la ligne qui correspond à la mémoire de votre Mac :

| Mémoire du Mac | Commande | Taille |
|---|---|---|
| 16 Go ou plus | `ollama pull qwen3-vl:4b-instruct` | 3,3 Go |
| 8 Go | `ollama pull qwen3-vl:2b-instruct` | 1,9 Go |

Prenez bien la version instruct. Les noms courts (`qwen3-vl:4b`) désignent des versions qui réfléchissent longuement avant de répondre : beaucoup trop lent sur un processeur. Avec une carte graphique NVIDIA sur Windows ou Linux, `qwen3-vl:8b-instruct` fonctionne aussi.

## 5. Relier le site à Ollama

1. Ouvrez le site (https://svergnaudpuccio-eng.github.io/partenaire-creatif/) ou le fichier `index.html`.
2. Ouvrez la configuration avec le bouton puce en haut à droite.
3. Étape 1 : « Mac avec processeur Intel », si le site ne l'a pas reconnu.
4. Étape 2 : choisissez Ollama.
5. Étape 3 : l'adresse devient `http://localhost:11434`. Cliquez sur Tester.
6. Étape 4 : niveau Léger.

Il n'y a rien d'autre à régler dans Ollama. Le site lui indique lui-même, à chaque demande, la mémoire de travail du modèle (8 192 tokens en niveau Léger), la température et la longueur des réponses. Il passe pour cela par l'interface d'Ollama (`/api/chat`), qui accepte ces réglages, et non par sa route compatible OpenAI, qui les ignore.

## 6. Si ça ne marche pas

| Ce que vous voyez | Cause probable | Que faire |
|---|---|---|
| « Ollama ne répond pas » | Ollama est fermé | Rouvrir l'application : l'icône lama doit être dans la barre des menus |
| « Ollama bloque le site » | OLLAMA_ORIGINS absent, ou Mac redémarré | Refaire la commande de l'étape 3, puis quitter et rouvrir Ollama |
| « Aucun modèle dans Ollama » | Modèle pas téléchargé | Refaire la commande de l'étape 4 |
| Une image prend plus de cinq minutes | Le processeur est lent | Prendre `qwen3-vl:2b-instruct`, garder le niveau Léger, fermer les autres logiciels |

## 7. Sans le site

Les fichiers `01` à `07` marchent aussi avec Ollama. Le plus simple est d'installer une interface de discussion qui parle à Ollama et accepte un prompt système et des images, par exemple Open WebUI, puis de suivre `00-methode-sans-le-site.md`. Pensez à régler la mémoire de travail (num_ctx) sur 8 192 : par défaut, Ollama n'en prend que 4 096, et coupe le début des consignes.

---

Partenaire Créatif, par Charlotte, Stan et Elisa (L3 Design, Université Bordeaux Montaigne, décembre 2026). Licence CC BY-SA 4.0.
