# 13. Path Aliases and Module Resolution

## Goals
- Understand relative imports and package resolution.
- Configure aliases without confusing Vite and TypeScript.
- Recognize package exports and resolution conditions.
- Troubleshoot imports that work on one machine but fail elsewhere.

## 1. Relative paths

A relative import is resolved from the module that contains it:

~~~js
import { formatDate } from '../shared/format-date.js';
~~~

Use relative paths when files are nearby and the relationship is clear. Keep exact filename capitalization because deployment systems may use case-sensitive filesystems.

Package imports such as import React from 'react' resolve through the package manager's installed dependency tree and the package's export metadata.

## 2. Add an alias when it helps

A Vite alias can make repeated long paths easier to read:

~~~js
import { fileURLToPath, URL } from 'node:url';
import { defineConfig } from 'vite';

export default defineConfig({
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url))
    }
  }
});
~~~

The replacement should be an absolute filesystem path. A stable alias may shorten imports such as @/components/Button. Do not create many aliases that make the project harder to navigate.

## 3. Configure TypeScript too

Vite resolves imports at runtime/build time. The TypeScript compiler and editor have their own path-resolution configuration. If the project uses TypeScript, add a matching paths mapping in the relevant tsconfig file and verify the project references actually inherit it.

If Vite can build but the editor marks an alias red, the editor/type-checker config may be missing. If the editor is happy but Vite reports a failed resolution, the Vite alias may be missing or incorrect.

## 4. Package exports and conditions

Packages may publish different entry points for browser, Node.js, development, or type declarations. Their package.json exports field defines what import paths are public. Do not reach into a package's private internal file path if it is not part of the package's documented exports.

Vite's resolve conditions can affect which package entry is selected. Change conditions only when you understand the package and runtime target; an incorrect condition can select code meant for the wrong environment.

## 5. Useful resolution options

The resolve section has options for aliases, extensions, package deduplication, conditions, and symlink behavior. Most projects should keep defaults. In a monorepo, dedupe may help ensure a single copy of a framework runtime is used. Symlink behavior can affect workspace packages; test it rather than applying settings by habit.

Avoid omitting file extensions in a way that creates ambiguous matches. Prefer explicit imports when files with similar names or multiple extensions exist.

## Exercises

### Exercise 1: Relative path
From src/pages/Home.js, how do you import src/lib/date.js?

**Answer:** ../../lib/date.js because you move up from pages to src and then enter lib.

### Exercise 2: Alias debugging
Vite resolves @/ui/Card but TypeScript cannot find the module. What should you inspect?

**Answer:** Confirm the TypeScript paths mapping and tsconfig inheritance; Vite and the TypeScript checker use separate configuration.

### Exercise 3: Package internals
Why can importing package-name/internal/file.js fail even though that file exists in node_modules?

**Answer:** The package may not export that internal path. Package exports can restrict public import paths.

## Challenges

### Challenge 1: Create one alias
Create a single @ alias to src, use it in two modules, then confirm both the dev server and production build resolve it.

**Sample answer:** Configure an absolute Vite alias and matching TypeScript paths if needed; run the project build and type check.

### Challenge 2: Diagnose casing
An import works on Windows but fails in Linux CI. The source file is named HeaderCard.jsx but import says headerCard.jsx. What is the fix?

**Answer:** Make the import match the exact filename and commit the rename with correct case.

## Key takeaways
- Relative paths are resolved from the importing file.
- Aliases can simplify repeated paths but should remain few and clear.
- Vite and TypeScript may need separate alias settings.
- Package exports define supported import paths.
- Test resolution on case-sensitive CI or deployment environments.

## References
- [Vite: resolve Options](https://vite.dev/config/shared-options#resolve-alias)
- [Vite: Dependency Pre-Bundling and monorepos](https://vite.dev/guide/dep-pre-bundling)
- [TypeScript: paths](https://www.typescriptlang.org/tsconfig/paths.html)
- [Node.js: Packages and exports](https://nodejs.org/api/packages.html)
