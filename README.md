# AgentFlowDesk Landing Page

This repository contains only the static public landing page for [AgentFlowDesk](https://agentflowdesk.com/).

It is intentionally separate from the product, infrastructure, customer data, and internal operations.

## Local preview

Run the following from the repository root:

```sh
python3 -m http.server 4321
```

Then open `http://localhost:4321`.

## Third-party code

`vendor/three/` holds the unmodified minified ES module build of [Three.js](https://threejs.org/) 0.185.1 (MIT, see `vendor/three/LICENSE`). The hero background loads it lazily on larger screens; the page works without it.
