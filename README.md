# MiraclePlus • Startup idea explorer

A founder enters a domain, background and interests. The prototype asks a language model to propose ideas and discuss market fit, timing, cost and co-founder needs.

## How it works

Open [the copilot component](src/MiraclePlusCopilot.js) and follow `generateIdeas` into `callOpenAI`. The prompt requests an HTML table in the user’s language. [The React entry](src/index.js) mounts the form.

Use fictional founder details for local inspection. A useful manual check is whether each proposed idea explains why the founder could execute it and which claims need evidence. The legacy client-side model integration should stay disabled with real credentials.

## Local setup

```sh
npm ci && npm start
```

## What you can inspect

The source implements prompt-based idea generation. This checkout does not establish retrieval from an internal document collection or the accuracy of market estimates.

Local verification covered syntax in 4 JavaScript or TypeScript files. The command above is a setup path. A complete application build remains unverified.
