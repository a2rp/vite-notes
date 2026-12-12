# 4. CLI Commands and npm Scripts

## Goals
- Know the common Vite commands and when to use them.
- Pass options through a package script or invoke the CLI directly.
- Understand command-line arguments versus project configuration.
- Build a reliable local check routine.

## 1. The main commands

A locally installed Vite CLI is usually called through package scripts:

~~~json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
~~~

The common commands are:

~~~sh
npm run dev
npm run build
npm run preview
npx vite --help
~~~

The dev command starts the development server. Build creates production output. Preview serves the last build locally. Help prints options supported by the installed CLI. Use the installed CLI help when a flag differs from an online tutorial.

## 2. Why use package scripts?

Package scripts give a project a shared command interface. A teammate does not need to remember a long command or a globally installed Vite version; they can use npm run dev after installing project dependencies.

Add scripts only when they represent real project tasks:

~~~json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "check": "tsc --noEmit"
  }
}
~~~

A TypeScript checking command is separate from the Vite build in many templates. Do not assume the production build performs full static type checking. Inspect the template's scripts and add the checks your project requires.

## 3. Passing arguments

Options can be passed directly to Vite:

~~~sh
npx vite --host 0.0.0.0 --port 5174
~~~

For npm scripts, use a second -- to pass following arguments to the script:

~~~sh
npm run dev -- --host 0.0.0.0 --port 5174
~~~

The exact options are CLI-version-specific; run npx vite --help. Exposing a dev server to the local network with a public host can make it reachable by other devices, so only do that on a network you trust.

You can also set stable project defaults in vite.config.js. Prefer configuration for values that all developers should share and CLI flags for one-off local runs.

## 4. Build and preview correctly

A productive local verification sequence is:

~~~sh
npm run build
npm run preview
~~~

If you edit source after building, rebuild before previewing again. Otherwise, preview continues serving the previous build. Check the preview URL in the terminal; it may use a different port from the dev server.

A successful build is necessary but not sufficient. Open the preview in a browser, test main flows, inspect network requests, and verify that routes and assets work from the deployment path.

## 5. Avoid global-tool confusion

Using a project-local Vite version makes the team and CI use the version recorded in the project's dependency graph. Commands like npm run dev resolve the local executable from node_modules. A globally installed Vite may be a different version and produce confusing results.

If a command reports an unknown option, first check which project and Vite version the terminal is using, then run the local CLI help. Do not install a global version just to bypass a local project mismatch.

## 6. Useful scripts for teams

A frontend application might use:

~~~json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run"
  }
}
~~~

Only include scripts for tools actually installed and configured. Keep names predictable so developers can discover the project workflow from package.json.

## Exercises

### Exercise 1: Match the command
Which command starts the dev server? Which produces the output directory? Which serves the output locally?

**Answer:** npm run dev; npm run build; npm run preview.

### Exercise 2: Pass a one-time port
Write a command to start the npm dev script on port 5180.

**Answer:** npm run dev -- --port 5180.

### Exercise 3: Preview an updated build
You changed source after running build. Why might preview still show old output, and what should you do?

**Answer:** Preview serves generated files from the previous build. Run npm run build again, then reload preview.

## Challenges

### Challenge 1: Create a team script list
Add dev, build, preview, and typecheck scripts using tools already installed in your project. Document what each one checks.

**Sample answer:** dev runs vite; build runs vite build; preview runs vite preview; typecheck runs the project's TypeScript compiler with no emit. If TypeScript is not installed, omit the latter or add the appropriate project dependency and config first.

### Challenge 2: Diagnose a command discrepancy
A developer runs a global vite command and sees a different option set from CI. Give two checks to identify the cause.

**Answer:** Compare the Vite versions resolved by the local project and global executable; run the local project CLI's --help and inspect the lockfile/dependency declaration.

## Key takeaways
- Use project scripts for repeatable project workflows.
- The installed CLI help is the best reference for the installed version.
- Preview the current build, rebuilding after source changes.
- Avoid relying on a global Vite version for team or CI commands.
- Dev server flags can expose the server beyond your machine; use them intentionally.

## References
- [Vite: Command Line Interface](https://vite.dev/guide/cli)
- [npm: Scripts](https://docs.npmjs.com/cli/using-npm/scripts)
- [npm: npx](https://docs.npmjs.com/cli/commands/npx)
