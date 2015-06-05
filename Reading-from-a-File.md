PhpSoda always submits all of its data to Socrata as JSON but [upsert()](https://github.com/allejo/PhpSoda/wiki/Writing-to-a-Dataset#upsert) and [replace()](https://github.com/allejo/PhpSoda/wiki/Writing-to-a-Dataset#replace) can "deal" with more formats.

## Handling JSON

#### Reading from a file

Uploading data from a JSON file is as simple as calling PHP's [`file_get_contents()`](http://php.net/manual/en/function.file-get-contents.php) and storing it in a variable.

```php
$json = file_get_contents("path/to/dataset.json");

$ds->upsert($json);
```

## Handling CSV

PhpSoda doesn't handle CSV internally but it does provide a CSV to JSON conversion by using the **CsvConverter** class.

#### Reading CSV from a string

If you have CSV stored in a string, pass it to a new **CsvConverter** instance and then pass that instance to the dataset object.

```php
$csv = new CsvConverter($csvString);

$ds->upsert($csv);
```

#### Reading from a CSV file

To read from a file, you may use the static function **fromFile()** and then pass it to the dataset object.

```php
$csv = CsvConverter::fromFile("path/to/dataset.csv");

$ds->upsert($csv);
```