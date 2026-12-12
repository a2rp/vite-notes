# 1. Vite Overview and Development Model

## Goals

After this chapter, you can explain what Vite does, distinguish its development server from its production build, describe how browser-native JavaScript modules help local development, and choose a sensible next step when starting a project.

## 1. What Vite is

Vite is a frontend build tool. It provides a development server while you write an application, then creates deployable files for production. It works with plain HTML, CSS, and JavaScript and can be extended for frameworks such as React, Vue, and Svelte through plugins.

A build tool connects parts of a frontend workflow: it serves source files, understands imports, applies transformations, processes assets, and prepares output for a web server. Vite supplies defaults so a beginner can start without first designing a large configuration system.

Vite is not a UI framework. React, Vue, or another framework describes how to build the user interface. Vite helps run and package that application. A project can use Vite without a framework at all.

## 2. The two main phases

### Development

Run the development server while editing. Vite serves the project over HTTP, processes modules when the browser requests them, and updates the page during development. It uses the browser's native ES module support for much of this workflow instead of bundling the whole application before every edit.

A simplified module graph might look like this:

```text
index.html
  └── src/main.js
       ├── src/style.css
       └── src/math.js
```

If `main.js` imports `math.js`, the browser can request the modules separately. Vite resolves project imports and provides development-time transformations where needed. This shortens the feedback loop: edit a file, save, and inspect the result.

### Production build

A production build prepares files for deployment. It processes the application graph, optimizes output, handles assets, and writes static files to an output directory (commonly `dist`). A production server serves those generated files; it does not run the Vite development server for every visitor.

```text
source files + config  --vite build-->  dist/  --web host-->  visitors
```

The exact build internals can change between Vite major versions. Current Vite documentation describes Rolldown in its build flow. When a configuration depends on a bundler-specific option, check the documentation for the version installed in your project.

## 3. Start with a tiny mental model

Think of Vite as two related tools:

1. **A local development server** that makes source code easy to run and inspect.
2. **A production build command** that turns source code into deployable output.

The project source is your editable material. The generated output is a derived artifact. Avoid editing generated `dist` files by hand; change the source and rebuild instead.

## 4. A small plain-JavaScript example

A minimal project can contain:

```text
vite-demo/
├── index.html
└── src/
    ├── main.js
    └── message.js
```

`index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Vite demo</title>
  </head>
  <body>
    <h1 id="heading"></h1>
    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

`src/message.js`:

```js
export function greeting(name) {
  return `Hello, ${name}!`;
}
```

`src/main.js`:

```js
import { greeting } from './message.js';
import './style.css';

document.querySelector('#heading').textContent = greeting('Vite');
```

The `type="module"` attribute tells the browser to treat the entry script as an ES module. Vite sees the HTML entry, follows its module imports, and serves the files in development. Add `src/style.css` with a few rules, then run the project using its package scripts as explained in Chapter 002.

## 5. What Vite does and does not do

Vite can:

- serve and transform source files during development;
- provide hot module replacement (HMR) when supported by a module or framework plugin;
- process CSS, imported assets, and framework files through built-in features and plugins;
- create a production build;
- expose configuration and JavaScript APIs for custom integrations.

Vite does not automatically:

- design your application or choose its data model;
- replace a backend, database, or API;
- guarantee that every plugin works with every other plugin;
- keep secrets safe if you put them in browser-visible source code;
- deploy your application to a host without a deployment setup.

## 6. HMR and the feedback loop

Hot module replacement attempts to update a changed module without a complete page reload. Framework plugins may preserve component state when they can safely do so. HMR is a development convenience; it is not a production feature and should not be used as a substitute for testing a clean page load.

When an edit does not appear, check the browser console and terminal, confirm that the right file is imported, and reload once. A full reload is also useful after changing environment variables or configuration because those changes usually require restarting the development server.

## 7. Common beginner misunderstandings

- **“Vite is React.”** No. React is a UI library; Vite is a build and development tool. A Vite project may use React, Vue, another plugin, or no UI framework.
- **“The dev server is production.”** No. Run the production build and preview or deploy its output to test the production path.
- **“Everything in `public` is imported like source code.”** No. Public files are copied/served as-is; imported assets follow the module graph. See Chapter 008.
- **“A successful build proves the app is correct.”** It proves the build completed. You still need browser checks, tests, accessibility checks, and deployment validation.
- **“Every setting from an old tutorial is current.”** Vite changes over time. Prefer documentation matching the installed version and treat deprecated options carefully.

## 8. First workflow

1. Check that Node.js and a package manager are installed.
2. Create or open a Vite project.
3. Install dependencies and inspect `package.json`.
4. Start the dev server and open its printed local URL.
5. Change a heading, save, and observe the browser update.
6. Run a production build.
7. Inspect the generated output and learn how the chosen host serves it.

Chapter 002 walks through the setup commands and explains what each one does.

## Exercises

### Exercise 1: Identify the role

For each item, write “Vite”, “framework”, “backend”, or “host”:

1. Serves modules locally and creates a production bundle.
2. Provides components and UI state APIs.
3. Validates a payment request using a private server key.
4. Serves the built website to visitors.

**Answer:** 1. Vite. 2. Framework (for example, React). 3. Backend. 4. Host/web server.

### Exercise 2: Trace an import

Given `index.html` loads `src/main.js`, and `main.js` imports `./format.js`, which source files are part of the example's module graph?

**Answer:** `index.html`, `src/main.js`, and `src/format.js` (plus any other modules imported by those files).

### Exercise 3: Explain the build

A teammate says, “I edited `dist/main.js`, so the change is permanent.” What is the problem?

**Answer:** `dist` is generated output. A later build can overwrite the manual change. Edit the source file and rebuild.

## Challenges

### Challenge 1: Draw your current workflow

Draw a three-stage diagram showing source code, Vite development/build commands, and the browser or production host. Label where HMR happens.

**Sample answer:** `src + index.html -> vite dev -> local browser (HMR)` and `src + index.html -> vite build -> dist -> production host -> visitor browser`.

### Challenge 2: Explain Vite in one paragraph

Write a short explanation for a friend who thinks Vite is a framework.

**Sample answer:** “Vite is a tool for running a frontend project locally and preparing it for deployment. A framework such as React defines how the interface is built; Vite serves the project during development and builds optimized files for a host.”

## Key takeaways

- Vite supports both a fast development workflow and a production build.
- The browser and Vite cooperate around an import graph during development.
- `dist` is generated output; source files remain the place to make changes.
- Frameworks, backends, and deployment hosts have different responsibilities.
- Always use documentation appropriate to the Vite version in the project.

## References

- [Vite: Getting Started](https://vite.dev/guide/)
- [Vite: Features](https://vite.dev/guide/features)
- [MDN: JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)