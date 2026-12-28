# Public register lists

Small CSV files taken from official registers in the UK, the US, France and Norway: who has just opened, been licensed, been sold or is about to run out. A program reads the registers each morning and commits what changed.

Start with [`france/business-sale-prices.csv`](france/business-sale-prices.csv). It gives the lower quartile, median and upper quartile price paid for French bakeries, pharmacies, restaurants, garages and other small businesses, by trade and department, from sale notices published since January 2024.

| Department | Trade | Sales | Lower quartile | Median | Upper quartile |
|---|---|---:|---:|---:|---:|
| All of France | bakery | 6,013 | €60,000 | €145,000 | €290,000 |
| All of France | pharmacy | 2,456 | €390,000 | €950,000 | €1,700,000 |
| Paris | restaurant | 1,780 | €110,000 | €210,000 | €390,000 |
| Finistère | restaurant | 276 | €60,000 | €117,500 | €236,250 |

## Latest entries

Each file in `latest/` holds the newest 25 rows of one list. The pages show the same rows and explain the columns.

| List | Rows in the whole list | Source |
|---|---:|---|
| [New UK lorry and bus operators](https://flintglade.com/registers/uk-new-lorry-bus-operators/) ([CSV](latest/uk-new-lorry-bus-operators.csv)) | 1,000 | Traffic Commissioners, Vehicle Operator Licensing register |
| [UK operator licences with the five-year fee falling due](https://flintglade.com/registers/uk-operator-licence-fee-due/) ([CSV](latest/uk-operator-licence-fee-due.csv)) | 1,463 | Traffic Commissioners, Vehicle Operator Licensing register |
| [New UK food businesses waiting for their first hygiene inspection](https://flintglade.com/registers/uk-new-food-businesses/) ([CSV](latest/uk-new-food-businesses.csv)) | 1,435 | Food Standards Agency, Food Hygiene Rating Scheme |
| [Charities registered in England and Wales in the last 60 days](https://flintglade.com/registers/uk-new-charities/) ([CSV](latest/uk-new-charities.csv)) | 814 | Charity Commission for England and Wales |
| [New US wineries, distilleries, alcohol importers and wholesalers](https://flintglade.com/registers/us-new-alcohol-permits/) ([CSV](latest/us-new-alcohol-permits.csv)) | 21 | TTB list of permittees |
| [US mines and quarries that opened, idled or changed hands](https://flintglade.com/registers/us-mines-opened-sold-idled/) ([CSV](latest/us-mines-opened-sold-idled.csv)) | 664 | Mine Safety and Health Administration, Mines data set |
| [French shops, restaurants and small businesses just sold, with prices](https://flintglade.com/registers/france-shops-restaurants-sold/) ([CSV](latest/france-shops-restaurants-sold.csv)) | 7,597 | BODACC (DILA) |
| [New Norwegian companies by trade, in English](https://flintglade.com/registers/norway-new-companies/) ([CSV](latest/norway-new-companies.csv)) | 1,671 | Brønnøysund Register Centre |

## Reading the files

All files are UTF-8 CSV with a header row and ISO dates.

- **Register dates and reading dates.** Some registers print the date of an entry (France, Norway, UK charities, US mines). Others publish only today's list. For those, the date is the day an entry first appeared in our reading.
- **French trades** are worked out from the wording of the notice, so a few are wrong. Notices with no price, or a price under €1,000, are not counted in the price table. Two notices for one sale are counted once.
- **People.** Sole traders and partnerships are left out of the UK operator lists. Private buyers and sellers in France appear as "(private individual)". Charity trustees, phone numbers and private email addresses are left out.

## Licences

The data belongs to its publishers and keeps their terms: [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) for the UK, US public domain, [Licence Ouverte 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/) for France and [NLOD 2.0](https://data.norge.no/nlod/en/2.0) for Norway. Contains public sector information licensed under the Open Government Licence v3.0. Flintglade is not connected with any of the publishers.

To have an entry left out, write to support@flintglade.com.
