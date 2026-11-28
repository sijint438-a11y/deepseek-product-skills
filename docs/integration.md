# Integration guide

## Clients with Agent Skills support

Each skill follows the [Agent Skills format](https://agentskills.io/specification). Its directory matches the `name` in `SKILL.md`. The short `description` helps the client decide when to load the full instructions. The skills do not request preauthorized tools.

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/skills.md) documents project discovery paths including `.dsh/skills/` and `.agents/skills/`. Copy the individual skill folder directly into a supported path. An extra enclosing directory can prevent discovery.

Select the skill explicitly first and check which version the host loaded. If two installed skills share a name, choose one. Test automatic selection separately. Installation paths, invocation syntax, routing, and context handling vary by client.

## Custom API agents

1. Read the names and descriptions of the skills you installed.
2. When the user selects a skill or its description matches the task, read the body of its `SKILL.md` and include it in the model's task context.
3. Use the host's existing tools, permissions, and execution loop. For evaluations, record the hash of the skill file actually loaded.

For a minimal integration, your application can choose one skill directly. This lets you try its instructions before implementing automatic selection. The [client implementation guide](https://agentskills.io/client-implementation/adding-skills-support) describes discovery and loading in more detail.

A DeepSeek API request alone cannot read local skill files. The host supplies access to files, a runtime, or a browser as needed. If a tool is unavailable, report which behavior remains unverified. For example, reviewing a UI's source does not establish that someone completed the interaction in a browser.

## Model configuration for the 1017 pilot

On October 25, 2026, the [DeepSeek update log](https://api-docs.deepseek.com/updates/) mapped `deepseek-flash` to **DeepSeek-V4.1-Flash-1017**. This alias can change. Check your provider's model ID when reproducing the evaluation.

Record the requested model ID, model reported in the response, provider, date, thinking settings, host version, tools, and retry budget. If you can only establish the snapshot from the provider's dated documentation, say so. A returned alias alone cannot confirm a particular set of weights.

Keep thinking and tool settings identical in both conditions. For multi-turn tool calls, follow the provider's [Thinking Mode protocol](https://api-docs.deepseek.com/guides/thinking_mode/) in the host integration. Use your existing credential manager. Installing these Markdown skills does not make paid requests or change your global model or network configuration.

## Compatibility evidence

| Integration | Evidence |
| --- | --- |
| DeepSeek Harness 0.2.1-rc.3 | On October 25, 2026, the host explicitly loaded `build-product` during a paired CSV repair task. Both conditions passed all eight independent checks. Automatic selection was not tested. |
| Other Agent Skills clients | The files use the common format. End-to-end behavior remains untested. |
| Custom API agent | An application can inject a selected skill directly. This integration has not been tested end to end. |

Report file-format validation, successful loading, task acceptance, and measured improvements separately.
