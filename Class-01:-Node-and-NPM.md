### Node.js

## Eloquent JavaScript Chapter 20

* Node.js is a program that lets you apply your js knowledge outside of the browser. 
* Node was initially conceived for the purpose of making asynchronous programming easy and convenient.
* All the standard JavaScript global bindings, such as Array, Math, and JSON, are also present in Node’s environment. Browser-related functionality, such as document or prompt, is not.

### Modules

* When require is called, Node has to resolve the given string to an actual file that it can load. Pathnames that start with /, ./, or ../ are resolved relative to the current module’s path, where . stands for the current directory, ../ for one directory up, and / for the root of the file system. So if you ask for "./graph" from the file /tmp/robot/robot.js, Node will try to load the file /tmp/robot/graph.js.
* 