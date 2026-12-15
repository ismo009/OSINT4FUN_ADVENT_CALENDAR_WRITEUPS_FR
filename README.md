# OSINT4FUN — Calendrier de l'Avent : write-ups (FR)

Mes solutions, en français, pour les défis du calendrier de l'Avent OSINT4FUN.
Chaque jour a son dossier. Il contient le write-up (`.md`), l'image du défi et les captures d'écran de la résolution.

> ℹ️ **À propos des write-ups :** je résous les défis moi-même et je prends mes notes pendant la résolution. Ensuite, une IA réécrit ces notes pour les rendre plus claires et plus faciles à lire. La démarche, les étapes et les réponses sont les miennes.

> ⚠️ **Spoilers :** les réponses sont données dans chaque write-up. Si vous voulez chercher vous-même, ne lisez pas plus loin.

## Défis

| Jour | Question | Techniques | Write-up |
|---|---|---|---|
| 1 | Quel est le numéro du vol que je vais prendre ? | Analyse visuelle, métadonnées EXIF (GPS), suivi de vols | [jour1/1.md](jour1/1.md) |
| 2 | De combien était l'augmentation de salaire (brut) ? | Recherche d'image inversée, Street View, accords d'entreprise (Légifrance) | [jour2/2.md](jour2/2.md) |
| 3 | Quelle est la phrase cachée sur le panneau du musée ? | Analyse visuelle, recherche d'image inversée, plan du musée, visite virtuelle 360° | [jour3/3.md](jour3/3.md) |
| 4 | Quel est le nom de la mascotte peu connue de la garnison ? | Décodage Morse (audio), recherche historique (Verdun, fort de Vaux) | [jour4/4.md](jour4/4.md) |
| 5 | Quel est le nom du navire secouru par un Breguet Atlantic ? | Recherche d'image inversée, archives de presse numérisées (Gallica, OCR) | [jour5/5.md](jour5/5.md) |
| 6 | Quel Pokémon, et qui a signé la carte, à quel événement ? | Numéro de certification PSA, recherche Google, code source d'une page (JSON Next.js) | [jour6/6.md](jour6/6.md) |
| 7 | Quels jeux étaient 8e et 25e du Top 25 de Game Over! (1996) ? | Wayback Machine, deviner un nom de domaine (`.co.uk`) | [jour7/7.md](jour7/7.md) |
| 8 | Quel morceau passe sur la « Radio Plage » de l'hôtel, et quel est son numéro sur l'album ? | Recherche d'image inversée, Street View, site de l'hôtel, playlist Spotify | [jour8/8.md](jour8/8.md) |
| 9 | Quel joueur porte une cravate noire et verte dans les miniatures d'une série UHC Minecraft de 2013 ? | Recherche Google, wiki de fans (Fandom), vidéos YouTube | [jour9/9.md](jour9/9.md) |
| 10 | Quel conte, quel réalisateur, où sont les cibles de la boule de neige, et que dit le panneau près de la porte ? | Recherche Google, Wikipedia, extraction d'images d'une vidéo (yt-dlp, ffmpeg), lieux de tournage, monuments classés, Google Maps 3D, Street View | [jour10/10.md](jour10/10.md) |
| 11 | Sur l'Instagram de l'hôtel, quel compte a publié une photo de la mascotte fin juillet 2026 ? | Recherche d'image inversée (Google Lens), suite du jour 1, Google Maps (vs OpenStreetMap), itinéraire, page de lieu Instagram | [jour11/11.md](jour11/11.md) |
| 12 | Qui a imprimé le chromo Guérin-Boutron, qui est Tom Tit, quelle marque bordelaise, quel site, et qui l'a rachetée ? | Lecture d'une inscription, notices du Mucem, Wikipedia, revues de sociétés savantes (PDF), sites de passionnés, recoupement de sources | [jour12/12.md](jour12/12.md) |

## Outils utilisés

- **exiftool** / exif.tools : lire les métadonnées des images (GPS, date, appareil)
- **Google Maps** / **Street View** : vérifier des coordonnées et des lieux, faire le tour des boutiques, retrouver un bâtiment en vue 3D et lire les panneaux sur sa façade
- **Google Lens** : recherche d'image inversée pour trouver un lieu
- **Décodeur Morse audio** (International Morse Decoders) : transformer un fichier `.wav` en texte
- **Légifrance** : textes officiels français, dont les accords d'entreprise
- **Gallica** (BnF) : archives de presse numérisées, avec recherche plein texte (OCR) dans tous les numéros
- **Spotify** : lire une playlist publique et retrouver l'album d'un morceau, avec son numéro de piste
- **Wayback Machine** (Internet Archive) : voir un site disparu tel qu'il était à une date donnée, à partir de son adresse
- **PSA Cert Verification** : retrouver la fiche d'une carte notée à partir du numéro sur son boîtier
- **Visites virtuelles 360°** (Matterport) : se promener dans un lieu (ici un musée) et lire les panneaux comme sur place
- **FlightAware** / **Flightradar24** : retrouver des vols et des lignes aériennes
- **yt-dlp** / **ffmpeg** : télécharger un passage d'une vidéo YouTube et le découper en images
- **movie-locations.com** : retrouver les lieux de tournage d'un film, scène par scène
- **Historic England** (British Listed Buildings) : fiche et coordonnées précises des monuments classés au Royaume-Uni
- **Wikis de fans** (Fandom) : retrouver les participants et les dates d'une série YouTube
- **Recherche Google** : identifier des objets, des logos et des billets

## Organisation

```
jourN/
├── N.md                     # write-up du jour
├── 01-photo-challenge.png   # fichier du défi
├── 02-….png, 03-….png …     # captures, dans l'ordre du write-up
└── NN-validation.png        # réponse validée
```
