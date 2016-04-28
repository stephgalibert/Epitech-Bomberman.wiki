# Installing a package in atom
Go to settings _``ctrl + ,``_, click on _``ìnstall``_ and type the package's name in the search bar

# Configure a package in atom
Go to settings _`ctrl + ,`_, click on _`packages`_ and type the package's name in the search bar then click on it to display the option menu

# Package list

## atom-beautify

#### Description
Beautify HTML, CSS, JavaScript, PHP, Python, Ruby, Java, C, C++, C#, Objective-C, CoffeeScript, TypeScript, Coldfusion, and SQL in Atom
This package use `uncrustify` to format C/C++ langage  
`sudo apt-get install uncrustify` if needed

#### Config
* C / C++ langage
 * Uncheck Disable Beautifying language
 * Default beautifier : uncrustify
 * Uncheck Beautify On save
 * Set config path to googleCodeStyle.cfg. The config file is available [here](https://github.com/seb-saletes/bomberman/blob/master/codeStyle.cfg)

## autocomplete-clang

#### Description
This package provides completions by clang.
`sudo apt-get install clang` if needed

#### Config
* Check Ignore Clang Errors
* Check Include Documentation

## epitech-header

#### Description
Atom plugin to insert & update Epitech's header.

#### Config
Click on `view Code`  
![Click on view code](http://pichoster.net/images/2016/04/27/viewCodeDone.jpg)  
Delete the updated line in the templateStr
![Click on view code]  (http://pichoster.net/images/2016/04/27/deleteLineDone.jpg)  
This trick will prevent a lot of problem while you are merging file

## linter
#### Description
Linter is a base linter provider for the Hackable Atom Editor.

It provides a top-level API to its consumer that allows them to visualize errors and other kind-of messages, easily.

#### Config
None

## linter-clang
#### Description
Lint C-base files using clang

#### Config
* Clang Default C++ Flags: -W -Wall -Wextra -std=c++11
Special note:
If your project has some extra include directories, put them in a file called ".clang_complete" and list them line by line. The linter will open the file and use the specified paths when linting in your project.  
_e.g:_  
`-Iinclude`  
`-Ilib/foo/include`  
Please note the file should contain one command line argument per line. These arguments are passed to clang directly using exec and not via a shell. Therefore any spaces are treated as a part of the command line argument.

## merge-conflicts

#### Description
Resolve your git merge conflicts in Atom

#### Config 
None

