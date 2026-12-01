# Note Google INFOCONSEIL95

Ce dépôt publie `avis.json`, la note Google de la fiche INFOCONSEIL95,
lue par le site https://infoconseil95.com à chaque ouverture.

Le workflow `.github/workflows/avis.yml` interroge Google Places API (New)
toutes les heures. La clé API est stockée dans le secret
`GOOGLE_PLACES_API_KEY` et n'apparaît jamais dans ce dépôt.
