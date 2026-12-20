<p align="center"><img src="logo.png" alt="Logo Compteur IA — COUNT VISION AI" width="220"></p>

<h1 align="center">COUNT VISION AI — Présentation officielle de l'application</h1>

**COUNT VISION AI** est une application intelligente de comptage visuel qui permet de compter automatiquement des objets et des articles à partir de photographies, en utilisant un échantillon de référence et des techniques de vision par ordinateur.

- **Application en ligne :** https://issatenor2023-ui.github.io/count-vision-ai/
- **Présentation en ligne :** https://issatenor2023-ui.github.io/count-vision-ai/presentation.html
- **Code source :** https://github.com/issatenor2023-ui/count-vision-ai

## 1. Objectif de l'application

L'objectif est de simplifier et d'accélérer le comptage des articles sans avoir à les compter manuellement.

L'utilisateur prend ou importe une photo d'un objet modèle, puis importe une autre photo contenant plusieurs objets. L'application recherche les objets ressemblant à l'échantillon et propose un nombre total.

## 2. Fonctionnalités principales

1. **Sélection d'un échantillon** — L'utilisateur sélectionne un objet de référence sur une photographie.
2. **Importation de la photo à analyser** — L'application reçoit une image contenant plusieurs articles.
3. **Détection automatique** — Le moteur de vision recherche les objets similaires et les encadre.
4. **Résultat du comptage** — L'application affiche le nombre d'objets détectés et leur position sur la photo.

## 3. Domaines d'utilisation

- **Commerce :** compter les produits et marchandises.
- **Magasins :** contrôler les stocks.
- **Industrie :** compter les pièces et composants.
- **Électricité :** compter les prises, interrupteurs et équipements.
- **Agriculture :** compter les fruits et légumes.
- **Bâtiment :** compter les matériaux et accessoires.
- **Logistique :** faciliter les inventaires.

## 4. Avantages

- Gain de temps.
- Réduction des erreurs de comptage manuel.
- Utilisation simple depuis un téléphone Android.
- Comptage à partir d'une photographie.
- Résultats visuels avec encadrement des objets.
- Possibilité de traiter différentes catégories d'articles.

## 5. Technologies

La version prototype utilise :

- HTML, CSS et JavaScript.
- Vision par ordinateur.
- Comparaison visuelle d'échantillons.
- Interface adaptée aux téléphones Android.
- Hébergement possible avec GitHub Pages.

> **Important :** le prototype actuel utilise une comparaison de similitude visuelle. Il ne dispose pas encore d'un modèle d'intelligence artificielle universel entraîné pour reconnaître tous les types d'objets.

## 6. Vision future du projet

L'évolution de COUNT VISION AI pourrait intégrer :

1. Reconnaissance automatique de différents types d'objets.
2. Comptage de produits même lorsqu'ils sont partiellement cachés.
3. Détection de plusieurs catégories sur une même photo.
4. Utilisation directe de la caméra du téléphone.
5. Historique des comptages.
6. Exportation des résultats vers Excel et PDF.
7. Fonctionnement hors connexion.

**COUNT VISION AI : photographier, détecter et compter intelligemment.**

L'ambition est de faire de cette application un outil pratique de comptage utilisable dans le commerce, l'industrie, l'agriculture et la vie quotidienne.

## Utilisation de l'application

1. Ouvrir https://issatenor2023-ui.github.io/count-vision-ai/
2. **Photo de référence** : charger une photo contenant un ou plusieurs objets, puis tracer un cadre autour d'**un seul** objet entier (l'échantillon).
3. **Photo à analyser** : charger l'image contenant les objets similaires à compter.
4. Régler la **sensibilité** si besoin, puis lancer l'analyse : le comptage s'affiche et les détections sont entourées.

L'image reste dans le navigateur : rien n'est téléversé. L'application fonctionne aussi hors ligne à partir du fichier `index.html`.

### Installer sur Android (sans APK)

1. Ouvrir https://issatenor2023-ui.github.io/count-vision-ai/ dans **Chrome** sur le téléphone.
2. Appuyer sur le bouton **« Installer l'application »** en haut (ou menu ⋮ → **Installer l'application** / **Ajouter à l'écran d'accueil**).
3. L'icône Compteur IA s'ajoute à l'écran d'accueil ; l'application s'ouvre en plein écran et fonctionne hors ligne.

Il n'y a pas de fichier APK : l'application est une PWA (manifeste + service worker), installée directement par Chrome.

## Fichiers du dépôt

- `index.html` — l'application complète (HTML + CSS + JavaScript), autonome et hors ligne.
- `presentation.html` — la présentation officielle mise en page.
- `logo.png` — le logo officiel (512 × 512, fond transparent).
- `favicon.png` — l'icône d'onglet du navigateur.
- `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` — installation sur Android et fonctionnement hors ligne.
- `README.md` — cette notice.
