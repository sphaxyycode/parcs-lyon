# Un parc à moins de 300 m ? Pas pour un habitant sur deux.

Carte interactive de l'accès aux espaces verts publics dans la Métropole de Lyon.

### [Ouvrir la carte →](https://sphaxyycode.github.io/parcs-lyon/)

[![La carte : à gauche, le récit et les chiffres clés ; à droite, les carreaux de 200 m colorés selon le niveau de vie et l'accès aux parcs](apercu.png)](https://sphaxyycode.github.io/parcs-lyon/)

## Ce que montre la carte

Environ **700 000 habitants**, soit 53 % de la population étudiée, n'ont pas d'espace vert public d'au moins 0,5 ha à moins de 300 m. La part est de 36 % à Lyon et de 62 % dans les 57 autres communes.

| Chapitre | Question |
|---|---|
| 1. Le constat | Où habite-t-on loin d'un parc ? |
| 2. Les plus modestes | Dans les secteurs d'appartements, qui est le moins bien servi ? |
| 3. Par commune | Combien d'habitants sont concernés, et quelle part de la commune ? |
| 4. Et à pied ? | Que devient le résultat si l'on suit les rues au lieu de la ligne droite ? |

On peut chercher une adresse, puis cliquer sur un carreau pour lire ses valeurs.

## La méthode en bref

1. Garder les espaces verts publics d'au moins 0,5 ha (341 sur 1 219).
2. Tracer la zone située à moins de 300 m, en ligne droite. C'est le repère de l'OMS Europe, qui propose 0,5 à 1 ha à 300 m du domicile.
3. Mesurer la part de chaque carreau de 200 m hors de cette zone, et l'appliquer à sa population.
4. Croiser ce résultat avec le niveau de vie, dans les carreaux où l'on vit surtout en appartement.
5. Refaire la mesure le long des rues et des chemins, pour comparer.

Les calculs sont faits dans QGIS, et le site est exporté avec [PubMap](https://github.com/sphaxyycode/pubmap).

## Les limites

- **Le seuil compte beaucoup.** 28 % des habitants seraient sans parc proche si l'on comptait tous les espaces, 70 % si l'on exigeait 1 ha.
- **Les entrées des parcs sont inconnues**, et leur qualité n'est pas mesurée : une place minérale de 0,5 ha compte comme un parc.
- **Les revenus sont des moyennes par carreau.** L'INSEE estime ceux des carreaux de moins de 11 ménages ; la carte le signale.

## Les données

| Donnée | Source | Licence |
|---|---|---|
| Parcs, places et jardins ; communes | [Métropole de Lyon](https://data.grandlyon.com/portail/fr/jeux-de-donnees/parcs-places-jardins-indice-canopee-metropole-lyon/info), extraction du 6 décembre 2026 | Licence Ouverte |
| Population et niveau de vie, carreaux de 200 m | [INSEE, Filosofi 2021](https://www.insee.fr/fr/statistiques/8735162) | Licence Ouverte |
| Rues et chemins (chapitre 4) | © les contributeurs d'[OpenStreetMap](https://www.openstreetmap.org/copyright) | ODbL |

Fond de carte : OpenFreeMap, © OpenMapTiles, données OpenStreetMap. Recherche d'adresse : Base Adresse Nationale et IGN.

## Ouvrir la carte sur son ordinateur

Le site est statique : des fichiers HTML, CSS, JavaScript et GeoJSON, sans serveur applicatif ni base de données. Un double-clic sur `index.html` ne suffit pas toujours, car les navigateurs peuvent bloquer la lecture des données. Il vaut mieux lancer un petit serveur local :

```bash
git clone https://github.com/sphaxyycode/parcs-lyon.git
cd parcs-lyon
python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000.

Le fichier vide `.nojekyll` est nécessaire : sans lui, GitHub Pages ignore `data/_territoire.geojson`, le contour de la Métropole.

## Le cadre

Travail universitaire de webmapping, décembre 2026. La carte est signée par *Prisme urbain*, un bureau d'études, pour le *Collectif Parcs pour tous*, une association d'habitants. **Ces deux structures sont fictives ; les données sont réelles.**
