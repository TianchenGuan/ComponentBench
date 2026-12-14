# Steelman Labs: Dexter-1 0.8B + gpt-6.2-sol

Steelman Labs results on ComponentBench Full v1 and Core v2. 

We developed a setup that consists of an LLM that prompts a smaller pointer model, Dexter-1 0.8B, that perceives the screen as video and performs mouse actions. This allows to decouple reasoning from execution and in our experience achieves impressive results.

This setup is unusual compared to other entries in the leaderboard. For example, we have a client constantly streaming screen captures to the model server, so the definition of a step gets fuzzy. We propose the strictest reading of the results for the leaderboard. 

The planner LLM in our agent gets a condensed DOM representation, so we are submitting those results to the browser use category.

We ran each set once with one trial per task.

| Set | Model | Interface | Worst reading for us | Best reading for us |
|---|---|---|---:|---:|
| Full v1, 2910 tasks | Dexter-1 0.8B + gpt-6.2-sol | Steelman Labs | 98.8% | 99.1% |
| Core v2, 912 tasks | Dexter-1 0.8B + gpt-6.1-sol + gpt-6.1-terra | Steelman Labs | 89.4% | 90.2% |

In the worst reading, every press, scroll and other page action performed by the manipulator counts as a step, and a task passes only when the page shows its success banner before the 21st step. 

In the best reading, each LLM action counts as one step, and a task passes when the banner appeared before the run stopped, as the browser-use runner's final check does.

On tasks passed in the worst reading, Full takes 3.2 steps on average and 6.5 s at the median, and Core takes 7.0 steps and 14.0 s. 

Time runs from the first paint of the task page to the page's "Task completed" log.

Files:

- `../dexter-1-0.8b-gpt-6.2-sol-steelman-labs-v1.json`: Full v1, one row per task.
- `../dexter-1-0.8b-gpt-6.1-sol-gpt-6.1-terra-steelman-labs-v2.json`: Core v2, one row per task.
- `rollout/`: one sample run with its video, what each model saw, and the model's replies.

## Method

The Steelman Labs agent consists of a planner (gpt-6.2 sol) and a pointer (Dexter-1 0.8B). 

Each planner call gets the task, a screenshot and a text listing of the page's DOM with element ids. The batch: instructions for the pointer, key presses, typing.

The pointer is [Dexter-1 0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B), our open-weights vision-language-action model. It sees only the screen, with no DOM, and moves the mouse from a short instruction such as `Right-click the "Report Q4" file card`.

Actions start as soon as they stream in. Each time one ends, the language model checks the result and keeps, changes or stops the rest of the batch while it plays on. This is the same batched, asynchronous loop as the Dexter MCP in [Steelman-Labs/dexter](https://github.com/Steelman-Labs/dexter).

The Core run used a slightly older and more complex setup with two language models. `gpt-6.1-sol` planned and `gpt-6.1-terra` acted, both at high reasoning effort, with the same Dexter-1.

## Differences from the evaluation protocol

- The browser was headful Chrome on a Kernel cloud machine with a 1280x720 screen. Chrome's tab strip and address bar took part of it, so the page area was 1280x633.
- The runs used the live site at `www.interfacegym.com`. All task ids and goal texts match `data/tasks_v1` and `data/tasks_v2`.
- Kernel's proxy was on.
- The agent got the goal text only, with the task page already open. It was not told about the success banner.
- A pass needed both the banner and the page's "Task completed: <task id>" log. 
- In 11 Full passes, the agent reloaded its task page during the run. Each reload counts as a step.
- In some runs we had a crash or other failure. Those runs were repeated once: 217 in Full and 46 in Core.
- Each run had a 600 s limit, with no limit per step. The longest Full run took 229 s.

None of those make results incomparable or benefit us.

## Contact

For more info (traces, recordings, prompts or code) please write to boris@steelmanlabs.com, or see [steelmanlabs.com](https://steelmanlabs.com).
