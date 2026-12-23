# Générateur de lithophanies

Outil 100 % navigateur qui transforme une image en lithophanie imprimable en 3D.

**Utiliser l'outil en ligne :** https://topinvincent.github.io/generateur-lithophanie/

## Fonctions

- Import d'une image (glisser-déposer), réglages luminosité, contraste, gamma, lissage, négatif
- Taille de la lithophanie, épaisseurs mini et maxi, bordure, résolution
- Texte illuminé sur tous les modèles, police au choix (7 polices ou police importée .ttf/.otf) : bas de la lithophanie ou du panorama, gravé de l'intérieur dans le socle de la lune et du ballon, gravé au dos du panneau du panier (caisson LED arrière), bandeau sous la silhouette
- Cadres : cadre fenêtre, boîte murale, boîte sur socle ; dos intégré au boîtier par défaut (une seule pièce, imprimée dos sur le plateau, sans support) ou dos amovible séparé
- Export « Plateau complet » : toutes les pièces du modèle rangées dans un seul STL, pour une seule impression
- Lampe lune : sphère creuse au relief lunaire réaliste, ouverture pour LED en bas, photo personnelle en médaillon possible (taille, fondu, position), relief extérieur ou intérieur, socle avec collerette et passage de câble
- Ballon de basket : sphère avec coutures en creux et grain, numéro caché (1 à 3 caractères) qui n'apparaît qu'allumé, photo en médaillon possible, socle rond ou cadre panier mural (demi-ballon, demi-cercle et demi-filet imprimables) ; une photo ajoutée prend la place du numéro
- Silhouette détourée : photo d'un objet sur fond uni (ex. une basket), détourage automatique, lithophanie découpée au contour, inclinaison réglable (−60 à 60°), socle lumineux en option (fente, gorge pour ruban LED avec sortie de câble, chambre réfléchissante)
- Veilleuse nuage « Songe » : cadre en nuage de couleur (150 à 214 mm), plaques en forme de nuage glissées par la droite et retenues par un cran ; motifs ourson, baleine, renard, montgolfière, prénom ou image personnelle ; face lisse devant (image cachée éteinte) ou relief devant ; cadre d'une seule pièce ou caisson + façade
- Panorama courbe : photo panoramique en arc de cercle réglable (20 à 240°), socle imprimable avec rainure et gorge pour ruban LED 5 V, découpe automatique en plusieurs pièces selon la taille du plateau
- Rendu 3D éteint ou allumé : chaud, neutre, froid, néon de couleur au choix, multicolore animé
- Export STL : lithophanie, boîtier, dos, lune ou ballon, socle, cadre panier, panier et filet, silhouette, pied (orientés pour l'impression)
- Onglet Impression : réglages conseillés par pièce et PLA estimé (g, m, €)
- Étiquette LumiFrame en PDF, à la taille du modèle : logo, nom du modèle, vue 3D, dimensions, titre libre ; noir et blanc ou couleur
- Noms des modèles : Plume, Vitrail, Lucarne, Veillée, Horizon, Allure, Séléné, Clair de lune, Rebond, Capitaine, Swish, Songe
- Notice de montage PDF pour le modèle choisi : vues 3D éteint / allumé / dos, matériel, fichiers, étapes numérotées, réglages d'impression

## Hors ligne

`generateur-lithophanie-hors-ligne.html` contient tout (Three.js inclus) : téléchargez-le et ouvrez-le dans un navigateur, sous Linux, Windows ou macOS, sans connexion.

Moteur 3D : [three.js](https://threejs.org) r128 (licence MIT). Carte de la Lune : texture `moon_1024.jpg` des exemples three.js, convertie en niveaux de gris. Police de l'étiquette : [Figtree](https://github.com/erikdkennedy/figtree) (licence SIL OFL). Dessins de la veilleuse nuage : originaux.
