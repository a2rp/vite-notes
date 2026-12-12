# 22. Server-Side Rendering Fundamentals

## Goals
- Explain server-side rendering and hydration.
- Separate browser-only and server-only code.
- Understand Vite's development and production SSR workflows.
- Recognize when an established framework is a better choice than custom SSR.

## 1. What SSR means

In server-side rendering, a server creates HTML for a request. The browser can display that HTML before client JavaScript finishes loading. The client application may then hydrate the page by attaching event handlers and state to the existing markup.

SSR differs from a static client-only app, where the browser downloads an HTML shell and renders most UI with JavaScript. SSR can improve initial content delivery and search or sharing behavior, but introduces server runtime, caching, data-loading, and security concerns.

## 2. Universal code

Code imported by both server and browser must avoid assuming that window, document, or localStorage exists at module evaluation time. Put browser-only work in browser lifecycle code and server-only work behind server boundaries.

~~~js
export function getDisplayName(user) {
  return user?.name ?? 'Guest';
}
~~~

A pure function like this can run on both sides. A function that reads document.title cannot run in a server process without a browser DOM.

Never serialize private server data into HTML or a client payload. Any rendered response or client bundle can be inspected.

## 3. Vite's SSR role

Vite provides SSR development and build capabilities, but a complete SSR application still needs a server runtime and request handling. A framework may provide routing, data loading, rendering, and deployment adapters on top of Vite.

The development server can transform modules for SSR loading. Production typically creates a client build and a separate server build, then a server imports the generated server entry and serves the client assets. Consult the SSR guide for the exact current workflow.

## 4. Hydration and mismatch

The server-rendered HTML and client-rendered output should agree. If a component renders different text on server and client because of time, randomness, locale, or browser-only data, hydration can report a mismatch.

Use deterministic initial data and pass required state from server to client safely. Avoid rendering secrets or unsanitized user input. Treat server HTML generation as a security-sensitive boundary.

## 5. SSR versus static generation

Static generation creates HTML ahead of time for known pages. SSR creates HTML when requests arrive. Some frameworks support both. Choose based on data freshness, personalization, traffic, hosting, and operational complexity.

A content site may be a good static-generation fit; a personalized dashboard may need a server request after authentication. Do not add SSR just because the tool supports it.

## Exercises

### Exercise 1: Browser globals
Why can reading window.location at the top level of a module fail during SSR?

**Answer:** The server runtime may not define window. Keep the access in browser-only code or pass the needed value explicitly.

### Exercise 2: Hydration
What is hydration?

**Answer:** The client attaches interactive behavior to HTML that was already rendered by the server.

### Exercise 3: Secret safety
Can a private API key be included in serialized SSR HTML?

**Answer:** No. The HTML is delivered to the client and can be inspected.

## Challenges

### Challenge 1: Make a function universal
Write a display helper that takes a user object and returns a fallback name without reading browser globals.

**Sample answer:** Return user?.name ?? 'Guest'. Pass the data to the helper rather than reading local storage inside it.

### Challenge 2: Choose rendering
A public documentation page changes weekly and should load quickly. Compare static generation and per-request SSR.

**Sample answer:** Static generation may fit because content changes infrequently and can be rebuilt on updates. SSR may fit if content must be personalized or always reflect request-time data.

## Key takeaways
- SSR renders HTML on a server; hydration makes it interactive in the browser.
- Shared modules must not assume browser globals exist.
- Vite supports SSR building blocks, but an app also needs a server/runtime strategy.
- Keep private data out of client payloads and HTML.
- Rendering strategy is a product and operations choice.

## References
- [Vite: Server-Side Rendering](https://vite.dev/guide/ssr)
- [React: Hydration](https://react.dev/reference/react-dom/client/hydrateRoot)
- [MDN: Web Workers and Window differences](https://developer.mozilla.org/en-US/docs/Web/API/Window)
