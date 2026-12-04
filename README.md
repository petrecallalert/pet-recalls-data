# U.S. Pet Recalls Dataset

Every U.S. pet food, treat, medicine, and supply recall published at [PetRecallAlert.com](https://petrecallalert.com/?from=github), in one CSV file. Each record was checked against the official notice before it was published, and each one links to its page on the site, which links to the official notice.

- **File:** [`data/recalls.csv`](data/recalls.csv)
- **Records:** more than 800 recalls and safety notices since March 18, 2011 (updated daily)
- **Pets covered:** dogs, cats, birds, fish, reptiles, rabbits and small pets, horses and farm animals, primates, and exotic pets
- **Sources:** FDA (animal and veterinary recalls and the Enforcement Report), CPSC, company notices, and independent safety warnings
- **License:** free to use for any purpose, including commercial use, with credit to PetRecallAlert.com ([Creative Commons Attribution 4.0](LICENSE))

Want an email when a new recall matches your pets or the brands you buy? [Free recall alerts at PetRecallAlert.com](https://petrecallalert.com/?from=github#signup).

## Columns

| Column | What it holds |
| --- | --- |
| announced_date | Date the recall or notice was announced (YYYY-MM-DD) |
| title | Brand, product, and what it is for |
| type | `recall` or `safety notice` (a warning from an expert group, not a recall) |
| source | Who announced it: `FDA`, `CPSC`, `Company` (a notice on the maker's or seller's own site), or `Other` |
| company | The company named in the notice |
| brands | Brand names, separated by semicolons |
| pets | Animals it applies to, separated by semicolons (dog, cat, bird, fish, small_pet, reptile, farm, primate, exotic; `other` means the notice names no animal) |
| product_type | `food_treats`, `drugs_supplements`, `supplies`, `vaccines_biologics`, or `pesticides` |
| reason | Why it was recalled, in plain words, from the official notice |
| where_sold | States and stores, copied from the official notice |
| status | `open` or `closed` (closed by the agency) |
| url | The record's page at PetRecallAlert.com, with a link to the official notice |

## Good to know

- Before December 14, 2023, records come from the FDA Enforcement Report and the CPSC recall list, so a recall announced only by a company or another agency before then may be missing.
- A recall listed twice by two sources (a company announcement and the FDA Enforcement Report entry weeks later) is merged into one record.
- The official notice is always the final word. Check it before acting on a record.
- No recall on record does not mean a product is safe.

## Credit

Please credit **PetRecallAlert.com** and link to https://petrecallalert.com when you use or share this data. Example: "Source: PetRecallAlert.com pet recall dataset."

## Live copies

The same data is served live at [petrecallalert.com/data/recalls.csv](https://petrecallalert.com/data/recalls.csv), as an [RSS feed](https://petrecallalert.com/feed.xml) of the 50 newest records, and as a [plain-text list](https://petrecallalert.com/llms-full.txt). This repository copies the CSV once a day.

## Corrections

Found a mistake or a missing recall? Use [Report an Issue](https://petrecallalert.com/report/) on the site or email admin@petrecallalert.com. Every correction is logged on the site with its date.

Published by SatSites, a free public service.
