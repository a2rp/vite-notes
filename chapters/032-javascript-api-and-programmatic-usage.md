# 32. JavaScript API and Programmatic Usage

## Goals
- Know when to use Vite's JavaScript API.
- Start and close a development server programmatically.
- Run a build from a Node script.
- Manage lifecycle and configuration deliberately.

## 1. When to use the API

Most applications should use package scripts and the CLI. The JavaScript API is useful when a tool needs to embed Vite, create a custom development workflow, run a build from another process, or integrate with a backend tool.

Programmatic use adds lifecycle responsibilities. Your script must handle errors, close servers, and pass an explicit root or config when the working directory is not predictable.

## 2. Create a dev server

A simplified Node script:

~~~js
import { createServer } from 'vite';

const server = await createServer({
  configFile: './vite.config.js',
  server: {
    port: 5173
  }
});

try {
  await server.listen();
  server.printUrls();
} catch (error) {
  await server.close();
  throw error;
}
~~~

Check the current JavaScript API documentation for the exact return type and options. In a real long-running process, connect server closure to the process lifecycle and avoid starting multiple instances accidentally.

## 3. Programmatic build

A build script can call build:

~~~js
import { build } from 'vite';

await build({
  configFile: './vite.config.js'
});
~~~

Pass only the configuration overrides needed by the caller. Keep shared options in the project config where possible so the CLI and programmatic build behave consistently.

## 4. Custom middleware

Vite's dev server can be integrated into a custom Node server. Middleware order matters: an application may need Vite's HTML fallback or transform behavior. Read the current SSR or server API docs for the recommended middleware mode and lifecycle.

Do not assume a dev server API is a production HTTP server. In production, serve built assets through the application server or hosting platform designed for the workload.

## 5. Error and resource handling

Wrap startup and build calls so failures produce useful process exit codes. Close the server in finally blocks or on process signals. Log the actual configuration context without printing secrets.

## Exercises

### Exercise 1: CLI or API?
A simple frontend repository only needs dev and build commands. Which interface should it use?

**Answer:** Usually package scripts and the CLI. The API is useful when embedding or automating Vite from another program.

### Exercise 2: Close the server
Why should a programmatic script close the dev server?

**Answer:** To release sockets, watchers, and other resources when the process is done or fails.

### Exercise 3: Build
Which API function performs a programmatic build?

**Answer:** The build function exported by Vite.

## Challenges

### Challenge 1: Add a build script
Create a Node script that invokes the Vite build and exits with a non-zero status if it fails.

**Sample answer:** Import build from vite, await build inside try/catch, log the error, and set process.exitCode = 1 in the catch.

### Challenge 2: Embed the dev server
Create a small tool that starts the Vite server and closes it on a termination signal.

**Sample completion:** The script starts once, prints the URLs, and calls server.close when SIGINT or SIGTERM is received.

## Key takeaways
- CLI scripts are simplest for ordinary project workflows.
- Use the JavaScript API for custom integration or embedding.
- Close servers and propagate failures explicitly.
- Keep programmatic and CLI configuration aligned.
- A dev server API is not a substitute for production hosting.

## References
- [Vite: JavaScript API](https://vite.dev/guide/api-javascript)
- [Vite: Server-Side Rendering](https://vite.dev/guide/ssr)
- [Node.js: Process Signals](https://nodejs.org/api/process.html#signal-events)
