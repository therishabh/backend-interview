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
