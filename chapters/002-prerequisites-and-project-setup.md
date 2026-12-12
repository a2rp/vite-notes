# 2. Prerequisites and Project Setup

## Goals
- Check whether Node.js and a package manager are available.
- Create a Vite project from the official scaffold.
- Explain what install, development, build, and preview commands do.
- Fix common first-run problems safely.

## 1. What you need

Vite is a Node-based development tool. For a normal local project, install a supported Node.js release and use a package manager such as npm, pnpm, Yarn, or Bun. The exact minimum Node.js version can change across Vite releases, so check the current Getting Started page and the version required by the Vite version you install.

Check your terminal:

~~~sh
node --version
npm --version
~~~

If a command is not found, install Node.js from its official distribution and open a new terminal. On Windows, a terminal opened before installation may not have the updated PATH.

## 2. Scaffold a project

The official create command offers templates. For example:

~~~sh
npm create vite@latest
~~~

Follow the prompts to choose a project name and framework or starter. To create a plain JavaScript starter directly:

~~~sh
npm create vite@latest hello-vite -- --template vanilla
cd hello-vite
npm install
~~~

The first double dash passes the template option through the package runner to the Vite scaffolder. Template names and prompts can evolve; use the create command help or the official guide if your CLI offers different options.

Scaffolding writes starter files. npm install reads package.json, downloads the declared packages, and creates or updates a lockfile such as package-lock.json. Commit the lockfile in an application so teammates and CI can install a consistent dependency tree.

## 3. Understand package.json scripts

A scaffold commonly includes scripts similar to:

~~~json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
~~~

Run them with:

~~~sh
npm run dev
npm run build
npm run preview
~~~

- dev starts a local development server. The terminal prints the address; open that address in your browser.
- build creates deployable files, usually in dist.
- preview locally serves the built output so you can inspect the production build before deployment.

preview is a local verification server. It is not a production server designed to host your public application.

## 4. Your first run

After starting npm run dev, open the exact URL shown in the terminal. Change a visible string in the starter source and save. Confirm that the page updates. Then stop the server with Ctrl+C.

Next run npm run build. If the command succeeds, inspect dist and try npm run preview. The build may reveal issues that do not appear in development, so both commands belong in your basic workflow.

## 5. Package manager choices

Use one package manager consistently within a project. Different managers create different lockfiles and resolve dependencies with different rules. Avoid committing package-lock.json, pnpm-lock.yaml, and yarn.lock together unless the repository intentionally supports multiple package managers.

The commands differ by manager, but the ideas are the same:

| Task | npm | pnpm | Yarn |
| --- | --- | --- | --- |
| Install dependencies | npm install | pnpm install | yarn install |
| Run script | npm run dev | pnpm dev | yarn dev |
| Add a package | npm install name | pnpm add name | yarn add name |

Check your team's conventions before switching managers.

## 6. Common setup errors

### node or npm is not recognized
Install Node.js, reopen the terminal, and verify node --version. Avoid randomly changing system paths without understanding the installation.

### The requested Node version is unsupported
Read the error and check Vite's current requirements. Upgrade Node.js to a supported release; do not try to suppress an engine error as the first fix.

### Port 5173 is already in use
Vite may offer another port. Use the URL printed in the terminal. To select a port, you can later use the CLI option --port or server configuration.

### Dependencies appear corrupted
Stop the dev server first. Inspect the package manager's error. If a clean install is needed, remove generated dependencies only when you understand that they can be restored from the manifest and lockfile. Keep the lockfile; it records the resolved dependency tree.

### Browser shows a blank page
Look at the browser console and terminal. Check that the HTML module script points to a real file, that imports use correct paths and letter casing, and that JavaScript has no runtime error.

## Exercises

### Exercise 1: Identify each command
What does each command do: npm install, npm run dev, npm run build, and npm run preview?

**Answer:** Install dependencies from the manifest; start local development; create production output; serve that output locally for inspection.

### Exercise 2: Locate the scripts
Open a Vite project's package.json. Which script starts the development server, and which one produces deployable output?

**Answer:** Usually dev starts Vite and build runs vite build. Verify the actual scripts because templates may customize them.

### Exercise 3: Explain the lockfile
Why should a team usually commit its application lockfile?

**Answer:** It records resolved package versions so other developers and CI can reproduce the dependency tree more consistently.

## Challenges

### Challenge 1: Make a first build
Scaffold a vanilla project, install packages, start it, edit a visible heading, build it, and preview the build.

**Sample completion checklist:** The edited heading appears locally; npm run build succeeds; the preview server displays the built page.

### Challenge 2: Diagnose a wrong URL
The terminal says Vite is available at http://localhost:5174/, but you open port 5173 and see another app. Explain the fix.

**Answer:** Open the URL Vite printed, on port 5174. Port 5173 was already occupied, so Vite selected another available port.

## Key takeaways
- Read the current Node.js requirement before installing or upgrading Vite.
- Scaffolding creates starter files; installing resolves dependencies.
- Development, build, and preview serve different purposes.
- Follow one package manager and commit the matching lockfile.
- Use terminal and browser errors as clues instead of deleting project files blindly.

## References
- [Vite: Getting Started](https://vite.dev/guide/)
- [Node.js: Download and installation](https://nodejs.org/en/download)
- [npm: npm create](https://docs.npmjs.com/cli/commands/npm-init)
- [npm: scripts](https://docs.npmjs.com/cli/using-npm/scripts)
