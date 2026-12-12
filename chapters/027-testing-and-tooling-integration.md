# 27. Testing and Tooling Integration

## Goals
- Understand which tools Vite integrates with and which are separate.
- Add a test runner without confusing it with the build command.
- Run checks consistently in development and CI.
- Test built output as well as source behavior.

## 1. Vite is not a test runner

Vite provides development and build infrastructure. A test runner such as Vitest is a separate tool that can reuse Vite configuration and module transforms. Other projects may use Jest, Playwright, Cypress, or browser-native tools for different test levels.

Choose tests by purpose:
- unit tests check small functions or components;
- integration tests check connected parts of the application;
- end-to-end tests exercise real browser flows;
- type checks and linters catch different classes of issues.

No single command replaces all of them.

## 2. Example script setup

After installing and configuring a test tool, a package manifest may include:

~~~json
{
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest",
    "typecheck": "tsc --noEmit",
    "lint": "eslint .",
    "build": "vite build"
  }
}
~~~

Use the commands actually configured by the project. The example illustrates roles; it does not mean these packages are installed by Vite.

## 3. Keep environments clear

A test runner may use a Node environment or a simulated browser DOM. Browser APIs such as document may require a DOM test environment. End-to-end tests should use an actual browser or browser automation.

Tests can depend on environment variables. Keep test secrets out of source control and use safe test credentials or mocks. Do not connect a practice test suite to production data.

## 4. CI workflow

A useful CI sequence is:
1. install from the committed lockfile;
2. run lint and type checks;
3. run unit and integration tests;
4. build production output;
5. optionally run browser smoke tests against the built app.

Run the same scripts locally before pushing. CI should use a supported Node version and a deterministic install command.

## 5. Test the deployment path

A build can succeed while routing or asset paths are wrong. Run preview, exercise key navigation, and test configured base paths. For server integrations, test the backend's rendered tags and manifest lookup in the environment where the backend runs.

## Exercises

### Exercise 1: Tool roles
Which tool would you choose for type checking, and which for clicking through a browser workflow?

**Answer:** TypeScript compiler for type checking; a browser automation tool such as Playwright for end-to-end browser flows.

### Exercise 2: Unit versus end-to-end
A pure function formats a date. What is a suitable first test level?

**Answer:** A unit test.

### Exercise 3: CI sequence
Why install from the lockfile in CI?

**Answer:** To reproduce the dependency tree recorded by the project and detect manifest/lockfile mismatches.

## Challenges

### Challenge 1: Build a check script
Add a test command and a typecheck command only if the tools are configured. Run them before the build and write down the expected output.

**Sample answer:** The checks report failures with non-zero exit codes; CI stops before deployment when a required check fails.

### Challenge 2: Smoke-test preview
Build and preview the app, then test a main route, an asset, and one important interaction.

**Sample completion:** Each check is repeatable, and any failure has a clear command or browser trace to diagnose.

## Key takeaways
- Vite supports the app pipeline but is not itself a complete test suite.
- Unit, integration, browser, lint, and type checks are complementary.
- Keep tests isolated from production data and secrets.
- CI should install reproducibly and run project scripts.
- Preview and deployment-path checks catch issues a build alone cannot.

## References
- [Vitest: Guide](https://vitest.dev/guide/)
- [Playwright: Getting Started](https://playwright.dev/docs/intro)
- [TypeScript: Compiler Options](https://www.typescriptlang.org/tsconfig/)
- [Vite: Build Guide](https://vite.dev/guide/build)
