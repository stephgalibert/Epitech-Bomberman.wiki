# Installing a package in atom
Go to settings _``ctrl + ,``_, click on _``ìnstall``_ and type the package's name in the search bar

# Configure a package in atom
Go to settings _`ctrl + ,`_, click on _`packages`_ and type the package's name in the search bar then click on it to display the option menu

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
 * Set config path to googleCodeStyle.cfg. The config file is available [here]()

## autocomplete-clang

This package provides completions by clang 