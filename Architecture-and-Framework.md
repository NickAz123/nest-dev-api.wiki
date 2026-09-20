# Architecture and Framework

For the uninitiated, amateurs, or those unfamiliar with the `nest.js` framework, here is where you can find a step by step, concise and easily explained guide behind the entire code structure. This can help you understand the source code, and help you better navigate what you're trying to build and/or develop.

# Top Level `/src`

### `app.module.ts`

The blueprint of the application, and declares all the modules, validations and filters that will be used.

***Imports*** - pulls in all modules created for your app, and their logic.
***Providers*** - register singletons that are available to the entire app.

Exports this collection of used items, to be used in the next step.

### `main.ts`

This file starts up the application. It does so in three steps

***1. Create the application***
```typescript
const app = await NestFactory.create(AppModule);
```
This initializes each module imported from the `app.module.ts` file sequentially. The flow is as shown below.

ConfigModule(validates .env file) &rarr; DatabaseModule(connects to the db and creates a Pool object) &rarr; RedisModule(creates the Redis storage session) &rarr; AuthModule/UsersModule(Injects routes)

***2. Connect and use middleware***
```typescript
app.use(
        session({
           .............
        }),
    );

```

This part primarily wires up `redis` and its various configuration properties, like cookie settings.

***3. Listens***
```typescript
await app.listen(port);
```