Geo Mashup has adopted a motley array of development tools over the years. Better choices are always becoming available, expect migrations to new tools from time to time.

# Composer

As of Geo Mashup 1.9.1 [Composer](https://getcomposer.org/doc/00-intro.md) is used for dependency management. Once installed in your environment, `composer install` in a fresh checkout will install both production and development dependencies in the standard `vendor` folder.

# PHPUnit

There are some functional tests that make use of the WordPress test framework. `./tools/install-wp-tests.sh` will install that, then `./vendor/bin/phpunit` will execute tests. 

# Ant

[Apache Ant](https://ant.apache.org/) is used as a build tool. Once installed in your environment, `ant` will create a distribution ZIP file in a `build` folder. It runs tests, builds a POT file, and compresses javascript files among other things. At some point we'll probably migrate to a Node or PHP build tool.

## Others

Some other tools, mostly used by the Ant build, are found in the `tools` folder.