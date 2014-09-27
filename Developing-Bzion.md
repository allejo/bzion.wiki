Bzion is a complex project, based on a large number of different web technologies. As such, working with it as a developer can be painful without the right tools.

# PHP
Bzion depends mostly (but not fully) on the **[Symfony 2](http://symfony.com/)** framework, has documentation compatible with **[phpDocumentor](http://www.phpdoc.org/)**, as well as **[PHPUnit tests](http://phpunit.de/)**. We use **[Composer](https://getcomposer.org/)** to make dependency management easier for both the developer, and the webmaster.

## Getting ready to code
### Installing dependencies
If you need to run tests, generate documentations or use the profiler, run:
```
php composer.phar install
```
That command should download and install the dependencies needed to develop with PHP.

### Using a development environment
In _bzion-config.php_, find the line:
```php
DEFINE("DEVELOPMENT", 0); // Whether to enable some functions which make debugging easier
```
Convert the `0` into a `1` (or `2`, if you want the profiler), so that some useful debug functions are enabled, such as the ability to log into BZFlag with your local IP address.

### Setting up the cache
If you get errors about the cache folder not being writeable, you should make sure that the user of your web server has write permissions for the `app/cache` directory. A naive option is to give everyone full permissions:
```bash
chmod -R a+rwx app/cache
```

## Running tests
Running tests on bzion is as simple as a `phpunit` or `tests/runTests.sh` command.

## Reading the configuration parameters
```bash
app/console config:dump bzion # List all parameters in YAML format
app/console container:debug --parameters | grep bzion # List all parameters with their parameter names
```

