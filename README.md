# Backend Interview Preparation

A structured collection of backend engineering concepts, examples, and interview questions for experienced full-stack developers.

## About This Repository

This repository is intended to help prepare for senior-level backend and full-stack developer interviews. Topics are organized from fundamentals to advanced concepts, with a focus on practical understanding and real-world engineering decisions.

## How to Use

For each topic, aim to understand:

- **Concept:** What it is and why it is used.
- **How it works:** The internal flow and important details.
- **Examples:** Simple, practical code examples.
- **Real-world usage:** Where and when to use it in production.
- **Trade-offs:** Benefits, limitations, and alternatives.
- **Interview recap:** A concise answer you can explain confidently in an interview.

## Topic Roadmap

### 1. Node.js Fundamentals
- Node.js architecture and runtime
- Event Loop and its phases
- Asynchronous programming
- Callbacks, Promises, and async/await
- CommonJS and ES Modules
- Streams, buffers, and EventEmitter
- Error handling and process management

### 2. APIs and Backend Frameworks
- Express.js fundamentals and middleware
- NestJS architecture and core building blocks
- REST API design and best practices
- Validation, serialization, and exception handling
- API versioning, pagination, and rate limiting

### 3. Authentication and Security
- Authentication vs. authorization
- Sessions, cookies, and JWT
- OAuth 2.0 and OpenID Connect
- RBAC and permission design
- CORS, CSRF, XSS, and SQL injection
- Secure API and secrets management

### 4. Databases and Data Modeling
- SQL and relational database fundamentals
- PostgreSQL and MySQL
- MongoDB and document modeling
- Indexes and query optimization
- Transactions and isolation levels
- ORMs, Prisma, TypeORM, and Mongoose

### 5. Caching and Messaging
- Redis fundamentals and caching strategies
- Cache invalidation and TTL
- Message queues and event-driven architecture
- Kafka and RabbitMQ
- Retries, idempotency, and dead-letter queues

### 6. Microservices and System Design
- Monolith vs. microservices
- Service-to-service communication
- API Gateway and service discovery
- Distributed transactions and Saga pattern
- Scalability, availability, and resilience
- Logging, monitoring, and observability

### 7. Testing and Delivery
- Unit, integration, and end-to-end testing
- Jest and Supertest
- Docker and containerization
- CI/CD fundamentals
- Production debugging and performance optimization

## Learning Approach

Prefer understanding the reasoning behind a solution instead of memorizing definitions. Be ready to explain the design choices, alternatives, failure scenarios, and trade-offs with practical examples.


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
