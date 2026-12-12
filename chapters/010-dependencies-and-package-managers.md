# 10. Dependencies and Package Managers

## Goals
- Read dependencies in package.json.
- Add and remove packages using one package manager.
- Understand lockfiles and reproducible installation.
- Recognize the difference between a runtime dependency and a development tool.

## 1. package.json describes the project

A package manifest contains a project name, scripts, and dependency declarations:

~~~json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  },
  "dependencies": {
    "some-ui-library": "^1.2.0"
  },
  "devDependencies": {
    "vite": "^7.0.0"
  }
}
~~~

Use the version range actually selected for your project; this example is illustrative, not a recommendation to install that exact release. Runtime dependencies are needed by the application or its consumers. Development dependencies are tools needed to develop, test, type-check, or build the project.

A library package may classify dependencies differently from a deployable web app. For a published library, inspect peer dependency guidance so consumers do not accidentally receive duplicate framework runtimes.

## 2. Add and remove packages

Use the project's chosen package manager:

~~~sh
npm install date-fns
npm install --save-dev eslint
npm uninstall date-fns
~~~

A package manager updates package.json, the lockfile, and installed packages. Review the diff before committing. Check the package's documentation, maintenance status, license, and compatibility before adding it to a public or production project.

Avoid installing packages just to perform a task already covered by the platform or a dependency you already use. Each dependency has update, security, and maintenance costs.

## 3. The lockfile

The lockfile records exact dependency resolutions. For npm it is package-lock.json; other package managers use their own formats. Commit the lockfile for applications so teammates and continuous integration can reproduce the install more reliably.

In automated builds, use the package manager's frozen or clean-install command so the install fails if the manifest and lockfile disagree. This catches accidental changes that were not committed.

Do not hand-edit lockfile internals. Use the package manager to update it.

## 4. Local packages and workspaces

Monorepos may have multiple packages connected with workspaces. A Vite app can import workspace packages, but package exports, source formats, and dependency optimization may need configuration. Keep package boundaries explicit and test production builds; a workspace package working in dev does not guarantee that its published package is correctly configured.

Symlinked dependencies can behave differently from ordinary registry packages. When Vite reports a dependency optimization warning, first understand the package format and workspace setup before adding configuration workarounds.

## 5. Dependency safety

Install dependencies from sources you trust. Review unexpected package install scripts, keep dependencies updated, and use audit tools as one signal rather than as proof of safety. Avoid sharing credentials or API keys through package scripts or public logs.

When a dependency causes an error, inspect its supported module formats and documented Vite integration. Some packages expose different browser and server entry points.

## Exercises

### Exercise 1: Classify packages
Where would you usually put Vite and an app's UI runtime in a web application?

**Answer:** Vite is usually a development dependency. A UI runtime imported by the browser application is normally a runtime dependency. Templates may structure this differently for specialized builds.

### Exercise 2: Why commit the lockfile?
What practical problem does a lockfile help reduce?

**Answer:** Differences in transitive dependency resolution between developers and CI.

### Exercise 3: Add a development tool
Write an npm command to add a linter as a development dependency.

**Answer:** npm install --save-dev eslint.

## Challenges

### Challenge 1: Review a dependency change
Add a small package, then inspect which files changed and explain each one.

**Sample answer:** package.json records the declaration; the lockfile records the resolved tree; installed package files are generated dependencies and are generally not committed.

### Challenge 2: Reproducible CI
A clean CI install fails because the lockfile is out of sync. What should the developer do?

**Answer:** Reproduce the intended dependency change locally with the chosen package manager, verify package.json and its lockfile are consistent, commit both, and rerun CI.

## Key takeaways
- package.json declares project scripts and package ranges.
- Use a single package manager and its corresponding lockfile.
- Runtime dependencies and build-time tools have different roles.
- Review package quality and compatibility before installation.
- Let package managers update lockfiles rather than editing them by hand.

## References
- [npm: package.json](https://docs.npmjs.com/cli/configuring-npm/package-json)
- [npm: Installing packages](https://docs.npmjs.com/cli/commands/npm-install)
- [npm: package-lock.json](https://docs.npmjs.com/cli/configuring-npm/package-lock-json)
- [Vite: Dependency Pre-Bundling](https://vite.dev/guide/dep-pre-bundling)
