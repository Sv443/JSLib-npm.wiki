**[« Home 🏠](https://github.com/Sv443/JSLib-npm/wiki)**
# This is a list of features that JSLib offers:

<br>

## Functions:

| Name | Description | Return&nbsp;Type | Since&nbsp;Version |
| --- | --- | --- | --- |
| [isEmpty()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#isempty) | Checks if a variable is empty | Boolean | 1.4.0 |
| [isArrayEmpty()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#isarrayempty) | Checks if an array is empty | Boolean | 1.5.0 |
| [error()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#error) | Sends an error message to the console, optionally to a file and/or exits the process | void | 1.5.0 |
| [allEqual()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#allequal) | Tests whether or not all items of an array are equal | Boolean | 1.5.0 |
| [softShutdown()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#softshutdown) | Executes a function before process shutdown | void | 1.5.0 |
| [noShudown()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#noshutdown) | Prevents the process from being exited | void | 1.5.0 |
| [yesShutdown()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#yesshutdown) | Allows the process to be exited if previously prevented by `jsl.noShutdown()` | void | 1.6.0 |
| [readableArray()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#readablearray) | Converts an array to a better readable one | String | 1.7.0 |
| [mapRange()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#maprange) | Transforms a value to a different numerical range | Number | 1.8.0 |
| [unused()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#unused) | Indicates an unused variable to a linter | void | 1.8.0 |
| [replaceAt()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#replaceat) | Replaces a character in a string with a different string | String | 1.8.0 |
| [randRange()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#randrange) | Generates highly randomized numbers from a set numerical range | Number | 1.5.0 |
| [randomizeArray()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#randomizearray) | Randomizes all items in an array | Array&lt;Any&gt; | 1.8.0 |
| [randomItem()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#randomitem) | Returns a random item of an array | Any | 1.9.4 |
| [removeDuplicates()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#removeduplicates) | Removes all duplicate items from an array | Array&lt;Any&gt; | 1.9.0 |
| [seededRNG<br>.generateSeededNumbers()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#seededrnggenerateseedednumbers) | Generates a set of random numbers based on a seed (same seed = same numbers) | Object | 1.8.0 |
| [seededRNG<br>.generateRandomSeed()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#seededrnggeneraterandomseed) | Generates a random seed to be used in `generateSeededNumbers()` | Number | 1.8.0 |
| [seededRNG<br>.validateSeed()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#seededrngvalidateseed) | Checks if a seed is valid | Boolean | 1.8.0 |
| [generateUUID<br>.hexadecimal()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#generateuuidhexadecimal) | Generates a randomized UUID in hexadecimal format | String | 1.5.0 |
| [generateUUID<br>.decimal()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#generateuuiddecimal) | Generates a randomized UUID in decimal format | String | 1.8.0 |
| [generateUUID<br>.alphanumerical()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#generateuuidalphanumerical) | Generates a randomized UUID in alphanumerical format | String | 1.8.0 |
| [generateUUID<br>.binary()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#generateuuidbinary) | Generates a randomized UUID in binary format | String | 1.8.0 |
| [generateUUID<br>.custom()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#generateuuidcustom) | Generates a randomized UUID in a custom format | String | 1.8.0 |
| [ping()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#ping) | Pings a URL and returns status code, MIME type and response time | Object | 1.6.0 |
| [downloadFile()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#downloadfile) | Downloads a file from a URL and sends progress callbacks | void | 1.8.0 |
| [logger()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#logger) | Logs a string to a file with an optional timestamp | void | 1.5.0 |
| [readdirRecursive()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#readdirrecursive) | Asynchronously reads a directory and its subdirectories recursively | Array&lt;String&gt; | 1.7.0 |
| [readdirRecursiveSync()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#readdirrecursivesync) | Just like `readdirRecursive()`, but synchronous | Array&lt;String&gt; | 1.7.0 |
| [pause()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#pause) | Waits for a keypress until continuing with code execution | Promise | 1.9.0 |
| [inDebugger()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#indebugger) | Checks whether the process is currently running in a debugger environment | Boolean | 1.9.0 |

<br>

## Classes:

| Name | Description | Since&nbsp;Version |
| --- | --- | --- |
| [ProgressBar](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/classes.md#progressbar) | Creates a progress bar in the command line (console) | 1.7.0 |
| [MenuPrompt](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/classes.md#menuprompt) | Creates an interactive menu in the command line (console) | 1.8.0 |

<br>

## Objects:

| Name | Description | Since&nbsp;Version |
| --- | --- | --- |
| [info](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/objects.md#info) | This object contains information about JSLib, like the version, the contributors, the documentation URL and more | 1.5.0 |
| [colors](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/objects.md#colors) | This object can be used to add color to the console output. Is especially useful with [template literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals) | 1.8.0 |

<br>

## Deprecated:
⚠️ Some of these features might still be usable but they are not documented and will soon be completely removed, so I don't recommend using them. ⚠️

| Name | Description | Deprecated&nbsp;Since |
| --- | --- | --- |
| isempty() | This was a lower case alias of [isEmpty](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#isempty) | 1.6.5 |
| settings | This object used to contain the contents of a `settings.json` file but was removed as it is obsolete. You can just use `require("./settings.json")` instead. | 1.6.6 |
| version() | This function just returned the version of JSLib. Use the object [info](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/objects.md#info) instead. | 1.8.0 |
| consoleColor() | This function used to add color to the console output but was deprecated due to the implementation of the [colors](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/objects.md#colors) object. | 1.8.0 |
| runUnitTests() | This function ran JSLib's unit tests. But since running them is not needed to be automated, it was removed again. | 1.8.3 |