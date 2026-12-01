# Backend Interview Preparation
## Process in Node.js

A **process** is a running instance of a program. When you start a Node.js app, the operating system creates a process for it. Node.js provides the global `process` object to access information about and interact with the running program.

```js
console.log(process.pid);          // ID of this process
console.log(process.cwd());        // Current working directory
console.log(process.env.NODE_ENV); // Environment configuration
console.log(process.argv);         // Command-line arguments
```

The `process` object is useful for reading configuration, handling shutdown signals, and choosing an exit status. For example:

```js
process.on('SIGTERM', () => {
  console.log('Shutting down gracefully...');
  process.exit(0);
});
```

Node.js usually runs JavaScript on a single main thread, while the process can also use the event loop and other resources such as worker threads or child processes.

### Interview Answer – Remember This

A process is a running instance of a Node.js program. Node.js provides the global `process` object to access details such as the process ID, environment variables, command-line arguments, and current directory. It can also handle operating-system signals and exit with a status code.


## `__dirname` and `__filename` in Node.js

In **CommonJS** modules, `__dirname` and `__filename` are built-in values for the current JavaScript file:

- `__filename` is the absolute path, including the file name.
- `__dirname` is the absolute path of the folder containing that file.

For example, if this code is in `/app/routes/users.js`:

```js
console.log(__filename); // /app/routes/users.js
console.log(__dirname);  // /app/routes
```

They are useful for building file paths relative to the current module, such as loading a nearby template or configuration file:

```js
const path = require('node:path');
const configPath = path.join(__dirname, 'config.json');
```

These variables are **not available by default in ES modules**. In an ES module, derive equivalent values from `import.meta.url`:

```js
import { fileURLToPath } from 'node:url';
import path from 'node:path';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
```

### Interview Answer – Remember This

In CommonJS, `__filename` gives the absolute path of the current file, and `__dirname` gives its containing directory. They help build paths relative to the module. ES modules do not provide them by default, but you can derive them from `import.meta.url`.
