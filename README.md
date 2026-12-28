# CivicCode Atlas

An open index of municipal codes for civil engineers and land-development staff.

Every city in California runs on the same state base code (Title 24), but each one
adopts a different edition and scatters its local rules across different titles,
chapters, and publisher sites. There is no common index that says, per city:
*where the code lives, which chapters matter, and what is locally different.*
This dataset is that index.

## Coverage

49 cities, each verified against its official code source in December 2026:

- Santa Clara County: 15 cities
- San Mateo County: 20 cities
- Alameda County: 14 cities

All 49 are on the 2025 California Title 24 editions except Half Moon Bay,
Brisbane, and San Bruno (2022 editions).

## Data

- `data/cities.csv` — one row per city
- `data/cities.json` — the same records as JSON

Fields per city:

| Field | Meaning |
|---|---|
| `city`, `county`, `state` | Location |
| `publisher` | Code publisher (Municode, Qcode, American Legal, eCode360, self-hosted) |
| `code_home_url` | Link to the official code of ordinances |
| `code_home_verified` | Whether the link was confirmed on the official source |
| `building` | Building & construction title/chapters |
| `zoning_land_use` | Zoning / land use title/chapters |
| `subdivisions` | Subdivision title/chapters |
| `grading_stormwater_streets` | Grading, stormwater, streets/encroachment chapters, or an honest note where no standalone chapter exists |
| `adopted_code_edition` | Adopted California code edition and adopting ordinance |
| `last_verified` | Date the record was last checked |
| `notes` | Local quirks worth knowing before you rely on the record |

## Ground rule

No link or chapter number is listed unless it was verified on the official
source. Anything unverified is marked as such, never guessed.

## Contributing

Corrections and new cities are welcome. Open an issue or a pull request with
the official source link for any chapter number you add or change — unverified
entries will not be merged.

## License

MIT. The underlying municipal codes belong to their cities; this project only
indexes where they live and which chapters they use.
