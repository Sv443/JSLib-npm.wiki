**[« Home 🏠](https://github.com/Sv443/JSLib-npm/wiki)**
# These are all the functions of JSLib:
## Miscellaneous:
- **[jsl.isEmpty()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#isempty)**
    > Checks whether or not a variable is considered "empty" (equal to null, undefined, an empty string **or** an object with length = 0).  
- **[jsl.isArrayEmpty()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#isarrayempty)**
    > Does the same check as [jsl.isEmpty()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#isempty), but on every item of an array.  
- **[jsl.error()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#error)**
    > Logs a colored error message to the console and/or to a file and optionally exits the process.  
- **[jsl.allEqual()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#allequal)**
    > Tests an array on whether or not all items are equal.  
- **[jsl.softShutdown()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#softshutdown)**
    > Synchronously executes a function before the process shuts down.  
- **[jsl.noShutdown()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#noshutdown)**
    > Prevents the process from being exited normally.  
- **[jsl.yesShutdown()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#yesshutdown)**
    > Allows the process to be shut down again if previously disabled by [jsl.noShutdown()]().  
- **[jsl.readableArray()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#readablearray)**
    > Stringifies an array and makes it better readable.  
- **[jsl.mapRange()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#maprange)**
    > Transforms a value of one numerical range to a value of another numerical range.  
- **[jsl.unused()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#unused)**
    > Indicates an unused variable to a linter without modifying the variable.  
- **[jsl.replaceAt()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#replaceat)**
    > Replaces a character at the specified index of a string with another string.  
  
## Randomization:
- **[jsl.randRange()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#randrange)**
    > Generates highly randomized numbers from a passed numerical range.  
- **[jsl.randomizeArray()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#randomizearray)**
    > Randomizes the items inside an array and returns it.   
- **[jsl.randomItem()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#randomitem)**
    > Returns a random item of an array.  
- **[jsl.seededRNG.generateSeededNumbers()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#seededrnggenerateseedednumbers)**
    > Generates a set of numbers based on a seed. As long as the seed stays the same, the random numbers will be the same, no matter when and how the function is executed.  
- **[jsl.seededRNG.generateRandomSeed()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#seededrnggeneraterandomseed)**
    > Generates a seed to be used in [jsl.generateSeededNumbers()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#seededrng-generateseedednumbers)  
- **[jsl.seededRNG.validateSeed()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#seededrngvalidateseed)**
    > Checks whether or not a seed is valid (useful for validating user entered seeds).  
- **[jsl.generateUUID.hexadecimal()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#generateuuidhexadecimal)**
    > Generates a hexadecimal [0-9,A-F] UUID based on a format string.  
- **[jsl.generateUUID.decimal()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#generateuuiddecimal)**
    > Generates a decimal [0-9] UUID based on a format string.  
- **[jsl.generateUUID.alphanumerical()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#generateuuidalphanumerical)**
    > Generates an alphanumerical [0-9,A-Z] UUID based on a format string.  
- **[jsl.generateUUID.binary()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#generateuuidbinary)**
    > Generates a binary [0-1] UUID based on a format string.  
- **[jsl.generateUUID.custom()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#generateuuidcustom)**
    > Generates a UUID with a custom charset based on a format string.  
  
## Network Stuff:
- **[jsl.ping()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#ping)**
    > Pings a URL and returns the status code, MIME type and response time.  
- **[jsl.downloadFile()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#downloadfile)**
    > Downloads a file from a URL.  
  
## File System:
- **[jsl.logger()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#logger)**
    > Logs a string to a file with an optional timestamp.  
- **[jsl.readdirRecursive()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#readdirrecursive)**
    > Asynchronously recursively reads a directory, returning an array of all subdirectories and files.  
- **[jsl.readdirRecursiveSync()](https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#readdirrecursivesync)**
    > Does the same thing as [jsl.readdirRecursive(https://github.com/Sv443/JSLib-npm/blob/master/docs/features/functions.md#readdirrecursive)](), but synchronously.