# Nest JS API QuickStart Template
```v2.0.0```

This repository source code was created for those who want to start bringing their app idea to life as soon as possible. To start building with minimal starting resistance. 

This is a straightforward, API and database template. Built on a modern `Nest.JS` framework, feature loaded, and completely containerized, it has all the essential packages and coding needed to begin building your own custom backend. Every code block and feature is written and commented clearly, pre-configured, and highly customizable. This repository contains everything you need to start building your application right out the box. No hassle, no fluff. Simply fork, clone, install, add a few environment variables, and get building. That simple.

It is configured for both local development and production deployment.

# Components and Packages

## Nest JS

`Nest.js` gives an opinionated, structured and modular framework where other `Node.js` frameworks like `Express.js` fail to do so. The framework is superior for scaling without losing maintainability, and comes with many features that help build readable and efficient Node API's, such as `TypeScript` support, dependency injection, and automatic request validation and serialization. 

## PostgreSQL

Industry standard, relational database. Already pre-configured and containerized, with a schema that ready to scale when you are.

## Redis and express-session

User login, authentication and session storage is already pre-configured and handled by a combination of `Express.js`, which is already cooked into the framework, and `Redis` for storage memory management. No further implementation needed.

## bcrypt

Industry standard password hashing is already implemented in the code. Simply refer to the pre-built helper functions for their use.

## Docker Containerization

The API source code, PostgreSQL database, and Redis session storage instances are all configured to run in containers handled by the local installation of `Docker`. During local development, the Database and Redis session are run in separate containers, while in a production environment, the API is run in a third. This makes things consistent and easy to maintain, spin up, reset, and manage. 

# Current Versioning

| Component | Version |
| --------- | ------- |
|Nest.js|11.0.0|
|pg|8.23.0|
|Redis|6.2.1|
|Redis (Container)|7|
|bcrypt|5.1.1|
|PostgreSQL (Container)|16|

