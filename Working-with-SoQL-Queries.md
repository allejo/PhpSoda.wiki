Simple filters don't always suit our needs. We need to refine our data even further, and for that Socrata has SoQL queries. SoQL Queries can be written manually or you can use the `SoqlQuery()` class to build a query.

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