JavaScript is a lightweight, interpreted programming language. It is designed for creating network-centric applications. It is complementary to and integrated with Java. JavaScript is straightforward to implement because it is combined with HTML. It is open and cross-platform.JSDoc is a popular tool for documenting JavaScript code. We can use special comments in our code to describe functions, classes, and variables. 
Getting started with JSDOC
JSDoc 3 is an API documentation generator for JavaScript, similar to Javadoc or phpDocumentor. we will add documentation comments directly to our source code, right alongside the code itself. The JSDoc tool will scan our source code and generate an HTML documentation website.
then we add documentation comments to our code.for example :
/** This is a description of the foo function. */
function foo(){
}
running the documentation generator on the command line like this (jsdoc book .js)
Then using namepath with jsdoc as we know, when referring to a JavaScript variable that is elsewhere in our documentation, we should must provide a unique identifier that maps to that variable. A namepath provides a way to do so and disambiguate between instance members, static members and inner variables. we will use a documentation tag to describe our code. for example :

/** @constructor */
Person = function() {
    this.say = function() {
        return "I'm an instance.";
    }

    function say() {
        return "I'm inner.";
    }
}
Person.say = function() {
    return "I'm static.";
}

var p = new Person();
p.say();      // I'm an instance.
Person.say(); // I'm static.
//There is no way to access the inner function from here directly.

Then we will generate a command line like Generate documentation for files in the ./src directory, using the configuration file /path/to/my/conf.json, and save the output in the ./docs directory.
After that we will configure file formant :
A CommonJS module that exports a single configuration object. This format is supported in JSDoc .
JSON configuration file
{
    "plugins": ["plugins/markdown"]
}
JAVASCRIPT configure file 
'use strict';
module.exports = {
    plugins: ['plugins/markdown']
};
Default configure option 
This means:

No plugins are loaded (plugins).
If recursion is enabled with the [-r command-line flag](https://jsdoc.app/about-commandline.html), JSDoc will search for files 10 levels deep (recurseDepth).
Only files ending in .js, .jsdoc, and .jsx will be processed (source.includePattern).
Any file starting with an underscore, or in a directory starting with an underscore, will be ignored (source.excludePattern).
JSDoc supports code that uses [ES2015 modules](https://jsdoc.app/howto-es2015-modules.html) (sourceType).
JSDoc allows you to use unrecognized tags (tags.allowUnknownTags).
Both standard JSDoc tags and [Closure Compiler tags](https://github.com/google/closure-compiler/wiki/Annotating-JavaScript-for-the-Closure-Compiler#jsdoc-tags) are enabled (tags.dictionaries).
The source set of options, in combination with paths given to JSDoc on the command line, determines the set of input files that JSDoc uses to generate documentation.

{
    "source": {
        "include": [ /* array of paths to files to generate documentation for */ ],
        "exclude": [ /* array of paths to exclude */ ],
        "includePattern": ".+\\.js(doc|x)?$",
        "excludePattern": "(^|\\/|\\\\)_"
    }
}
Source.include: An optional array of paths that contain files for which JSDoc should generate documentation. The paths given to JSDoc on the command line are combined with these paths. 
These options are interpreted in the following order:

Start with all paths given on the command line and in source.include.
For each file found in Step 1, if the regular expression source.includePattern is present, the filename must match it, or it is ignored.
For each file left from Step 2, if the regular expression source.excludePattern is present, any filename matching this regular expression is ignored.
For each file left from Step 3, if the file's path is in source.exclude, it is ignored.
