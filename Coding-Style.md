A few words about the style and rules of development.

Rather than writing hundreds of lines on the standards, try to just soak in what already exists.
Readability is important, but not doing too much is even more important.

# PHP Standards
Use the *[PHP Standards Recommendations](https://www.php-fig.org/psr/#accepted)*.

## Beginning
[PSR-4: Autoloader](https://www.php-fig.org/psr/psr-4/).

As of 2014-10-21 PSR-0 has been marked as deprecated. 
PSR-4 is now recommended as an alternative.

## Next
[PSR-1: Basic Coding Standard](https://www.php-fig.org/psr/psr-1/).

> **Note**
> 4.2. Properties : MUST be in camelCase.

## But also 
[PSR-2: Coding Style Guide](https://www.php-fig.org/psr/psr-2/).

# Specific to the project
Because it's good to do differently. :grin:

## PHP: things to know
1. Do **not** use [error control operator](http://php.net/manual/language.operators.errorcontrol.php): the at `@` sign. Never use it.
1. Do **not** use `print()`. `echo()` does it lighter.
1. Do **not** use `Global`. [Global variables](http://php.net/manual/language.variables.scope.php) come with some special overhead.
1. Do **not** use double quoted syntax for Strings: the `"` sign. [99%](http://php.net/manual/language.types.string.php#language.types.string.syntax.double) of time, it is necessary to use the single quotation mark `'`.
1. Do **not** use [Superglobals](http://php.net/manual/fr/language.variables.superglobals.php). Use only [CoreRequest](https://github.com/MetallicBlueDev/PassionEngine/blob/master/Engine/Core/CoreRequest.php).

## Various little things
1. If you create a new folder, also create an [index.html](https://github.com/MetallicBlueDev/PassionEngine/blob/master/Engine/index.html) file.

## Rule for the database
1. Put everything in lowercase
1. Separate words with the underscore
1. Put the names of the tables in the plural
1. Avoid abbreviations
1. Use the UTF-8 charset
1. Use SQL constraints (FOREIGN KEY, REFERENCES, ...)