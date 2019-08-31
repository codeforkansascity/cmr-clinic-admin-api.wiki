Statutes are imported `doc/LIST OF CRIMES ELIGIBLE FOR EXPUNGEMENT.docx` and `doc/LIST OF CRIMES not eligible for expungement.docx`.

They can be seeded using `php artisan db:seed` or individually by  `php artisan db:seed --class=StatuteSeeder`.

This works by calling an invokable class `App\Lib\ParseCrimes` 
```
(new \App\Lib\ParseCrimes)('file_name');

or

$parser = new \App\Lib\ParseCrimes;
$parser('file_name')

```
This extracts the compressed XML file contained in the DOCX converts tags and loads each line as a string into an array. Then parser reads lines that have a sentence followed by a statute number. 
```
Alteration or removal of item numbers with intent to deprive owner 		570.085
```
Then separates and save the data into a new statute.
 
As long a the description is all on 1 line and the statute number has at least 3 digits it should read it correctly. 