# 12. Modes, Environment Variables, and Secrets

## Goals
- Explain Vite modes and .env file loading.
- Read client-visible environment values safely.
- Keep private secrets out of the browser bundle.
- Avoid assuming environment values have numeric or boolean types.

## 1. Built-in values

Vite exposes built-in flags through import.meta.env, including MODE, DEV, PROD, BASE_URL, and SSR. They describe the current mode, environment, base path, and whether code is running in an SSR context.

~~~js
if (import.meta.env.DEV) {
  console.info('Development diagnostics enabled');
}
~~~

Vite can replace these values during build. Keep the complete property expressions intact so static replacement can work.

## 2. Custom variables

By default, variables beginning with VITE_ may be exposed to client-side code:

~~~text
VITE_PUBLIC_API_URL=https://api.example.test
PRIVATE_SERVICE_KEY=do-not-expose-this
~~~

~~~js
const apiUrl = import.meta.env.VITE_PUBLIC_API_URL;
~~~

The first variable can become part of the browser code. The second is not exposed by default. Treat every VITE_ value as public: a user can inspect built JavaScript and network requests. Never put passwords, private API keys, signing secrets, or database credentials in a client variable.

For private credentials, use a backend or serverless endpoint that keeps the secret on the server and enforces authorization.

## 3. .env files and precedence

Common files include:

~~~text
.env
.env.local
.env.development
.env.production
.env.development.local
.env.production.local
~~~

Generic files are loaded alongside mode-specific files. Mode-specific values take precedence over generic ones, and variables already present in the process environment have high priority. Local override files should normally be ignored by Git.

Restart the dev server after editing an env file. Vite loads environment values at startup rather than updating them like an ordinary module edit.

## 4. Modes are not the same as DEV/PROD

The dev command normally uses development mode and build normally uses production mode. A command can select another mode, such as a staging environment, with the CLI's mode option. The built-in PROD flag describes the production environment setting; MODE tells you the selected mode name.

Do not use a custom mode as a replacement for secure deployment configuration. A staging build is still browser code: any exposed variable is visible to users who can load it.

## 5. Values are strings

Environment file values are strings. Convert them deliberately:

~~~js
const pageSize = Number(import.meta.env.VITE_PAGE_SIZE ?? 20);
const showHints = import.meta.env.VITE_SHOW_HINTS === 'true';
~~~

Validate values before relying on them. Number('not-a-number') produces NaN, and a missing value may need a fallback. Consider a small validation function that reports a useful configuration error during startup.

## Exercises

### Exercise 1: Public or private?
Can VITE_PAYMENT_SECRET safely hold a private payment key?

**Answer:** No. The VITE_ prefix exposes it to browser code. Keep private credentials on a server.

### Exercise 2: Convert a number
VITE_MAX_ITEMS is set to 12. What type is import.meta.env.VITE_MAX_ITEMS, and how can code turn it into a number?

**Answer:** It is a string. Use Number(value), then validate that the result is finite and in an allowed range.

### Exercise 3: Restart needed?
Do you need to restart Vite after changing .env.development?

**Answer:** Yes. Restart the development server so Vite reloads the environment files.

## Challenges

### Challenge 1: Define safe sample variables
Create an example env file containing a public API base URL and a private server credential. Explain which one frontend code may read.

**Sample answer:** VITE_API_BASE_URL may be read by frontend code if it is intended to be public. API_PRIVATE_KEY must be read only by a server and must not use the VITE_ prefix.

### Challenge 2: Validate a feature flag
Read VITE_SHOW_BETA and enable a beta UI only when the value is exactly the string true.

**Answer:** Use import.meta.env.VITE_SHOW_BETA === 'true'. This avoids treating the string false as truthy.

## Key takeaways
- Vite exposes selected environment variables through import.meta.env.
- By default, VITE_ values are browser-visible and are not secret.
- Mode-specific files and process environment values affect precedence.
- Env values are strings; parse and validate them.
- Restart the server after changing env files.

## References
- [Vite: Env Variables and Modes](https://vite.dev/guide/env-and-mode)
- [Vite: Configuring Environment Variables in Config](https://vite.dev/config/#using-environment-variables-in-config)
- [OWASP: Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
