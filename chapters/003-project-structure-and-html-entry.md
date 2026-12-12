# 3. Project Structure and the HTML Entry

## Goals
- Recognize the common files in a Vite project.
- Understand why index.html is part of Vite's source graph.
- Follow the path from HTML to JavaScript, CSS, and other modules.
- Know when a multi-page setup needs more than one HTML entry.

## 1. A small project tree

A simple vanilla Vite project often resembles:

~~~text
my-app/
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js       # optional until configuration is needed
├── public/              # optional files copied/served as-is
└── src/
    ├── main.js
    ├── style.css
    └── counter.js
~~~

Framework templates may add files such as App.jsx, App.vue, or a framework-specific HTML/TypeScript entry. The exact tree is a template choice, not a rule that every Vite project must follow.

- package.json records project metadata, dependencies, and scripts.
- The lockfile records resolved dependencies for reproducible installs.
- index.html is the browser document and usually the main application entry.
- src contains code and assets imported by the module graph.
- public is for files that should be served or copied without being imported and transformed.

Keep source code organized by purpose. A tiny demo may only need a few files; a larger app can organize features into folders such as components, pages, and services.

## 2. Why index.html is special

In many older bundler setups, HTML is treated only as a template around a JavaScript bundle. Vite treats HTML as source code. It processes module scripts and linked assets, so HTML is an entry into the application graph.

Example:

~~~html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="A small learning project" />
    <title>My Vite App</title>
  </head>
  <body>
    <main>
      <h1>Hello</h1>
      <p id="status">Starting...</p>
    </main>
    <script type="module" src="/src/main.js"></script>
  </body>
</html>
~~~

The module script points to an application entry. Vite resolves that path in development and processes the dependency graph for a production build. A module script can use import and export syntax.

## 3. Trace a page from HTML to modules

Suppose main.js contains:

~~~js
import { formatStatus } from './status.js';
import './style.css';

document.querySelector('#status').textContent = formatStatus('Ready');
~~~

Vite follows those imports. status.js and style.css are dependencies of main.js. If status.js imports another module, that module becomes part of the graph too.

Relative source imports are resolved from the importing file. For example, from src/main.js, ./status.js means src/status.js. A leading slash such as /src/main.js is resolved from the Vite project root in the HTML entry.

If a file fails to load, check the path, capitalization, and browser network panel. A path that works on a case-insensitive Windows filesystem may fail on a case-sensitive Linux host if the letter casing does not match the actual filename.

## 4. HTML can use Vite features

Vite can process module script references and asset links in HTML. You can add a favicon, page metadata, and stylesheet links like in ordinary HTML. For source code, importing CSS from JavaScript is also common.

Keep essential accessibility metadata in the actual document: a language attribute, a descriptive page title, a viewport declaration, and meaningful semantic landmarks. Vite does not decide whether your HTML is accessible.

Avoid putting secrets in HTML or frontend JavaScript. Anything shipped to a browser can be inspected by a user.

## 5. Multiple pages

A multi-page site can have multiple HTML files at the project root, for example:

~~~text
site/
├── index.html
├── help/index.html
└── src/
    ├── main.js
    └── help.js
~~~

During development, each HTML document can be opened directly. For production, configure the build inputs for each entry if the default discovery does not include the desired pages. The exact configuration depends on the current Vite version and build options; see the official multi-page application section before copying an example.

Use a multi-page app when pages are separate documents with distinct entry scripts, metadata, or server behavior. A single-page app usually has one HTML entry and changes views in client-side code.

## Exercises

### Exercise 1: Label the files
In the tree above, which file declares scripts, which file is the HTML entry, and which folder contains imported application source?

**Answer:** package.json declares scripts; index.html is the page entry; src contains application source.

### Exercise 2: Resolve a relative path
From src/main.js, what file does ../shared/date.js refer to if shared is a sibling of src at the project root?

**Answer:** It refers to shared/date.js at the project root, because .. moves from src back to the root.

### Exercise 3: Find the likely bug
A project contains src/Main.js, but index.html references /src/main.js. Why might it work on one machine and fail after deployment?

**Answer:** Filename case differs. Some filesystems ignore case while Linux hosting commonly does not. Make the import match the exact filename.

## Challenges

### Challenge 1: Add a second HTML page
Create help/index.html with its own title and a module script at src/help.js. Make the script put a message into a paragraph on that page.

**Sample solution:** Add a paragraph with id status to help/index.html, load /src/help.js as type module, then in help.js set document.querySelector('#status').textContent to a help message. If the page is missing from the production output, consult Vite's current multi-page build input instructions.

### Challenge 2: Draw the import graph
Create main.js, format.js, and style.css. Import the formatter and stylesheet from main.js, then draw arrows from each importer to its imports.

**Sample answer:** index.html -> main.js; main.js -> format.js; main.js -> style.css.

## Key takeaways
- Templates can choose different structures, but index.html is an important Vite entry.
- Vite follows HTML module references and source imports.
- Relative paths are based on the file containing the import.
- Multi-page projects use multiple HTML documents and may need build input configuration.
- Correct filename casing and semantic HTML matter in production.

## References
- [Vite: Getting Started and HTML entry points](https://vite.dev/guide/)
- [Vite: Multi-Page App](https://vite.dev/guide/build.html#multi-page-app)
- [MDN: HTML basics](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML)
- [MDN: script element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)
