# graphql-book-playlist

A reading list application with a GraphQL API on Express and MongoDB and a React client that uses Apollo.

## Features

- List of books, with genre, author and the author's other books shown for the selected book
- Form to add a book and assign it to an existing author; the list is refetched afterwards
- GraphQL queries: `book`, `books`, `author`, `authors`
- GraphQL mutations: `addBook`, `addAuthor`
- GraphiQL interface at `/graphql`

## Built with

- Client: React (Create React App), Apollo Boost, React Apollo
- Server: Node.js, Express, express-graphql, GraphQL, Mongoose, cors

## Project structure

- `client/src/components/`: book list, book details and add form
- `client/src/queries/queries.js`: GraphQL queries and mutation
- `server/app.js`: Express server and database connection
- `server/schema/schema.js`: GraphQL types, queries and mutations
- `server/models/`: Mongoose models for books and authors

## Getting started

In `server/app.js`, replace the `MLAB_URI` placeholder in `mongoose.connect` with your MongoDB connection string. It is a plain string in the code, not an environment variable, so do not commit the real value.

Server, on port 4000:

```bash
cd server
npm install
npm start
```

Client, in a second terminal, on port 3000:

```bash
cd client
npm install
npm start
```

The client has no form for authors. Add at least one at http://localhost:4000/graphql before adding books:

```graphql
mutation {
  addAuthor(name: "Author name", age: 40) {
    id
  }
}
```

## Status and limitations

- Learning project from 2021. It uses older library versions, and its version of `react-scripts` predates Node.js 17, so an older Node.js release may be needed.
- The heading "Ninja's Reading List" and the code comments indicate that it follows a tutorial, apparently the GraphQL course by The Net Ninja.
- Books and authors cannot be edited or deleted, and there is no authentication.
