# Official free supplier lookups by country

A small open dataset: for each of 23 countries, the official, free web lookup where anyone can check a company's tax or business registration number, who runs it, what it shows and what language it is in.

It is meant for accounts payable, procurement and compliance teams, researchers and developers who need to know *where* to check a supplier's registration in a given country, straight from the government source.

| File | Format |
|---|---|
| `official-registers.csv` | CSV, UTF-8, one row per country |
| `official-registers.json` | The same rows as JSON |

## Columns

| Column | Meaning |
|---|---|
| `country_code` | ISO 3166-1 alpha-2 code |
| `country` | Country name in English |
| `region` | Broad region |
| `id_name` | The registration or tax number a supplier should give you |
| `lookup_name` | Name of the official lookup service |
| `run_by` | The public body that runs it |
| `lookup_url` | Link to the official lookup |
| `lookup_language` | `en`, `local` or both |
| `notes` | What you can search by and what the lookup shows |
| `guide_url` | A step-by-step guide to that lookup |
| `last_reviewed` | Date the row was last checked against the official site |

## Coverage

Japan, Australia, Singapore, Hong Kong, Taiwan, Israel, Poland, Czech Republic, Romania, Slovenia, Slovakia, Latvia, Lithuania, Estonia, United States, Canada, Colombia, Brazil, Argentina, Chile, Norway, France, United Kingdom.

Every link points to the government body's own site. Rows are reviewed by hand; if a lookup moves or changes, please open an issue.

## Licence and citation

Licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). Please credit "Eklekta VendorCheck, Official free supplier lookups by country". See `CITATION.cff`.

The same table is published, with more context, at https://vendorcheck.eklekta.net/official-registers/

Maintained by the Eklekta VendorCheck team (TRM MAGURA, Romania). Contact: trm.magura@outlook.com
