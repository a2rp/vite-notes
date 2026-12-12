# 29. Accessibility, Security, and Content Security Policy

## Goals
- Understand which quality responsibilities belong to application code.
- Avoid leaking secrets into browser bundles.
- Recognize CSP requirements in Vite-powered pages.
- Include accessibility checks in the normal workflow.

## 1. Vite does not make UI accessible automatically

Vite serves and builds files. It does not decide whether a button has a label, whether keyboard focus is visible, or whether color contrast is sufficient.

Use semantic HTML, labels for inputs, descriptive link text, keyboard-operable controls, visible focus, and status messages for asynchronous actions. Test with keyboard only and inspect the page with accessibility tools. Framework components still need accessible markup.

## 2. Client-side security

Everything delivered to the browser can be inspected. Do not put private keys, database passwords, or signing secrets in frontend source or VITE_ environment variables. Use a server-side API to protect credentials and validate authorization.

Treat API responses and user content as untrusted. Avoid inserting untrusted strings through innerHTML. Use safe text APIs or a trusted sanitization strategy when rich HTML is a real requirement. Keep dependencies maintained and review unexpected install scripts.

## 3. Content Security Policy

A Content Security Policy restricts which scripts, styles, images, and connections the browser may load. Strict policies can interact with development tooling and generated build behavior. Configure CSP headers on the actual server or host, and consult Vite's current feature guide for any Vite-specific nonce requirements.

A nonce must be generated securely per response by the server and matched with the policy. Never use one fixed public nonce as if it were a secret. Test both dev and production because their script behavior differs.

## 4. Security headers and deployment

The web host or backend usually controls response headers such as CSP, HSTS, and frame restrictions. Vite does not replace that server configuration. Test the deployed response headers and inspect the browser console for blocked-resource reports.

Do not use a permissive policy such as allowing all scripts simply to silence an error. Identify which resource was blocked and add only required origins or nonce/hash rules.

## 5. Accessibility and security in review

For every feature:
- use semantic HTML and accessible names;
- test keyboard navigation and focus order;
- verify contrast and reduced-motion preferences;
- check that public variables contain no credentials;
- inspect network requests and error output;
- validate CSP on the real host.

## Exercises

### Exercise 1: Secret in client
Can a built bundle hide a VITE_PRIVATE_TOKEN from users?

**Answer:** No. Any value included in browser code can be inspected. Keep private tokens server-side.

### Exercise 2: Button label
A button displays only a magnifying-glass icon. What should it include?

**Answer:** An accessible name, such as an aria-label or visually hidden text describing the action.

### Exercise 3: CSP blocked script
What is a better first response than allowing every script source?

**Answer:** Identify the blocked source and allow only the required origin or use the server's nonce/hash strategy.

## Challenges

### Challenge 1: Keyboard audit
Navigate the app without a mouse. Record any unreachable controls, invisible focus, or unclear labels and fix them.

**Sample completion:** Every interactive control can be reached and used with the keyboard, focus is visible, and icon-only buttons have names.

### Challenge 2: Client-bundle secret scan
Search source and generated assets for an intentionally fake secret string. Explain how to prevent real secrets from entering the bundle.

**Answer:** Remove the secret from client variables and source; store it in server-side configuration, rotate any real exposed credential, and rebuild.

## Key takeaways
- Accessibility and secure application behavior are developer responsibilities.
- Browser bundles are public; VITE_ values are not secret.
- CSP is configured by the web server and must be tested on deployment.
- Avoid unsafe HTML insertion and overly broad security policies.
- Keyboard and security checks belong in review and release testing.

## References
- [Vite: Features - Content Security Policy](https://vite.dev/guide/features#content-security-policy-csp)
- [MDN: CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)
- [W3C: WAI Tutorials](https://www.w3.org/WAI/tutorials/)
- [OWASP: XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
