# Générateur de cercle KML

Un outil web tout simple pour créer un fichier **`.kml`** (un cercle) à importer dans **Google MyMaps**, Google Earth ou tout logiciel cartographique.

👉 **[Ouvrir l'outil](https://ginetteguy.github.io/generate-kml/)**

## À quoi ça sert

Google MyMaps ne sait pas dessiner un cercle à partir d'un centre et d'un rayon. Cet outil contourne le problème : il génère un **polygone à plusieurs points** qui approxime un cercle, exporté au format KML prêt à importer.

## Fonctionnalités

- Saisie de la **latitude**, **longitude** et du **rayon** (en mètres)
- **Aperçu en temps réel** sur une carte (OpenStreetMap / Leaflet)
- **Clic sur la carte** pour placer le centre directement
- Réglage du **lissage** (nombre de points du cercle)
- **Téléchargement** du fichier `cercle.kml`
- Bouton d'accès direct à **Google MyMaps**

## Comment l'utiliser

1. Renseigne le centre (latitude / longitude) et le rayon, ou clique sur la carte.
2. Vérifie l'aperçu du cercle.
3. Clique sur **Télécharger le KML**.
4. Ouvre **Google MyMaps** → crée ou ouvre une carte → **Importer** → choisis le fichier `cercle.kml`.

## Technique

- 100 % statique : une seule page `index.html`, **aucun serveur** nécessaire.
- Carte fournie par [Leaflet](https://leafletjs.com/) + tuiles [OpenStreetMap](https://www.openstreetmap.org/).
- L'ordre des coordonnées en KML est `longitude,latitude,altitude`.

## Licence

Libre d'utilisation et de modification.
