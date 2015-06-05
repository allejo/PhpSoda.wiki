Using PhpSoda in your project couldn't get easier.

### Recommended Installation Method

The recommended and easiest way to start using PhpSoda in your project is by using [Composer](https://getcomposer.org/) and requiring the `php-soda` [package](https://packagist.org/packages/allejo/php-soda) in your `composer.json` file.

```json
{
    "require": {
        "allejo/php-soda": "*"
    }
}
```

Now, tell Composer to download and setup PhpSoda to be used in your code:

```
php composer.phar update allejo/php-soda
```

### Other Installation Methods

While other installation methods aren't officially supported, you may include PhpSoda in your project using other methods.

#### Getting the library

##### As Submodule

You may include PhpSoda as a submodule

```
git submodule add https://github.com/allejo/PhpSoda php-soda
```

##### Manually

Visit the [PhpSoda releases](https://github.com/allejo/PhpSoda/releases) and download the tar.gz of the version you would like to use and extract it in your project.

#### Generating an autoloader

If you are not using Composer in your project and you have selected to use PhpSoda as a submodule or manually, you will have to include all of the PhpSoda files manually or generate an autoload file that can be included.

Take a look at the [Autoload](https://github.com/theseer/Autoload) project to generate an autoload file with a command as such:

```
phpab -o phpsoda-autoload.php -b /path/to/PhpSoda/src composer.json
```