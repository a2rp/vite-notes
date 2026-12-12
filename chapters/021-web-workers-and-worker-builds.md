# 21. Web Workers and Worker Builds

## Goals
- Explain when a Web Worker is useful.
- Create a module worker from a Vite source file.
- Communicate with a worker using messages.
- Handle worker lifecycle and build output safely.

## 1. Why use a worker?

A Web Worker runs JavaScript away from the main browser thread. It is useful for CPU-heavy work such as parsing a large file or calculating a complex result. It cannot directly manipulate the page DOM; the main thread owns the UI and exchanges messages with the worker.

Workers do not automatically make an algorithm faster. Startup, message copying, and synchronization have costs. Move work to a worker when it is large enough to block interaction.

## 2. Create a worker

A standard module worker can be created relative to the current module:

~~~js
const worker = new Worker(
  new URL('./search-worker.js', import.meta.url),
  { type: 'module' }
);

worker.postMessage({ query: 'vite' });

worker.addEventListener('message', (event) => {
  console.log('Worker result:', event.data);
});
~~~

The worker file can receive and answer messages:

~~~js
self.addEventListener('message', (event) => {
  const { query } = event.data;
  self.postMessage({ query, length: query.length });
});
~~~

The URL pattern lets Vite discover the worker file and process it for the build. Check the current worker guide for other import styles and supported options.

## 3. Message design

Messages should be structured-cloneable values such as objects, arrays, strings, and numbers. Large binary data can sometimes be transferred instead of copied. Define a clear message shape and validate it at the boundary.

Include request IDs if several jobs can be in flight at once. Handle worker errors and provide a fallback or user-facing message when a worker fails to start.

## 4. Lifecycle and cleanup

A worker uses resources until terminated. Terminate it when its task is complete or the owning page/component is disposed:

~~~js
worker.terminate();
~~~

For reusable workers, keep one instance and send multiple jobs. Avoid creating a new worker for every tiny calculation.

## 5. Security and limitations

Workers have separate global scopes and restricted access compared with the window. They should not receive secrets just because they run in another thread; worker code and its messages remain part of the client application. Validate data and keep private credentials on the server.

## Exercises

### Exercise 1: DOM access
Can a worker call document.querySelector to update the page?

**Answer:** No. A normal Web Worker does not have direct access to the page DOM; send a message to the main thread.

### Exercise 2: Message
What API sends a message from the main thread to a worker?

**Answer:** worker.postMessage(value).

### Exercise 3: Cleanup
Why call terminate?

**Answer:** To stop the worker and release resources when it is no longer needed.

## Challenges

### Challenge 1: Offload a calculation
Move a CPU-heavy loop into a worker and display the result on the page. Keep the page responsive while the calculation runs.

**Sample completion:** The main thread posts input; worker computes and posts a result; UI updates in the main-thread message handler.

### Challenge 2: Handle a failed worker
Add an error handler that informs the user and offers a non-worker fallback.

**Sample answer:** Listen for the worker error event, show a clear status, then run a smaller calculation on the main thread or ask the user to retry.

## Key takeaways
- Workers move CPU work off the UI thread but add message and lifecycle costs.
- Module workers can be discovered and bundled by Vite.
- Workers communicate through messages and cannot directly update the DOM.
- Terminate workers when finished and handle errors.
- Worker code is still client code; it is not a secure place for secrets.

## References
- [Vite: Web Workers](https://vite.dev/guide/features#web-workers)
- [MDN: Using Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers)
- [MDN: Worker](https://developer.mozilla.org/en-US/docs/Web/API/Worker)
