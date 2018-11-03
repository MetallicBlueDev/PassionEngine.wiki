A few words about the style and rules of development.

Rather than writing hundreds of lines on the standards, try to just soak in what already exists.
Readability is important, but not doing too much is even more important.

# PHP & PSR
Use the *PHP Standards Recommendations* :
https://www.php-fig.org/psr/#accepted

## PSR-4: Autoloader 
(As of 2014-10-21 PSR-0 has been marked as deprecated. PSR-4 is now recommended as an alternative.)
https://www.php-fig.org/psr/psr-4/

## PSR-1: Basic Coding Standard
https://www.php-fig.org/psr/psr-1/

> **Note**
> 4.2. Properties : MUST be in camelCase.

## PSR-2: Coding Style Guide
https://www.php-fig.org/psr/psr-2/

# Specific to the project

## PHP: things to know
1. Do **not** use [error control operator](http://php.net/manual/language.operators.errorcontrol.php): the at `@` sign. Never use it.
2. Do **not** use `print()`. `echo()` does it lighter.
3. Do **not** use `Global`. [Global variables](http://php.net/manual/language.variables.scope.php) come with some special overhead.
4. Do **not** use double quoted syntax for Strings: the `"` sign. [99%](http://php.net/manual/language.types.string.php#language.types.string.syntax.double) of time, it is necessary to use the single quotation mark `'`.
5. Do **not** use [Superglobals](http://php.net/manual/fr/language.variables.superglobals.php). Use only [CoreRequest](https://github.com/MetallicBlueDev/PassionEngine/blob/master/Engine/Core/CoreRequest.php).

## Various little things
1. If you create a new folder, also create an [index.html](https://github.com/MetallicBlueDev/PassionEngine/blob/master/Engine/index.html) file.

## Rule for the database
1. Put everything in lowercase
2. Separate words with the underscore
3. Put the names of the tables in the plural
4. Avoid abbreviations
5. Use the UTF-8 charset
6. Use SQL constraints (FOREIGN KEY, REFERENCES, ...)