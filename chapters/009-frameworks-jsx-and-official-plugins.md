# 9. Frameworks, JSX, and Official Plugins

## Goals
- Understand how a framework is connected to Vite.
- Choose a framework starter without confusing it with Vite itself.
- Recognize the role of framework plugins and HMR.
- Know where framework-specific behavior is documented.

## 1. Framework versus build tool

React, Vue, and Svelte provide ways to create user interfaces. Vite provides the development and build workflow around those files. A framework template adds a framework runtime, a Vite plugin when needed, example components, and scripts.

Choose the framework that fits your application and team. Then choose a compatible Vite starter or add the framework's official integration. Vite itself does not decide component syntax, state management, routing, or application architecture.

## 2. Framework plugins

Plugins teach Vite how to process file types and provide integration features such as fast refresh or component HMR. Official plugins are maintained alongside their framework ecosystems and often offer the best default compatibility.

A React Vite configuration may look like this:

~~~js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()]
});
~~~

The exact plugin depends on the framework and desired features. Vue, Svelte, and other ecosystems have their own integrations. Read both Vite's plugin documentation and the framework plugin documentation.

## 3. JSX and TypeScript JSX

JSX is syntax that compiles to JavaScript calls understood by a UI runtime. The framework plugin configures the transform and refresh behavior. Do not assume that installing Vite alone makes every JSX dialect work.

Example JSX component:

~~~jsx
export function Greeting({ name }) {
  return <h1>Hello, {name}</h1>;
}
~~~

A TypeScript JSX file often uses a .tsx extension. TypeScript configuration must match the chosen framework and JSX runtime. Vite transforms the file, while type checking remains a separate check as covered in Chapter 006.

## 4. HMR differences

Framework plugins can implement component-aware updates. React fast refresh and Vue component HMR have framework-specific rules. If state is not preserved for an edit, the plugin may reload the page to keep the running app consistent.

Keep HMR errors visible in the terminal and browser. A plugin compatibility issue may appear as an update failure even when the component code looks valid. Confirm plugin versions and framework versions are compatible.

## 5. Add only the integrations you need

A framework project may also use routing, testing, styling, or state libraries. These are separate choices. Add one tool at a time, follow its current setup instructions, and make sure the development server, production build, and tests still pass.

For example, a router is application-level routing; Vite's multi-page configuration is build-time HTML entry selection. They solve different problems. A single-page application can have many client-side routes while still building from one HTML entry.

## Exercises

### Exercise 1: Assign responsibilities
Which tool provides component UI APIs, and which serves modules and builds assets?

**Answer:** The framework provides component UI APIs; Vite serves and builds the project.

### Exercise 2: Why a plugin?
Why can a React Vite project need @vitejs/plugin-react?

**Answer:** The plugin configures React-specific transformation and development refresh integration for Vite.

### Exercise 3: Route types
Does adding a client-side router automatically create a separate HTML build entry for each route?

**Answer:** No. Client-side routing changes views within the application. Multi-page build entries are a separate Vite configuration.

## Challenges

### Challenge 1: Inspect a template
Create a framework project and find its framework dependency, Vite plugin, entry file, and component file.

**Sample answer:** In a React template, package.json lists react and react-dom plus the Vite React plugin; index.html loads a main entry; that entry renders a root component.

### Challenge 2: Plan a framework change
A team wants to switch from one framework to another. List the categories to audit.

**Answer:** Components and syntax, runtime dependencies, official Vite plugin, entry code, router/state/testing integrations, TypeScript settings, and production build behavior.

## Key takeaways
- Vite and UI frameworks have different responsibilities.
- Framework plugins add syntax transforms and development integration.
- Follow the official plugin documentation for compatibility and configuration.
- Client-side routes are different from multiple HTML build inputs.
- Verify dev, build, type-check, and test flows after adding integrations.

## References
- [Vite: Plugins Guide](https://vite.dev/guide/using-plugins)
- [Vite: Features](https://vite.dev/guide/features)
- [React: Start a New React Project](https://react.dev/learn/start-a-new-react-project)
- [Vue: Tooling Guide](https://vuejs.org/guide/scaling-up/tooling.html)
- [Svelte: Tooling](https://svelte.dev/docs/svelte/overview)
