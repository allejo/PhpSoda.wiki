Fetching a dataset from Socrata requires two objects, a `SodaClient` and a `SodaDataset`.

#### Example

```php
// Create a client with information about the API to handle tokens and authentication
$sc = new SodaClient("opendata.socrata.com");

// Access a dataset based on the API end point
$ds = new SodaDataset($sc, "pkfj-5jsd");
$ds->getDataset();
```

### Using Simple Filters

SoQL supports [simple filters](http://dev.socrata.com/docs/filtering.html) and to make use of them with this library, simply pass the query as a string or an array.

#### Example as a String
```php
$simpleFilter = "state=AR";

// Fetch the dataset into an associative array
$results = $ds->getDataset($simpleFilter);
```

#### Example as an array
```php
$arrayFilter = array("state" => "AR");

// Fetch the dataset into an associative array
$results = $ds->getDataset($arrayFilter);
```

### Using SoQL Queries

SoQL Queries can be written manually or you can use the `SoqlQuery()` class to build a query.

#### Available Functions

- `select()`
- `where()`
- `order()`
- `group()`
- `limit()`
- `offset()`
- `fullTextSearch()`

#### Example
```php
// Create a SoqlQuery that will be used to filter out the results of a dataset
$soql = new SoqlQuery();

// Write a SoqlQuery naturally
$soql->select("date_posted", "state", "sample_type")
     ->where("state = 'AR'")
     ->limit(1);

// $ds is a SodaDataset object
$results = $ds->getDataset($soql);
```