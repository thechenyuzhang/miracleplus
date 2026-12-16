# MiraclePlus · Startup idea explorer

A founder enters a domain, background and interests. The prototype asks a language model to propose ideas and discuss market fit, timing, cost and co-founder needs.

## Try a deliberately constrained founder brief

Imagine a former school librarian who wants to build a tool for teachers, has one month and can interview three schools. A plausible first idea is a shared reading-list organizer. The questions below turn that suggestion into something a founder could investigate.

| Lens | Question for a reviewer |
|---|---|
| Founder fit | Which part of the workflow can the librarian observe directly? |
| Demand | Which teacher currently keeps a duplicate list, and why? |
| Timing | What would change before the next school term? |
| Cost | Can one school try a manual version before a product is built? |
| Team | What skill is missing for that first test? |

This is an illustrative review exercise. The product idea and interview plan were written for the example.

## Implementation

Open [the copilot component](src/MiraclePlusCopilot.js) and follow `generateIdeas` into `callOpenAI`. The prompt requests an HTML table in the user’s language. [The React entry](src/index.js) mounts the form.

Use fictional founder details for local inspection. A useful manual check is whether each proposed idea explains why the founder could execute it and which claims need evidence. The legacy client-side model integration should stay disabled with real credentials.

## Run locally

```sh
npm ci && npm start
```

## Prototype scope

The source implements prompt-based idea generation. This checkout does not establish retrieval from an internal document collection or the accuracy of market estimates.

## What would make a suggestion useful?

Run the same brief with a different time constraint. An idea that still assumes months of work after the budget drops to a week has ignored an important fact. Preserve the original brief next to the output and label unsupported market claims as hypotheses to test.
