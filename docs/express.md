# Express

## `Importing the module`

```ts
import express, { type Request, type Response } from "express";
```

**What it does:** Loads the Express module and its type definitions.

**In this code:** `express` is the default import used to create the app. `Request` and `Response` are imported as types only, so they are removed from the compiled output.

---

## `express()`

```ts
const app = express();
```

**What it does:** Creates an Express application object.

**Returns:** an Express application, which holds routes and the server configuration.

**In this code:** creates the `app` that serves the `/health` route and listens on port `3000`.

---

## `app.get()`

```ts
app.get("/health", (req: Request, res: Response) => {
  res.send({ msg: "ok" });
});
```

**What it does:** Registers a handler for `GET` requests on the given path.

**Parameters:**

| Param     | Type     | Description                        |
| --------- | -------- | ---------------------------------- |
| `path`    | string   | The URL path, `/health`.           |
| `handler` | function | Runs when a `GET` request matches. |

**Callback arguments:**

| Arg   | Class              | What it is                                  |
| ----- | ------------------ | ------------------------------------------- |
| `req` | `express.Request`  | The incoming HTTP request.                  |
| `res` | `express.Response` | The response object used to send data back. |

**In this code:** responds with the JSON body `{ msg: "ok" }` when `/health` is requested.

---

## `app.listen()`

```ts
app.listen(PORT, () => {
  console.log(`Server is running at http://localhost:${PORT}`);
});
```

**What it does:** Starts an HTTP server and listens for connections on a port.

**Parameters:**

| Param      | Type     | Description                            |
| ---------- | -------- | -------------------------------------- |
| `port`     | number   | The port to listen on, `3000`.         |
| `callback` | function | Runs once the server starts listening. |

**Returns:** an `http.Server` instance.

**In this code:** starts the server on port `3000` and logs the local URL.
