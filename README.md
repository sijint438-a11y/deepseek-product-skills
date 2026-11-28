# DeepSeek Product Skills

Three portable skills help an agent turn a product idea into a working feature and check whether people can use it. Install the skills you need. The agent chooses the implementation, tools, and order of work within its existing permissions.

| Skill | When to use it | Example request |
| --- | --- | --- |
| [shape-product](skills/shape-product/SKILL.md) | The idea is clear enough to discuss, but decisions about the first version are still open. | “Help me decide what the first useful version of this booking tool should do.” |
| [build-product](skills/build-product/SKILL.md) | You know the outcome and want the agent to implement the whole workflow. | “Implement the import flow we agreed on in this repository.” |
| [verify-product](skills/verify-product/SKILL.md) | You need evidence that the feature meets its acceptance criteria. | “Check whether a user can complete this flow and tell me what you actually verified.” |

## Installation

Copy the **entire folder** for each skill you want, including its `LICENSE.txt`, into a skill directory your client supports. For a client that reads project skills from `.agents/skills/`, the layout for one skill is:

```text
your-project/
  .agents/skills/
    build-product/
      SKILL.md
      LICENSE.txt
```

Open the client's skill list, select the skill, and check that the client loaded its instructions. Then give it your task. Each skill works independently, with no required sequence, question count, framework, worktree, or subagent setup. Automatic selection depends on the client. If you build your own API agent, have your application read the selected skill and include it in the task context. See the [integration guide](docs/integration.md).

## Evaluation

Version 0.1.0 is a preview. On October 25, 2026, we ran one paired CSV importer repair task in DeepSeek Harness 0.2.1-rc.3, targeting DeepSeek-V4.1-Flash-1017.

| Condition | Independent checks passed | Elapsed time |
| --- | --- | --- |
| No skill loaded | 8 of 8 | About 120 seconds |
| `build-product` loaded | 8 of 8 | About 150 seconds |

Both runs met the same acceptance criteria. This trial showed no quality improvement. Other clients have yet to be tested end to end.

To evaluate a skill on your own work, repeat the same task with and without it. Keep the model, tools, and budget fixed. Record the host and model versions, the skill actually loaded, acceptance results, critical errors, time spent on human corrections, and total elapsed time. Track loading failures separately so you can tell whether the instructions reached the model. Keep raw traces and credentials private.

## Contributing

Include the failure you observed and a comparison showing how your change addresses it. Check previously successful cases for regressions. Test a client and version before claiming support, and try a proposed workflow on real tasks before adding it to the default instructions.

## Credits and license

This independent community project adapts ideas from [mattpocock/skills](https://github.com/mattpocock/skills). It is unaffiliated with DeepSeek and Matt Pocock. See the [attribution notes](NOTICE.md) for the source revision and changes. The [MIT license](LICENSE) and original notices are included with each installable skill.
