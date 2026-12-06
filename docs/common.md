# Common

## `dependencies`

```json
"cors": "^2.8.6",
"dotenv": "^18.0.10",
"express": "^5.3.0",
"mysql2": "^3.26.1",
"pg": "^8.23.1"
```

**What it does:** Lists the packages the project needs at runtime.

**Parameters:**

| Param     | Type   | Description                                      |
| --------- | ------ | ------------------------------------------------ |
| `cors`    | string | Middleware that adds CORS headers.               |
| `dotenv`  | string | Loads environment variables from `.env`.         |
| `express` | string | The web framework used by `src/index.ts`.        |
| `mysql2`  | string | MySQL database driver.                           |
| `pg`      | string | PostgreSQL database driver.                      |

**In this code:** only `express` is used so far. The other packages are installed and ready to be imported.
