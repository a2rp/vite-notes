# 20. Library Mode and Publishing Packages

## Goals
- Distinguish a website build from a reusable library build.
- Configure a simple library entry.
- Understand formats, package exports, and peer dependencies.
- Test the published package from a consumer project.

## 1. App build or library build?

An application build starts from HTML and creates files for a website. A library build starts from JavaScript or TypeScript entry modules and creates files another project can import.

A library needs a clear public API. Export only intended functions or components, document supported runtimes, and avoid exposing internal file paths as public API.

## 2. Configure library mode

A simplified Vite config uses library settings:

~~~js
import { defineConfig } from 'vite';

export default defineConfig({
  build: {
    lib: {
      entry: 'src/index.js',
      name: 'TinyMath',
      formats: ['es'],
      fileName: 'tiny-math'
    }
  }
});
~~~

For a library that supports other formats, set the required formats and global name according to the current docs. Browser global formats have additional constraints. Do not publish formats your consumers cannot use or test.

## 3. Package metadata and exports

package.json should describe the package, generated files, and public entry points. Modern packages commonly use the exports field to define supported imports:

~~~json
{
  "name": "tiny-math",
  "type": "module",
  "files": ["dist"],
  "exports": {
    ".": {
      "import": "./dist/tiny-math.js"
    }
  }
}
~~~

The exact output names depend on configuration. Match package metadata to the actual generated files. Test installation from a packed tarball, not only through a workspace alias.

## 4. Peer dependencies

If a UI component library expects the consumer to provide React, declare it as a peer dependency and externalize it from the library bundle as recommended by the current Vite configuration. Bundling a second framework runtime can increase size or break hooks/context identity.

A utility library may bundle its small dependencies instead. Decide based on package size, licensing, compatibility, and consumer expectations.

## 5. CSS and types

If the library imports CSS, decide how consumers will load it and publish the resulting stylesheet path. TypeScript consumers need declarations. Vite's library build does not automatically define every type-generation workflow; use an appropriate type-generation tool and verify package exports point to the declaration files.

Document whether consumers import CSS separately and whether the library supports server-side rendering.

## 6. Release checklist

Before publishing:
- build all intended formats;
- test the package from a clean consumer project;
- verify exports, types, and styles;
- check package contents with the package manager's pack command;
- confirm the license and version;
- publish a tagged release and keep changelog notes.

## Exercises

### Exercise 1: Choose the build
Should a reusable date-formatting package start from index.html?

**Answer:** Usually no. Library mode starts from one or more module entries.

### Exercise 2: Peer dependency
Why might a React component package declare React as a peer dependency?

**Answer:** The consumer should provide the shared React runtime; bundling another copy can increase size and break runtime identity assumptions.

### Exercise 3: CSS contract
What should library documentation explain about a generated stylesheet?

**Answer:** The file path and whether consumers need to import it separately.

## Challenges

### Challenge 1: Package a utility
Create a small math library, build it in ES module format, pack it locally, install it in a separate demo project, and import its public function.

**Sample completion:** The demo imports from the package name, not a private source path, and runs after installation from the tarball.

### Challenge 2: Audit package metadata
Compare the exports field with files actually present in dist.

**Answer:** Every export target must exist in the published package, including its JS and type declaration files if they are exposed.

## Key takeaways
- Library builds start from module entries rather than an app HTML page.
- Public exports are a contract; keep them small and documented.
- Externalize shared frameworks when consumers should supply them.
- Ensure styles and types are included and exported correctly.
- Validate a packed artifact in a separate consumer project.

## References
- [Vite: Library Mode](https://vite.dev/guide/build#library-mode)
- [npm: package.json exports](https://docs.npmjs.com/cli/configuring-npm/package-json#exports)
- [TypeScript: Publishing declaration files](https://www.typescriptlang.org/docs/handbook/declaration-files/publishing.html)
