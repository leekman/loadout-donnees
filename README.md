# loadout-donnees

Paquet de **données publiques** (routage, adresses, fond de carte) pour une application Android qui fonctionne
hors ligne. Il ne contient **aucune donnée personnelle** : uniquement des données ouvertes redistribuées.

L'application télécharge ce paquet une fois, vérifie les sommes SHA-256 de `manifest.json`, puis n'a plus besoin
du réseau.

## Contenu d'une version

| Fichier | Contenu | Licence |
|---|---|---|
| `valhalla_tiles.tar.zst` | tuiles de routage [Valhalla](https://github.com/valhalla/valhalla) 3.9.x : Nord-Pas-de-Calais, Flandre occidentale, Hainaut | ODbL 1.0 |
| `adresses.sqlite.zst` | index d'adresses SQLite (FTS5) : BAN Nord et Pas-de-Calais, BeST Flandre occidentale et Hainaut | Licence Ouverte 2.0 (France), CC BY 4.0 (Belgique) |
| `fond.pmtiles` | fond de carte vectoriel (PMTiles, zoom ≤ 14), même emprise | ODbL 1.0 |
| `carte-assets.zip` | style, polices et icônes du fond de carte | voir ci-dessous |
| `manifest.json` | version, tailles, sommes SHA-256 et attributions des fichiers ci-dessus | — |

Les URL du manifeste sont relatives : tous les fichiers d'une version sont dans la même release.
Pour viser toujours la dernière version : `https://github.com/leekman/loadout-donnees/releases/latest/download/manifest.json`.

## Licences et attributions

- **Cartes et routage** : © contributeurs [OpenStreetMap](https://www.openstreetmap.org/copyright), licence
  [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Extraits Geofabrik pour les tuiles de routage, builds
  [Protomaps](https://protomaps.com) pour le fond de carte. Ces fichiers sont des bases de données dérivées
  d'OpenStreetMap : elles restent sous ODbL.
- **Adresses en France** : [Base Adresse Nationale](https://adresse.data.gouv.fr), [Licence Ouverte 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/).
- **Adresses en Belgique** : *Adresses : BeST Address / SPF BOSA*, licence
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) ([opendata.bosa.be](https://opendata.bosa.be/)).
- **Polices** (`carte-assets.zip`) : Noto Sans, [SIL Open Font License 1.1](https://openfontlicense.org), via
  [protomaps/basemaps-assets](https://github.com/protomaps/basemaps-assets).
- **Icônes** (`carte-assets.zip`) : dérivées de [tangrams/icons](https://github.com/tangrams/icons), licence MIT.
- **Style** : [@protomaps/basemaps](https://github.com/protomaps/basemaps), BSD-3-Clause.

## Vérifier un fichier

```sh
shasum -a 256 valhalla_tiles.tar.zst   # doit égaler le sha256 du fichier dans manifest.json
```
