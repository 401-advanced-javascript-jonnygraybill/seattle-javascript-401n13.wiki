## Eloquent JavaScript Chapter 20

* Node.js is a program that lets you apply your js knowledge outside of the browser. 
* Node was initially conceived for the purpose of making asynchronous programming easy and convenient.
* All the standard JavaScript global bindings, such as Array, Math, and JSON, are also present in Node’s environment. Browser-related functionality, such as document or prompt, is not.

## Modules
* When require is called, Node has to resolve the given string to an actual file that it can load. Pathnames that start with /, ./, or ../ are resolved relative to the current module’s path, where . stands for the current directory, ../ for one directory up, and / for the root of the file system. So if you ask for "./graph" from the file /tmp/robot/robot.js, Node will try to load the file /tmp/robot/graph.js.

### The File System Module
* One of the most commonly used built-in modules in Node is the fs module, which stands for file system. It exports functions for working with files and directories.
For example, the function called readFile reads a file and then calls a call- back with the file’s contents.
```javascript
let {readFile} = require("fs"); readFile("file.txt", "utf8", (error, text) => {
if (error) throw error;
console.log("The file contains:", text); });
```
* A similar function, writeFile, is used to write a file to disk.
```javascript
const {writeFile} = require("fs"); writeFile("graffiti.txt", "Node was here", err => {
if (err) console.log(`Failed to write file: ${err}`);
else console.log("File written."); });
```
* The fs module contains many other useful functions: readdir will return the files in a directory as an array of strings, stat will retrieve information about a file, rename will rename a file, unlink will remove one, and so on.
* Most of these take a callback function as the last parameter, which they call either with an error (the first argument) or with a successful result (the second).

### The HTTP Module
* This is all it takes to start an HTTP server:
```javascript
const {createServer} = require("http");
let server = createServer((request, response) => {
response.writeHead(200, {"Content-Type": "text/html"}); response.write(`
     <h1>Hello!</h1>
<p>You asked for <code>${request.url}</code></p>`); response.end();
});
server.listen(8000); console.log("Listening! (port 8000)");
```
* The example does not use write because GET requests should not contain data in their request body.

## Streams
* Writable streams are a widely used concept in Node. Such objects have a write method that can be passed a string or a Buffer object to write something to the stream. Their end method closes the stream and optionally takes a value to write to the stream before closing. Both of these methods can also be given a callback as an additional argument, which they will call when the writing or closing has finished.