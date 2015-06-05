PhpSoda provides a [Converter](https://github.com/allejo/PhpSoda/blob/master/src/Converters/Converter.php) class that allows you to write your own conversions of data formats in order to upsert() or replace() the data.

The [CsvConverter](https://github.com/allejo/PhpSoda/blob/master/src/Converters/CsvConverter.php) class, which is provided as an official method of supporting CSV, extends the **Converter** class and provides a **toJson()** method that converts CSV to JSON.

You may support your own data format by extending the **Converter** class and defining the **toJson()** function in order for PhpSoda to be able to submit it to Socrata as JSON since PhpSoda *only* supports sending data as JSON.

## Example

You may look at the [CsvConverter](https://github.com/allejo/PhpSoda/blob/master/src/Converters/CsvConverter.php) class as a complete example.

```php
<?php

namespace my\namespace\SocrataConverters;

class MyDataFormatConverter extends Converter
{
    public function toJson ()
    {
        // Access the data given to this Converter by calling $this->data

        // ...code to convert to JSON
    }
}
```