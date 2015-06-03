Using PhpSoda in your project couldn't get easier.

### Recommended Installation Method

The recommended and easiest way to include PhpSoda in your project is by using [Composer](https://getcomposer.org/) and requiring the `php-soda` [package](https://packagist.org/packages/allejo/php-soda).

```json
{
    "require": {
        "allejo/php-soda": "*"
    }
}
```

### Other Installation Methods

While not recommended, you may include PhpSoda in your project using other methods.

#### Getting the library

##### Submodule Installation Method

You may include PhpSoda as a submodule

```
git submodule add https://github.com/allejo/PhpSoda php-soda
```

##### Manual Installation

Visit the [PhpSoda releases](https://github.com/allejo/PhpSoda/releases) and download the tar.gz of the version you would like to use and include it in your project.

#### Generating an autoloader

If you are not using Composer in your project, you will have to include all of the PhpSoda files manually or generate an autoload file that can be included.

Look at the [Autoload](https://github.com/theseer/Autoload) project to generate an autoload file with a command as such:

```
phpab -o phpsoda-autoload.php -b /path/to/PhpSoda/src composer.json
```