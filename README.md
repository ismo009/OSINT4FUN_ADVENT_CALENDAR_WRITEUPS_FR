# OSINT4FUN — Calendrier de l'Avent : write-ups (FR)

Mes solutions, en français, pour les défis du calendrier de l'Avent OSINT4FUN.
Chaque jour a son dossier. Il contient le write-up (`.md`), l'image du défi et les captures d'écran de la résolution.

> ⚠️ **Spoilers :** les réponses sont données dans chaque write-up. Si vous voulez chercher vous-même, ne lisez pas plus loin.

## Défis

| Jour | Question | Techniques | Write-up |
|---|---|---|---|
| 1 | Quel est le numéro du vol que je vais prendre ? | Analyse visuelle, métadonnées EXIF (GPS), suivi de vols | [jour1/1.md](jour1/1.md) |

## Outils utilisés

- **exiftool** / exif.tools : lire les métadonnées des images (GPS, date, appareil)
- **Google Maps** : vérifier des coordonnées et des lieux
- **FlightAware** / **Flightradar24** : retrouver des vols et des lignes aériennes
- **Recherche Google** : identifier des objets, des logos et des billets

## Organisation

```
jourN/
├── N.md        # write-up du jour
└── *.png/jpg   # image du défi + captures
```
