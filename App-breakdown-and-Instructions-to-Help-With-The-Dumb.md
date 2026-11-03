Toolbox Remastered — Architecture & Developer Guide

OVERVIEW

Toolbox Remastered is a full-stack app.

Frontend: Vue 3, TypeScript, Pinia, and Vite.
Backend: NestJS, TypeORM, and better-sqlite3.
Database: one SQLite file at api/data.db shared by all features.

The first feature is Budget (expenses and income). New features follow the same pattern: entity, service, controller, Pinia store, then UI.


PROJECT STRUCTURE

The backend lives in the api folder.
Inside api/src you will find Controllers for HTTP routes, Entities for TypeORM models that become SQLite tables, and Services for business logic and database access.
app.module.ts is the root module that wires everything together.
main.ts starts the server, enables CORS, and sets the port.
data.db is the SQLite database file. It is created at runtime when the API starts.

The frontend lives in the src folder at the project root.
components/budget holds ExpenseEntry, ExpenseList, and ExpenseAnalysis.
stores holds ExpensesStore, the Pinia store that talks to the expenses API.
types holds the Expense TypeScript interface.
views holds BudgetView and other pages.
router, App.vue, and main.ts handle app setup and routing.


DEPENDENCIES

Frontend (project root):
- vue: UI framework
- pinia: client state and API actions
- vue-router: page routing
- vite: dev server and build
- typescript: type checking

Backend (api folder):
- @nestjs/common and @nestjs/core: Nest framework
- @nestjs/platform-express: HTTP server
- @nestjs/typeorm: Nest integration with TypeORM
- typeorm: ORM for entities, repositories, and queries
- better-sqlite3: SQLite driver
- reflect-metadata: required by Nest and TypeORM decorators


HOW THE LAYERS CONNECT

A Vue component calls a Pinia store action.
The store makes an HTTP request to the Nest API.
A Nest controller receives the request and calls a service.
The service uses a TypeORM repository.
TypeORM reads or writes SQLite in data.db.
The response flows back to the store and then to the UI.

Example for expenses:
1. ExpenseList calls fetchExpenses on the store when it mounts.
2. The store sends GET to http://localhost:3000/expenses.
3. ExpenseController handles the route.
4. ExpenseService runs a find on the expense repository.
5. TypeORM reads the expense table in data.db.
6. JSON is returned to the store and the list updates.


RUNNING THE APP

You need two processes.

Terminal 1 — API on port 3000:
Go into the api folder and run `npm run start:dev`.

Terminal 2 — Frontend (usually port 5173):
From the project root run` npm run dev`.

http://localhost:3000 is the Nest API. The root route returns Hello World.
http://localhost:3000/expenses is the expenses CRUD API.
http://localhost:5173 is the Vue app with the Budget UI.


DATABASE MODEL

Use one database file for the whole toolbox: api/data.db.
Do not create a separate .db file for each feature.
Each feature gets its own table through a TypeORM entity.

Example layout inside data.db:
- expense table for the Budget feature
- note table for a future notes feature
- other tables as you add features

An entity class maps to a SQLite table.
With synchronize set to true in the TypeORM config, Nest creates or updates tables on startup.
You do not need to write CREATE TABLE by hand while developing.

Important rule about ids:
Do not default id to 0 on the entity.
Leave id to the primary generated column.
Never send id from the client when creating a record.
Sending id 0 causes every insert to overwrite the same row.


ADDING A NEW SERVICE/SQLITE TABLE

Step 1: Create a new entity file under api/src/Entities.
Define a class with Entity, a primary generated id column, and one column per field you need.

Step 2: Register the entity in app.module.ts.
Add it to the entities list in TypeOrmModule.forRoot.
Add it to TypeOrmModule.forFeature.

Step 3: Create a service under api/src/Services.
Inject the repository for that entity.
Add methods for find all, find one, create, update, and delete as needed.

Step 4: Create a controller under api/src/Controllers.
Map routes such as GET for list, GET by id, POST for create, PUT for update, and DELETE for remove.
Call the service from each route handler.

Step 5: Register the controller and service in AppModule.
Add the controller to the controllers array.
Add the service to the providers array.

Step 6: Restart the API so TypeORM can sync the new table.

Step 7: On the frontend, add a type, a Pinia store, and the components or views that use the store.

Step 8: Confirm the API with curl before wiring the UI.


Raw SQL:
You can run parameterized queries through the repository when needed, but prefer repository methods for normal CRUD.

Inspecting the file directly:
From the api folder you can open data.db with the sqlite3 CLI or with DB Browser for SQLite.
List tables, then select from the expense table to verify data.
optionally you can do a command like `sqlite3 api/data.db 'select * from expense'`


FRONTEND PINIA STORE PATTERN

Stores own API calls and shared state.

Typical responsibilities:
- Hold an array of records in state
- Track loading and error if useful
- Expose getters for filtered or totaled data
- Provide actions: fetch all, add, update, delete

Component rules:
- Call the fetch action in onMounted when the page needs data
- Call add or delete from forms and list buttons
- Never include id on create payloads; the API assigns it


CONVENTIONS

Database file: one api/data.db for the whole app.
Tables: one TypeORM entity per resource.
API routes: plural nouns such as /expenses and /notes.
Ids: server-generated only; optional on the frontend type.
Field names: prefer lowercase on both frontend and backend.
CORS: enabled in main.ts for local Vue to API traffic.
Schema in development: synchronize true is fine while iterating.
Schema in production: prefer TypeORM migrations later.


ADDING A NEW FEATURE — SHORT CHECKLIST

1. Create the entity in api/src/Entities.
2. Create the service in api/src/Services.
3. Create the controller in api/src/Controllers.
4. Register entity, service, and controller in app.module.ts.
5. Add a frontend type, Pinia store, and UI.
6. Restart the API.
7. Confirm with curl before connecting the frontend.

Follow the same path as Budget. Copy the expense stack and rename it for the new domain.