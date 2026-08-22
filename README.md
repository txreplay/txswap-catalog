# txfolio-catalog

Catalogue d'identification hors-ligne de txFolio, régénéré chaque vendredi
depuis [tcgdex/cards-database](https://github.com/tcgdex/cards-database) par la
CI du dépôt principal.

La release `latest` porte deux assets :

- `catalog.db` — la base SQLite que l'app télécharge
- `manifest.json` — `generatedAt`, `cards`, `bytes`, `sha256`

URLs stables :

```
https://github.com/txreplay/txfolio-catalog/releases/latest/download/manifest.json
https://github.com/txreplay/txfolio-catalog/releases/latest/download/catalog.db
```
