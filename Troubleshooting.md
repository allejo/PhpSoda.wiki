Here are some common errors (and solutions) that users may face.

## Common Errors

### Class not found

```
PHP Fatal error:  Class 'SodaDataset' not found in /path/to/index.php on line 12
```

This error is thrown when a class hasn't been imported for usage. To fix this error, you need include the appropriate namespace. For example, to fix this error you'd use the following:

```php
use allejo\Socrata\SodaDataset;
```

This applies to all classes available in this library; to use the SoqlQuery class, you must include that namespace.

### Undefined curl_init()

```
PHP Fatal error:  Call to undefined function allejo\\Socrata\\Utilities\\curl_init() in phar:///path/to/phpsoda-0.1.0.phar/Utilities/UrlQuery.php on line 22
```

If you see this error, this means that your machine doesn't have the cURL bindings PHP needs to make requests to Socrata's API. In order to fix this, you need to configure your PHP installation to have cURL. On Linux and Mac OS X, you may install `php5-curl` via your package manager and then restart your web server. For Windows users, you simply have to [enable the extension](http://www.joomlashine.com/blog/how-to-enable-curl-in-php.html) by modifying the *php.ini* file.