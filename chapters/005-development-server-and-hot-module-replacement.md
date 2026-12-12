# 5. Development Server and Hot Module Replacement

## Goals
- Understand what the development server serves.
- Explain how HMR differs from a full page reload.
- Configure the host, port, and backend proxy safely.
- Troubleshoot a server that starts but does not update the browser.

## 1. What the dev server does

Run the project script, commonly npm run dev. Vite serves the project over HTTP and processes source modules as the browser requests them. The terminal prints the local address, often on port 5173. Open that exact URL.

This is a development workflow, not a production deployment. The server can transform modules, serve source files, connect to the browser for updates, and provide helpful error overlays. Production output is created separately by the build command.

## 2. Hot Module Replacement

When a supported module changes, Vite can send an update to the browser over a websocket. A framework plugin may apply the changed component while preserving useful page state. Plain modules can also accept HMR updates through the plugin API.

If Vite cannot safely replace a module, it may trigger a full page reload. A reload is not necessarily an error: it is the safe fallback when an update cannot be applied without stale dependencies.

HMR is a development convenience. Always verify behavior after a clean reload, and test the production build because HMR does not exist for deployed users.

## 3. Server options

Common server settings live under the server option in vite.config.js. Exact option types can change, so consult the reference for your installed version.

~~~js
import { defineConfig } from 'vite';

export default defineConfig({
  server: {
    port: 5173,
    strictPort: true,
    open: true
  }
});
~~~

With strictPort true, Vite exits if the requested port is occupied instead of silently choosing another port. This can help scripts that expect a fixed port. For everyday work, allowing Vite to choose another port is often more convenient.

The host option controls which network interfaces the server listens on. Binding beyond localhost can make a development project reachable to other devices. Do this only on a network you trust and avoid exposing a dev server publicly.

## 4. Proxying an API during development

A frontend may call a backend running on another local port. A dev proxy can forward a path prefix:

~~~js
export default {
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:3000',
        changeOrigin: true
      }
    }
  }
};
~~~

Then browser code can request /api/products from the Vite origin. The proxy avoids configuring browser CORS for that local development request. It does not create a production proxy; configure the real hosting or backend environment separately.

Keep the target pointed to a trusted development service. Do not treat the proxy as an authorization or security boundary.

## 5. Browser and terminal debugging

When a module fails:
1. Read the Vite terminal output.
2. Check the browser console for syntax or runtime errors.
3. Inspect the Network panel for a missing or incorrectly served path.
4. Confirm that the file is imported and the path casing matches.
5. Restart the server after changing configuration or environment files.

If the app connects but HMR does not work, check whether a VPN, proxy, container, or remote development environment blocks websocket traffic. A page reload can confirm whether the code itself works.

## Exercises

### Exercise 1: Port conflict
Vite says port 5173 is busy and starts on 5174. What should you do?

**Answer:** Open the printed 5174 URL, or deliberately configure another port. The message means another process already owns 5173.

### Exercise 2: HMR or production?
Does HMR update a visitor's deployed website?

**Answer:** No. HMR is for the development server. Production visitors receive built files.

### Exercise 3: API path
A dev proxy maps /api to localhost:3000. What URL should the browser code request to use that proxy?

**Answer:** Request a path beginning with /api, such as /api/products, from the Vite page's origin.

## Challenges

### Challenge 1: Test a strict port
Set a fixed port with strictPort enabled. Start another process on that port and record how Vite responds.

**Sample answer:** Vite reports the port is unavailable and exits instead of choosing a different port. Turn off the competing process and restart it.

### Challenge 2: Diagnose missing HMR
The initial page loads but saves do not update it. List three checks.

**Answer:** Check terminal and browser console errors; verify the changed file is imported; inspect websocket/network behavior and whether a remote proxy blocks HMR.

## Key takeaways
- The dev server serves source for local development; build output is a separate artifact.
- HMR updates compatible modules and may fall back to a full reload.
- Use a proxy to simplify local API routing, not as a production security feature.
- Exposing the server to a network increases reachability; choose host settings carefully.
- Restart after changing config and inspect both browser and terminal errors.

## References
- [Vite: Server Options](https://vite.dev/config/server-options)
- [Vite: HMR API](https://vite.dev/guide/api-hmr)
- [MDN: HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [MDN: WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
