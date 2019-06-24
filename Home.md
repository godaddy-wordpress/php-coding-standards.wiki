This is an evolving [PHP CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer) configuration meant to enforce our code standards.

Currently, this is just enforcing some of our code style rules, but in the future can and should be expanded to enforce all style rules and some other implementation guidelines.

In the future, we could also choose to import some of the [WordPress](https://github.com/WordPress/WordPress-Coding-Standards) or [WooCommerce](https://github.com/woocommerce/woocommerce-sniffs) CodeSniffer configurations.

## Adding Sniffs
* Any sniffs we want to add to _every_ project should be added to [`ruleset.xml`](https://github.com/skyverge/php-coding-standards/blob/master/src/SkyVerge_PHP_Base/ruleset.xml)
* Any sniffs we want to add only to certain projects should be added to the file of the same in that project's repo.

### Ruleset.xml
This is the main configuration file for CodeSniffer. Sniffs are referenced with the `<rule>` entity and correspond to a namespaced rule. Here are some lists/directories that contain CodeSniffer rules we can implement here (some may need to be imported in `composer.json` before they can be referenced):
* [PHPCS Core Sniffs](https://github.com/squizlabs/PHP_CodeSniffer/wiki/Customisable-Sniff-Properties)
* [WordPress Sniffs](https://github.com/WordPress/WordPress-Coding-Standards/tree/develop/WordPress/Sniffs)
* [WooCommerce Sniffs](https://github.com/woocommerce/woocommerce-sniffs/tree/master/src/WooCommerce-Core/Sniffs)
* [PHP Compatibility Sniffs](https://github.com/PHPCompatibility/PHPCompatibility/tree/master/PHPCompatibility/Sniffs) ([more info here](https://github.com/PHPCompatibility/PHPCompatibility#using-a-custom-ruleset))

### Custom Sniffs
Eventually we may come to find that we need a sniff that doesn't exist anywhere else. In that case, we may want to develop our own. [Here's the tutorial](https://github.com/squizlabs/PHP_CodeSniffer/wiki/Coding-Standard-Tutorial) on how to do that.

## Running CodeSniffer
* Check the instructions on the project repo, but generally this should be installed using composer and can be run by executing `./vendor/bin/phpcs`