# Public register lists

Small CSV files taken from official registers in the UK, the US, France and Norway: who has just opened, been licensed, been sold or is about to run out. Updated daily.

Start with [`france/business-sale-prices.csv`](france/business-sale-prices.csv). It gives the lower quartile, median and upper quartile price paid for French bakeries, pharmacies, restaurants, garages and other small businesses, by trade and department, from sale notices published since January 2024.

| Department | Trade | Sales | Lower quartile | Median | Upper quartile |
|---|---|---:|---:|---:|---:|
| All of France | bakery | 6,030 | €60,000 | €145,000 | €290,000 |
| All of France | pharmacy | 2,461 | €390,000 | €950,000 | €1,700,000 |
| Paris | restaurant | 1,782 | €110,000 | €210,000 | €390,000 |
| Finistère | restaurant | 277 | €60,000 | €115,000 | €235,000 |

## Latest entries

Each file in `latest/` holds the newest 25 rows of one list.

| List | Rows in the whole list | Source |
|---|---:|---|
| [New UK lorry and bus operators](https://flintglade.com/registers/uk-new-lorry-bus-operators/) ([CSV](latest/uk-new-lorry-bus-operators.csv)) | 1,051 | Traffic Commissioners, Vehicle Operator Licensing register |
| [UK operator licences with the five-year fee falling due](https://flintglade.com/registers/uk-operator-licence-fee-due/) ([CSV](latest/uk-operator-licence-fee-due.csv)) | 1,241 | Traffic Commissioners, Vehicle Operator Licensing register |
| [UK operators allowed more vehicles](https://flintglade.com/registers/uk-lorry-fleets-growing/) ([CSV](latest/uk-lorry-fleets-growing.csv)) | 26 | Traffic Commissioners, Vehicle Operator Licensing register |
| [New UK food businesses waiting for their first hygiene inspection](https://flintglade.com/registers/uk-new-food-businesses/) ([CSV](latest/uk-new-food-businesses.csv)) | 1,589 | Food Standards Agency, Food Hygiene Rating Scheme |
| [Charities registered in England and Wales in the last 60 days](https://flintglade.com/registers/uk-new-charities/) ([CSV](latest/uk-new-charities.csv)) | 790 | Charity Commission for England and Wales |
| [Employers newly licensed to sponsor UK work visas](https://flintglade.com/registers/uk-new-visa-sponsors/) ([CSV](latest/uk-new-visa-sponsors.csv)) | 203 | Home Office, register of licensed sponsors |
| [Employers no longer on the UK visa sponsor list](https://flintglade.com/registers/uk-visa-sponsors-removed/) ([CSV](latest/uk-visa-sponsors-removed.csv)) | 379 | Home Office, register of licensed sponsors |
| [New US wineries, distilleries, alcohol importers and wholesalers](https://flintglade.com/registers/us-new-alcohol-permits/) ([CSV](latest/us-new-alcohol-permits.csv)) | 21 | TTB list of permittees |
| [Pending liquor license applications in New York](https://flintglade.com/registers/new-york-pending-liquor-licenses/) ([CSV](latest/new-york-pending-liquor-licenses.csv)) | 3,061 | New York State Liquor Authority, pending licenses |
| [Pending liquor license applications in Texas](https://flintglade.com/registers/texas-pending-liquor-licenses/) ([CSV](latest/texas-pending-liquor-licenses.csv)) | 617 | Texas Alcoholic Beverage Commission, pending new applications |
| [US mines and quarries that opened, idled or changed hands](https://flintglade.com/registers/us-mines-opened-sold-idled/) ([CSV](latest/us-mines-opened-sold-idled.csv)) | 676 | Mine Safety and Health Administration, Mines data set |
| [French shops, restaurants and small businesses just sold, with prices](https://flintglade.com/registers/france-shops-restaurants-sold/) ([CSV](latest/france-shops-restaurants-sold.csv)) | 7,345 | BODACC (DILA) |
| [New Norwegian companies by trade, in English](https://flintglade.com/registers/norway-new-companies/) ([CSV](latest/norway-new-companies.csv)) | 1,615 | Brønnøysund Register Centre |

## Columns

Dates are ISO. Where a register prints no date for an entry, the date is the day it first appeared.

| Column in `business-sale-prices.csv` | Meaning |
|---|---|
| `department` | French department, or `All of France` |
| `trade`, `trade_fr` | Trade in English and French |
| `sales` | Number of priced sale notices |
| `lower_quartile_eur`, `median_eur`, `upper_quartile_eur` | A quarter, half and three quarters of sales were below this price |

## Licences

The data belongs to its publishers and keeps their terms: [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) for the UK, US public domain, [Licence Ouverte 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/) for France and [NLOD 2.0](https://data.norge.no/nlod/en/2.0) for Norway. The liquor license files come from the New York and Texas open data portals. Contains public sector information licensed under the Open Government Licence v3.0.

To have an entry removed, write to support@flintglade.com.
