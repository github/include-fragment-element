---
'@github/include-fragment-element': major
---

Sanitize fetched HTML with DOMPurify when no CSP Trusted Types policy has processed it. This removes scripts and inline event handlers, and also nested `<include-fragment>` and other custom elements, iframes and `target` attributes.
