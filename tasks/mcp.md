# Inside Claude and ChatGPT: 3 marketing agent tasks

The same agent through the official Sprites MCP server, with the same approvals.

Give each prompt to the agent you are testing, word for word. Then compare what comes back with the expected output and the notes under it. Back to the [full benchmark](../README.md).

## Ask Sprites from Claude

Task slug: `mcp-analyze` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#mcp-analyze))

Prompt:

```text
In Claude: “Ask Sprites how my Google Ads did last month.”
```

Expected output: Answer with the numbers

What a good answer includes. Sprites does this on the task: Sprites reads the account and answers inside Claude, with the numbers, without you opening another tab.

Capabilities it exercises:

- The official Sprites MCP server for Claude, ChatGPT and Grok
- Reads Google Ads performance and search terms

## Approve changes in ChatGPT

Task slug: `mcp-approve` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#mcp-approve))

Prompt:

```text
In ChatGPT: “Pause every Meta ad set with no conversions this month.”
```

Expected output: Approval card

What a good answer includes. Sprites does this on the task: Sprites finds them and renders the same approval card as the Sprites app, right in the chat. Nothing changes until you approve.

Capabilities it exercises:

- The official Sprites MCP server for Claude, ChatGPT and Grok
- Reads Meta campaigns, ad sets and ads
- Budgets, pauses and re-enables on every ad platform
- Every change staged as an approval card

## Schedule work from chat

Task slug: `mcp-autopilot` ([see it on the Marketing Arena page](https://www.sprites.ai/marketing-arena#mcp-autopilot))

Prompt:

```text
In Claude: “Every Monday, check my ads and flag anything off.”
```

Expected output: Running autopilot

What a good answer includes. Sprites does this on the task: Sprites turns the sentence into an autopilot that runs on the accounts every week and follows your playbook.

Capabilities it exercises:

- The official Sprites MCP server for Claude, ChatGPT and Grok
- Scheduled autopilots that check the accounts and act
- A written growth playbook the agents work from
