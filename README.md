# Métadonnées Photo (`stripper`)

Application web progressive (PWA) **100 % locale** permettant de lire, supprimer et ajouter des métadonnées photo directement dans le navigateur, sans serveur ni envoi de fichiers.

## Fonctionnalités

### 1. Extraire
- Lit les métadonnées **EXIF/TIFF**, **GPS** (avec lien OpenStreetMap), **IPTC/Photoshop**, **XMP**, commentaires **JPEG (`COM`)**, blocs **PNG** (`tEXt`, `zTXt`, `iTXt`, `eXIf`, `tIME`) et **WebP** (`EXIF`, `XMP `, `ICCP`).
- Détection et résumé des données sensibles (localisation, appareil, auteur, numéro de série, etc.).
- Recherche instantanée, copie en texte et export **JSON**.

### 2. Supprimer
- Réencode l’image via `<canvas>` pour retirer les métadonnées (en préservant l’orientation visuelle).
- **Pixelisation manuelle** de zones (visages, plaques, adresses) avant export.
- Option JPEG : conserver **uniquement** la date, le fabricant et le modèle (liste blanche stricte ; suppression de la position GPS, `MakerNote`, numéros de série, propriétaire, orientation EXIF et miniature).
- **Qualité d’encodage réglable** (70 % à 98 %).

### 3. Ajouter
- Import **multi-photos** (JPEG, PNG, HEIC) avec barre de miniatures.
- **Recadrage interactif** (ratio libre, `1:1`, `4:3`, `16:9`, `3:4`) appliqué **avant** l’horodatage.
- Écriture des champs EXIF (date/heure, GPS, fabricant, modèle, auteur, copyright, description).
- Option de **bandeau horodaté** incrusté dans les pixels avec opacité réglable et aperçu du texte.
- **Qualité JPEG réglable** (70 % à 98 %).
- Contrôle de cohérence par rapport aux métadonnées d’origine, relecture de vérification et téléchargement individuel ou groupé.

### Transverse
- Empreintes **SHA-256** des originaux et copies (`crypto.subtle`).
- **Journal des actions** local (200 entrées max dans `localStorage`, sans stockage des coordonnées GPS brutes, exportable en JSON).
- **Thème** clair, sombre ou automatique.
- Navigation clavier sur les onglets (`←` / `→`, `Début` / `Fin`).
- Fonctionnement **hors-ligne** via Service Worker (`sw.js`) une fois hébergé en HTTPS.

## Confidentialité et sécurité
- Aucune image n’est envoyée à un serveur : tout est traité localement dans le navigateur.
- Aucune police ou feuille de style externe n’est chargée au démarrage.
- La conversion **HEIC/HEIF** utilise `heic2any@0.0.4` chargée à la demande depuis jsDelivr avec vérification **SRI** (`sha384`).
- Politique de sécurité du contenu (**CSP**) et `referrer-policy: no-referrer` intégrées dans `index.html`.
- Garde-fous de taille (`50 Mo` max) et de résolution (`60 MP` max).

## Utilisation
Ouvrez simplement `index.html` dans un navigateur moderne ou déployez le dépôt sur **GitHub Pages** (HTTPS requis pour l’installation PWA et le mode hors-ligne).

---

Par **Hermann KEKE**.
