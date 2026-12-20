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

## HTTP testing evidence

Captured against the running server on port 51284. The created book was replaced, patched and deleted during this run.

```text
$ curl --include --max-time 5 -X GET http://localhost:51284/api/stats
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 111
ETag: W/"6f-VVtjNcvBueRtmEPFQyB+SgkWD60"
Date: Sun, 20 Dec 2026 18:53:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"total":6,"read":3,"unread":3,"averageRating":4.5,"byGenre":{"science":2,"fantasy":1,"fiction":2,"history":1}}

$ curl --include --max-time 5 -X GET 'http://localhost:51284/api/books?genre=fiction&sort=title'
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 232
ETag: W/"e8-0vOBfGlt245Y2bmIcaH/RFBXF9Y"
Date: Sun, 20 Dec 2026 18:53:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

[{"id":4,"title":"Frankenstein","author":"Mary Shelley","year":1818,"genre":"fiction","read":true,"rating":null},{"id":3,"title":"Pride and Prejudice","author":"Jane Austen","year":1813,"genre":"fiction","read":false,"rating":null}]

$ curl --include --max-time 5 -X GET http://localhost:51284/api/books/1
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 101
ETag: W/"65-imtguC0biqtv8FVKP54vGf/dVoY"
Date: Sun, 20 Dec 2026 18:53:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"id":1,"title":"Dune","author":"Frank Herbert","year":1965,"genre":"science","read":true,"rating":5}

$ curl --include --max-time 5 -X POST -H 'Content-Type: application/json' --data-raw '{"title":"The Left Hand of Darkness","author":"Ursula K. Le Guin","year":1969,"genre":"science","read":true,"rating":4}' http://localhost:51284/api/books
HTTP/1.1 201 Created
X-Powered-By: Express
Location: /api/books/7
Content-Type: application/json; charset=utf-8
Content-Length: 126
ETag: W/"7e-G3zpjfeZYqFC4PRgUY6nrkinttE"
Date: Sun, 20 Dec 2026 18:53:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"id":7,"title":"The Left Hand of Darkness","author":"Ursula K. Le Guin","year":1969,"genre":"science","read":true,"rating":4}

$ curl --include --max-time 5 -X POST -H 'Content-Type: application/json' --data-raw '{"title":""}' http://localhost:51284/api/books
HTTP/1.1 400 Bad Request
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 72
ETag: W/"48-sE6rqcEAhs6W5glI7Wu43voywLU"
Date: Sun, 20 Dec 2026 18:53:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"title must be a string of 1 to 100 characters after trimming"}

$ curl --include --max-time 5 -X GET 'http://localhost:51284/api/books?genre=fiction&genre=history'
HTTP/1.1 400 Bad Request
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 32
ETag: W/"20-dxgBufFyOGtR1C9AwnQjHgeAmvs"
Date: Sun, 20 Dec 2026 18:53:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Send genre only once"}

$ curl --include --max-time 5 -X GET http://localhost:51284/api/books/99999
HTTP/1.1 404 Not Found
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 36
ETag: W/"24-zraPAv3NSpTtIyOIkwN9QkwMm6A"
Date: Sun, 20 Dec 2026 18:53:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Book 99999 was not found"}

$ curl --include --max-time 5 -X POST -H 'Content-Type: application/json' --data-raw '{"title":"The Left Hand of Darkness","author":"Ursula K. Le Guin","year":1969,"genre":"science","read":true,"rating":4}' http://localhost:51284/api/books
HTTP/1.1 409 Conflict
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 60
ETag: W/"3c-YJy0XpDp5agPe/8cl8QkvyagI8A"
Date: Sun, 20 Dec 2026 18:53:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"A book with this title and author already exists"}

$ curl --include --max-time 5 -X PUT -H 'Content-Type: application/json' --data-raw '{"title":"The Left Hand of Darkness Revised","author":"Ursula K. Le Guin","year":1969,"genre":"science","read":true,"rating":4}' http://localhost:51284/api/books/7
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 134
ETag: W/"86-4t2VySMtbkKGNKD3vVnzj02XwDY"
Date: Sun, 20 Dec 2026 18:53:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"id":7,"title":"The Left Hand of Darkness Revised","author":"Ursula K. Le Guin","year":1969,"genre":"science","read":true,"rating":4}

$ curl --include --max-time 5 -X PATCH -H 'Content-Type: application/json' --data-raw '{"rating":5}' http://localhost:51284/api/books/7
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 134
ETag: W/"86-zZyucdrdWCqTbrHkGv4nXFZ9wD4"
Date: Sun, 20 Dec 2026 18:53:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"id":7,"title":"The Left Hand of Darkness Revised","author":"Ursula K. Le Guin","year":1969,"genre":"science","read":true,"rating":5}

$ curl --include --max-time 5 -X GET http://localhost:51284/api/stats
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 125
ETag: W/"7d-KtrdWKUje7jklECC913wpxuPhm4"
Date: Sun, 20 Dec 2026 18:53:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"total":7,"read":4,"unread":3,"averageRating":4.666666666666667,"byGenre":{"science":3,"fantasy":1,"fiction":2,"history":1}}

$ curl --include --max-time 5 -X DELETE http://localhost:51284/api/books/7
HTTP/1.1 204 No Content
X-Powered-By: Express
Date: Sun, 20 Dec 2026 18:53:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

$ curl --include --max-time 5 -X DELETE http://localhost:51284/api/books/7
HTTP/1.1 404 Not Found
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 32
ETag: W/"20-kBQyBDWT45qiqEwH3hzDk9NxRA4"
Date: Sun, 20 Dec 2026 18:53:03 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Book 7 was not found"}
```

## Reasoning questions

### 1. Parameters

The ID identifies one book, so it belongs in the resource path. Genre and sort change the selection or order of a collection. Putting the ID in the query would make the resource path less direct.

### 2. Body parsing

I moved the JSON parser below the book routes in a temporary copy. The POST received no parsed body and returned 400 with the message to send a JSON object. Restoring the parser before the routes made the same request return 201.

### 3. One response

I removed the return from an early 404 in a temporary copy of the book handler. The client received the 404, and the server logged `ERR_HTTP_HEADERS_SENT` when the handler tried to send another response. Returning immediately prevents the handler from continuing.

### 4. PUT and PATCH

PATCH is useful for changing only a book’s rating. PUT replaces the book when the user submits the complete edited form. Both operations validate the resulting book.

### 6. Validation

A client can send requests without using the form, and form checks can be bypassed. The server validates each change so the stored books follow the same rules regardless of the caller.

### 7. State

I created a book, restarted the server and checked the statistics. The total returned to six and the added book was gone. Persistent storage would be needed to retain changes across restarts.

### 5. CORS evidence

The wrong-origin browser experiment and Network preflight capture were not performed. The existing origin configuration was preserved during the project reorganization.

## Self-study notes

- [URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams) encodes query values when building the list request.
- [localeCompare](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare) compares text for alphabetical sorting.
- [Vite environment variables](https://vite.dev/guide/env-and-mode) expose values prefixed with `VITE_` through `import.meta.env`. The API module reads the base URL there.
- [Express responses](https://expressjs.com/en/5x/api/) support ending a response without a body. The delete handler sends 204 with `end()`.
- [AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController) cancels an earlier list request during effect cleanup. The client ignores aborted results.

## Challenges

The original files were nested in repeated server and client folders. Restoring their locations required updating imports and startup scripts. I checked the client build and exercised the API after moving them.
