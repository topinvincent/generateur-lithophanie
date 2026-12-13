# Générateur de lithophanies

Outil 100 % navigateur qui transforme une image en lithophanie imprimable en 3D.

**Utiliser l'outil en ligne :** https://topinvincent.github.io/generateur-lithophanie/

## Fonctions

- Import d'une image (glisser-déposer), réglages luminosité, contraste, gamma, lissage, négatif
- Taille de la lithophanie, épaisseurs mini et maxi, bordure, résolution
- Cadres : cadre fenêtre, boîte murale (chambre LED, dos amovible), boîte sur socle
- Lampe lune : sphère creuse au relief lunaire réaliste, ouverture pour LED en bas, photo personnelle en médaillon possible (taille, fondu, position), relief extérieur ou intérieur, socle avec collerette et passage de câble
- Rendu 3D éteint ou allumé : chaud, neutre, froid, néon de couleur au choix, multicolore animé
- Export STL : lithophanie, boîtier, dos, lune, socle (orientés pour l'impression)
- Onglet Impression : réglages conseillés par pièce et PLA estimé (g, m, €)

## Hors ligne

`generateur-lithophanie-hors-ligne.html` contient tout (Three.js inclus) : téléchargez-le et ouvrez-le dans un navigateur, sous Linux, Windows ou macOS, sans connexion.

Moteur 3D : [three.js](https://threejs.org) r128 (licence MIT). Carte de la Lune : texture `moon_1024.jpg` des exemples three.js, convertie en niveaux de gris.
