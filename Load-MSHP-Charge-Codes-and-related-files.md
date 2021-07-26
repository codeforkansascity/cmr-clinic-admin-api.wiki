# 25-July02921 Load




| File | Lines | Records |
| ----- | ----- | ---- |
|  May2021ChargeCodeManual-cleaned.csv |  2975 |  2642 |
| ChargeCodeCSV2021-5-3.csv    |  8273 |  8270 |
|  NCICCSV2021-5-3.csv         |   453 |   453 |
| NCICModifiersCSV2021-5-3.csv | 19957 | 19957 |

* Lines: used `wc -l`
* Records: SQL `select count(*)...`
* Command to load `php artisan cmr:import-mshp-data`
* file are in `pdata`
* `May2021ChargeCodeManual-cleaned.csv` was created from `May2021ChargeCodeManual.csv` by filtering out heading lines.


