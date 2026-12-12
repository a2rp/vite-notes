# 6. JavaScript Modules and TypeScript

## Goals
- Use ES module imports and exports in a Vite project.
- Understand why the browser requests modules separately during development.
- Know what Vite does with TypeScript and what requires a separate check.
- Avoid common path and type-checking assumptions.

## 1. ES modules are the foundation

Modern JavaScript modules expose values with export and consume them with import:

~~~js
// math.js
export function add(a, b) {
  return a + b;
}
~~~

~~~js
// main.js
import { add } from './math.js';

console.log(add(2, 3));
~~~

A module can use named exports, a default export, or both. Relative paths begin with ./ or ../. Package imports such as react are resolved from installed dependencies. Keep imports explicit and avoid circular dependencies where possible.

In a browser, the entry HTML uses a module script. Vite follows imports and serves each module with the transformations needed for development. In a production build, modules are optimized into deployable assets.

## 2. JavaScript versus TypeScript

Vite can transform TypeScript syntax so browsers receive JavaScript. This transformation strips type annotations; it does not by itself perform complete TypeScript type checking. Type checking is a separate job handled by the TypeScript compiler or another configured tool.

Example:

~~~ts
type GreetingOptions = {
  name: string;
  excited?: boolean;
};

export function greet(options: GreetingOptions): string {
  const ending = options.excited ? '!' : '.';
  return 'Hello, ' + options.name + ending;
}
~~~

The browser never sees the type declarations. They help during development and are removed from runtime output.

Use a TypeScript-aware template if you want its starter files and compiler configuration. Inspect tsconfig files: one may define settings for application source and another for tools such as Vite configuration.

## 3. Type-check explicitly

A project may provide a script such as:

~~~json
{
  "scripts": {
    "typecheck": "tsc --noEmit"
  }
}
~~~

The actual script may need project references or a template-specific command. Run the project's typecheck and build separately. A successful Vite build is not proof that all TypeScript types are valid.

Use types to document function inputs and outputs, catch mistakes, and improve editor support. Avoid using any everywhere; it removes much of the checking benefit. Prefer unknown when a value's type is not yet known, then narrow it safely.

## 4. Paths and aliases

Relative imports are clear for nearby files:

~~~js
import { formatDate } from '../utils/format-date.js';
~~~

For larger applications, an alias can shorten paths. Vite's resolve.alias setting controls bundler resolution. TypeScript editor resolution may also need paths in tsconfig. These are related settings but serve different tools; configuring one does not always configure the other.

Do not add aliases until repeated relative paths make the structure hard to read. If you add one, document it and verify both Vite and the type checker resolve it.

## 5. Dynamic imports

A dynamic import loads a module asynchronously:

~~~js
const module = await import('./reports.js');
module.showReport();
~~~

This can defer code until needed. In supported cases, the production build can create a separate chunk for the dynamically loaded module. Use it for meaningful boundaries such as a rarely used route or editor, not every small utility.

## Exercises

### Exercise 1: Export and import
Create a function in price.js and use it in main.js.

**Answer:** Export the function, for example export function withTax(price) { return price * 1.1; }, then import { withTax } from './price.js' and call it.

### Exercise 2: TypeScript build
Why can a TypeScript file be transformed but still contain a type error?

**Answer:** Vite's fast transformation removes type syntax; type checking is a separate compiler task unless the project explicitly runs it.

### Exercise 3: Dynamic import
What is one reasonable reason to use import('./admin.js')?

**Answer:** Load an infrequently used admin feature only when the user opens it, reducing initial code for other visitors.

## Challenges

### Challenge 1: Add a type check
Inspect the project's template and add or run the appropriate TypeScript no-emit check.

**Sample answer:** Use the configured TypeScript compiler command, such as tsc --noEmit, or the template's project-reference script. Keep it separate from build if Vite is only transforming files.

### Challenge 2: Build a lazy feature
Create a button that dynamically imports a module and calls an exported function when clicked.

**Sample answer:** In the click handler, await import('./details.js') and then call the module's exported renderDetails function. Handle errors and ensure the UI communicates loading or failure.

## Key takeaways
- ES modules create the import graph Vite serves and builds.
- Type annotations do not run in the browser.
- Run a real type checker separately when using TypeScript.
- Align Vite aliases with TypeScript/editor settings.
- Dynamic imports can create useful lazy-loading boundaries.

## References
- [Vite: Features and TypeScript](https://vite.dev/guide/features)
- [TypeScript: The Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [MDN: JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
- [MDN: Dynamic import](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import)
