Using PhpSoda in your project couldn't get easier.

### Using Composer

One way to start using PhpSoda in your project is by using [Composer](https://getcomposer.org/) and requiring the `php-soda` [package](https://packagist.org/packages/allejo/php-soda).

```
php composer.phar require allejo/php-soda
```

### Using a Phar

Using an autoloader isn't always the simplest solution when Composer isn't being used. The second official method of using PhpSoda is using the Phar file provided on the [Releases](https://github.com/allejo/PhpSoda/releases) page. Simply download the Phar file and include or require it in your PHP script and it can be used as easily as [soda-php](https://github.com/socrata/soda-php).

```php
<?php

include "phpsoda.phar";

use allejo\Socrata\SodaClient;

$sc = new SodaClient("opendata.socrata.com");
```