# 14. Server Options, Proxy, and HTTPS

## Goals
- Configure a predictable local server.
- Route API calls to a local backend.
- Understand host binding, CORS, and HTTPS in development.
- Avoid exposing a local development service accidentally.

## 1. Common server configuration

The server option configures the development server. A minimal example:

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

Use strictPort when another tool depends on a fixed port. Use open when automatically launching a browser is helpful. Keep defaults when they already work.

## 2. Host binding

By default, local development is intended for access from the same machine. Setting host to a network interface or all interfaces may allow phones or teammates to reach it, depending on firewall and network rules.

Before using a network host:
- make sure the network is trusted;
- do not put private data in the demo;
- understand firewall rules;
- avoid exposing the development server to the public internet.

A development server is not a hardened production web server. Host binding changes reachability; it does not add authentication.

## 3. Proxy an API

A common local setup has Vite on one port and an API on another:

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

Frontend code can request /api/items. Vite forwards that request to the backend. Configure rewrite only if the backend expects a different path. Verify the proxy path and target with the browser Network panel and backend logs.

This proxy is for the dev server. Production routing must be configured in the production host, reverse proxy, or backend.

## 4. CORS and origin

Browsers enforce origin rules. A dev proxy can make the browser send same-origin requests to Vite while Vite forwards them server-side. This often avoids local CORS setup. It does not make an insecure backend secure and should not be used to hide authorization mistakes.

Avoid setting broad CORS access simply to make a local error disappear. Determine which origin needs access and configure the backend deliberately for production.

## 5. HTTPS and certificates

Some browser APIs require a secure context. Localhost is treated specially by browsers, but testing an HTTPS-only integration may require an HTTPS dev server and a trusted local certificate. Do not disable browser certificate checks as a normal fix.

Use an established local certificate tool and follow Vite's current HTTPS options. Keep private certificate keys out of Git. CI and production should use their own secure certificate setup.

## Exercises

### Exercise 1: Strict port
When is strictPort useful?

**Answer:** When scripts, a callback URL, or another local service depends on one exact port and silently selecting a different port would break the workflow.

### Exercise 2: Proxy scope
Does server.proxy configure the deployed production server?

**Answer:** No. It configures Vite's development server. Production routing must be set up separately.

### Exercise 3: Host risk
What does listening on all interfaces change?

**Answer:** It can make the server reachable from other devices or network interfaces. It does not add access control.

## Challenges

### Challenge 1: Proxy a backend
Configure /api to forward to a local backend. Make one request and check both the browser Network panel and backend log.

**Sample answer:** Vite forwards the request to the configured target. The browser sees a request to its own dev origin; the backend log confirms receipt.

### Challenge 2: Share with a phone
Plan how to preview a page on a phone on the same trusted Wi-Fi without making the project publicly accessible.

**Sample answer:** Bind the dev server to a reachable local interface, use the computer's LAN address, check the firewall, and stop the server when done. Avoid public networks and sensitive data.

## Key takeaways
- Configure server settings only when the project needs them.
- A proxy can simplify local API requests but does not configure production.
- Host binding affects who can reach the server.
- CORS is a browser policy and should be configured intentionally.
- HTTPS testing requires appropriate certificates; do not ignore certificate errors.

## References
- [Vite: Server Options](https://vite.dev/config/server-options)
- [MDN: CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
- [MDN: Secure contexts](https://developer.mozilla.org/en-US/docs/Web/Security/Secure_Contexts)
- [OWASP: Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
