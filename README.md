# MiraclePlus · What makes an idea fit its founder?

The most useful question I took from this 2023 venture copilot experiment was how to separate a founder's real advantage from a plausible story about a market. The public React prototype turns a founder brief into ideas, a proposed team and comparative scores.

[The prompt](src/MiraclePlusCopilot.js#L99-L127) asks for scores out of 100 on feasibility, product-market fit, people-mission fit and market potential. A table makes two proposals easy to compare. It can also give a guess about demand the same visual weight as a fact from a résumé.

## Read one suggestion critically

Suppose a former school librarian wants to organize shared reading lists and can interview three schools this month. This is a fictional brief.

| Possible conclusion | What supports it? | What would test it? |
|---|---|---|
| The founder understands library workflows. | Prior role in the brief | Walk through a recent list update. |
| Teachers duplicate work. | A hypothesis | Ask each school to show where it keeps the list. |
| Schools would pay for automation. | No evidence in the brief | Identify who owns the budget and what they buy today. |

A firm-specific fundraising assistant was the broader ambition. This version passes a prompt to the model. It has no documented retrieval path from an internal knowledge base or calibration for the scores.

<details>
<summary>Trace the founder brief locally</summary>

```sh
npm ci && npm start
```

[The entry point](src/index.js) mounts [the copilot](src/MiraclePlusCopilot.js). Follow `generateIdeas` into `callOpenAI` to inspect how the founder's domain, interests and résumé become a request for HTML in the user's language. Use fictional details only. Keep the legacy browser integration disconnected from real credentials.

</details>
