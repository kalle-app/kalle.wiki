### Getting started as a Developer
Great that you want to help to improve Kalle! Now you already know how our project is structured, but where to get started? This section will give you a brief overview on how to structure new features.

Let's assume you want to add a new Page that allows you to create groups of users. You will probably start off by creating a new folder `groups` for this.

In general there then will be 5 main things you will be using:
- **Adding a Page**: To do so, create a `pages` subfolder. All files in here will automatically be pages that can be reached from the frontend by the name of the file. In our example you may be adding a file named `addGroup` which will then represent a route that can be reached from the frontend. This file should contain a functional component of the type `BlitzPage` [More info](https://blitzjs.com/docs/pages)
- **Creating a DB model**: In order for the groups to be represented you will need to add a model to your database. Therefore add a new model to the file `db/schema.prisma` that describes the new entity. [More info](https://blitzjs.com/docs/database-overview)
- **Getting DB entries**: To get data from the database you will use queries, which should be bundled in the `queries` subfolder. Queries and mutations are functions that will be executed in the backend, but can be imported and used from your frontend files in the `pages` subfolder. For example, you could create a query that returns all existing groups. This function could then be imported into a `listGroups` file in the `pages` folder. By calling the function the query will be executed in the backend, but you will receive the result as a value from the function and could use it to render the returned groups in the frontend. This may be confusing in the beginning, so make sure, to dive deeper into this concept in the Blitz.js documentation.
- **Creating DB entries**: Adding or updating entries to the database happens via mutations. You should create a `mutations` subfolder containing these mutations.
- **Creating helper functions**: If your code is getting cluttered or you need helper functions, such as a function to convert dates to a human-readable format, which you use multiple times, make sure to create an `utils` directory in which you add these functions for easier reuse.


### Folder Structure

Familiarity with Blitz.js is assumed. [Blitz.js Tutorial](https://blitzjs.com/docs/tutorial)

Kalle's core can be found in [`app/`](./app).
A good way of getting to grips with the codebase is to start at the `pages/`-folders, and work your way from there.

[`db/`](./db) contains the database schema, migrations and a seed script.

[`test/`](./test) contains all kinds of utilities needed for our integration tests.

[`cypress/`](./cypress) contains end-to-end tests.

[`email/`](./email) contains email templates.

### Database Structure

We use [Prisma](https://prisma.io) as our database client.
Familiarize yourself with Kalle's database schema by reading [`db/schema.prisma`](./db/schema.prisma).
You can use [Prisma-ERD](https://prisma-erd.simonknott.de) to visualize it.

Now you know the basic concepts of how our code is structured, so have fun diving deeper into our project!