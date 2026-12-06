# TypeScript

## `tsconfig.json`

```jsonc
{
  "compilerOptions": {
    // File layout
    "rootDir": "./src",
    "outDir": "./dist",

    // Modern Node ESM
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "target": "es2023",
    "lib": ["es2023"],
    "types": ["node"],
    "resolveJsonModule": true,

    // Outputs
    "sourceMap": true,
    "declaration": true,
    "declarationMap": true,
    "removeComments": true,

    // Strictness
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitReturns": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,

    // Module safety
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "noUncheckedSideEffectImports": true,
    "moduleDetection": "force",
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true,
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"],
}
```

**What it does:** Tells the TypeScript compiler where the source files are, where to put the output, which module system to target, and how strict the type checking must be. `pnpm exec tsc --init` creates the first version of this file, then it is edited by hand.

**Parameters:**

| Param                          | Type     | Description                                                       |
| ------------------------------ | -------- | ----------------------------------------------------------------- |
| `rootDir`                      | string   | Folder that holds the source files, `./src`.                      |
| `outDir`                       | string   | Folder that receives the compiled files, `./dist`.                |
| `module`                       | string   | Module system of the output, `nodenext`.                          |
| `moduleResolution`             | string   | How imports are resolved, `nodenext`.                             |
| `target`                       | string   | JavaScript version of the output, `es2023`.                       |
| `lib`                          | string[] | Built-in type definitions included, `["es2023"]`.                 |
| `types`                        | string[] | Type packages loaded globally, `["node"]`.                        |
| `resolveJsonModule`            | boolean  | Allows importing `.json` files.                                   |
| `sourceMap`                    | boolean  | Emits a `.map` file for each output file.                         |
| `declaration`                  | boolean  | Emits a `.d.ts` type file for each output file.                   |
| `declarationMap`               | boolean  | Emits a `.d.ts.map` file for each declaration file.               |
| `removeComments`               | boolean  | Drops comments from the compiled output.                          |
| `strict`                       | boolean  | Turns on all strict type checking options.                        |
| `noUncheckedIndexedAccess`     | boolean  | Adds `undefined` to types read through an index.                  |
| `exactOptionalPropertyTypes`   | boolean  | Optional properties cannot be set to `undefined` explicitly.      |
| `noImplicitReturns`            | boolean  | Errors when a function has a code path with no `return`.          |
| `noImplicitOverride`           | boolean  | Requires the `override` keyword when overriding a member.         |
| `noFallthroughCasesInSwitch`   | boolean  | Errors on `switch` cases that fall through without `break`.       |
| `noUnusedLocals`               | boolean  | Errors on declared but unused local variables.                    |
| `noUnusedParameters`           | boolean  | Errors on declared but unused function parameters.                |
| `verbatimModuleSyntax`         | boolean  | Keeps `import` and `export` statements as written.                |
| `isolatedModules`              | boolean  | Requires each file to be valid on its own.                        |
| `noUncheckedSideEffectImports` | boolean  | Errors when a side effect import cannot be resolved.              |
| `moduleDetection`              | string   | `force` treats every file as a module.                            |
| `forceConsistentCasingInFileNames` | boolean | Requires import paths to match file name casing.              |
| `skipLibCheck`                 | boolean  | Skips type checking of `.d.ts` files.                             |

**In this code:** the project compiles `src/**/*` into `dist/` as Node ESM (`nodenext`), targets `es2023`, includes the Node.js types, and enables all strict checks. `node_modules` and `dist` are excluded.

---

## `dev`

```json
"dev": "tsx watch src/index.ts",
```

**What it does:** Runs `src/index.ts` without a build step and restarts it when a file changes.

**In this code:** starts the Express server in watch mode during development.

---

## `build`

```json
"build": "tsc",
```

**What it does:** Runs the TypeScript compiler using `tsconfig.json`.

**In this code:** compiles `src/` into `dist/` for production.

---

## `start`

```json
"start": "node dist/index.js",
```

**What it does:** Runs the compiled JavaScript file with Node.js.

**In this code:** serves the built app from `dist/index.js`.

---

## `devDependencies`

```json
"@types/express": "^5.0.6",
"@types/node": "^26.6.11",
"tsx": "^4.23.15",
"typescript": "^7.0.2"
```

**What it does:** Lists the packages needed only while developing and building the project.

**Parameters:**

| Param            | Type   | Description                                    |
| ---------------- | ------ | ---------------------------------------------- |
| `@types/express` | string | Type definitions for Express.                  |
| `@types/node`    | string | Type definitions for Node.js APIs.             |
| `tsx`            | string | Runs TypeScript files directly, used by `dev`. |
| `typescript`     | string | The `tsc` compiler, used by `build`.           |

**In this code:** these packages provide the compiler, the runner, and the type definitions for Express and Node.js.
