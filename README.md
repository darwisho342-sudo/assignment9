# Reading List

A React reading list backed by an Express 5 API. Books live in memory and reset when the server restarts.

## Run locally

Install Node.js LTS and npm. From the repository root, run the following in separate terminals.

```sh
cd server
npm ci
npm start
```

```sh
cd client
npm ci
cp .env.example .env
npm run dev
```

Open http://localhost:5173. The API defaults to http://localhost:3000. The server reads `PORT` and the client reads `VITE_API_URL` from its environment. The example file contains the default API URL. Use `npm run dev` in the server directory for automatic restarts and `npm run build` in the client directory for a production build.

## Files

- `server/server.js` starts Express and registers the routes and error handler.
- `server/booksRoutes.js` handles book requests.
- `server/booksStore.js` manages immutable updates to the in-memory list.
- `server/validate.js` checks book fields and identifiers.
- `server/bookQuery.js` filters, sorts and pages the list.
- `server/seedBooks.js` supplies the initial books.
- `server/stats.js` calculates statistics from the current list.
- `client/src/api/books.js` contains the fetch calls.
- `client/src/components/` contains the form, list, filters and statistics panel.
- `client/src/App.jsx` coordinates requests and state.

## API

| Method | Path | Result |
| --- | --- | --- |
| GET | /api/books | Filtered list |
| GET | /api/books/:id | One book |
| POST | /api/books | Create, 201 with Location |
| PUT | /api/books/:id | Replace |
| PATCH | /api/books/:id | Update selected fields |
| DELETE | /api/books/:id | Delete, 204 |
| GET | /api/stats | Current statistics |

List options are `genre`, `read`, `q`, `sort`, `order`, `limit` and `page`. The optional `/api/crash` route deliberately throws an asynchronous error to demonstrate the error handler. It returns a generic 500 response.
