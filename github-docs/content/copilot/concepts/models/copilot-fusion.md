# About GitHub Copilot Fusion


> [!NOTE]
> Through December 31, 2026, users on paid Copilot plans receive a 30% discount on model costs when using Copilot Fusion.



## Overview

Copilot Fusion is an intelligent runtime model router and orchestrator. It chooses models and workflow patterns for your task, then returns a single response. For example, it can choose one model to draft a solution and a separate model for review.

You select Copilot Fusion in the model picker, but you aren't selecting a specific model. You're choosing a system that routes and orchestrates models at runtime. You don't need to switch models during a task or decide which model suits each step. For each request, Copilot Fusion selects the right workflow pattern and the models that run it.

Copilot Fusion also considers real-time system health and availability when choosing models. Routing occurs along natural cache boundaries and large changes in conversation complexity to avoid additional cache-related costs without quality improvements.

## How Copilot Fusion works

You choose the effort level for Copilot Fusion. Copilot Fusion evaluates each task and uses capability signals for reasoning, code generation, debugging, and tool use to select a workflow pattern based on your selected effort level.

Copilot Fusion draws on a mix of models: versatile models for straightforward work, and models with stronger reasoning for harder problems. Copilot Fusion sets each model's reasoning effort for its role in the workflow. This model-specific setting is separate from the Copilot Fusion effort level you select. The model pool changes as new models become available and as GitHub evaluates which models perform best.

While Copilot Fusion works, you can follow the progress of each step and the models being used. Intermediate drafts might be revised or discarded, so Copilot Fusion only shows you the final response.

Copilot Fusion doesn't have a context window of its own. Each model used during a turn operates within its own context limits. The context window shown for Copilot Fusion is a conservative value based on the smallest limits among the models it uses.

A turn starts when you send a prompt and ends when Copilot finishes its response. When the response is provided, you can hover over the effort level name below the response to see a list of models used.

### Workflow patterns

For each turn in a conversation, Copilot Fusion chooses a workflow pattern and the models that run it, based on the effort level you select. Choosing a workflow pattern adds minimal latency.

Depending on the task and your selected effort level, Copilot Fusion uses one of three workflow patterns:

| Workflow pattern | Description |
| --- | --- |
| Single | One model handles the turn. |
| Cascade | An efficient model drafts a response, and a read-only judge reviews the draft. The judge either accepts the draft or escalates the work to a stronger model, which revises the draft. |
| Critique | One model drafts a response. Models from a different model family than the drafting model review the draft independently and in parallel. The drafting model then revises its response based on their combined feedback. |

The effort level you select influences Copilot Fusion's choice of workflow pattern and models. Fusion Standard uses only the single pattern, while Fusion High and Fusion Max can also use cascade or critique. If you select Fusion Max, Copilot Fusion can use the most capable models at their highest reasoning effort.

When choosing a workflow pattern, Copilot Fusion evaluates your recent messages in the conversation, not only your latest prompt. Because the pattern is chosen for each turn, different turns in the same conversation can use different patterns. For example, if you select Fusion High or Fusion Max, a quick fix might use the single pattern, and a follow-up request to refactor code across several files might use the cascade or critique pattern.

Copilot Fusion uses the single pattern for most turns. It uses cascade or critique when a review is likely to improve the result, so a straightforward task doesn't wait or use AI credits for a review it doesn't need.

* The single workflow pattern behaves like a request to one model.
* Cascade and critique take longer because they include model calls for review.

### Prompt caching

Copilot Fusion keeps the main conversation on the same model whenever possible so that the model can reuse its cached context.

While Copilot Fusion works, you can follow the progress of each step and the model being used. The conversation timeline may display a preview response from a first pass. A preview isn't the final response and Copilot might revise or discard it.

To avoid unnecessary switches, judges and critics review the work without taking over the main conversation. For follow-up turns, Copilot Fusion prefers to keep the current main model and workflow pattern. It weighs the cost of switching against changes in the task, such as a quick fix becoming a refactor across several files.

When the main model's cache is reused across turns, input costs can be lower in longer conversations, while Copilot Fusion can still use other models for review or switch models when the task requires it.

## Copilot Fusion effort levels

Copilot Fusion has multiple effort levels to let you prioritize the quality, cost, and capability tradeoffs that the system prioritizes for each prompt.

| Effort level | Priority | Typical use |
| --- | --- | --- |
| **Fusion Standard** | Balances cost, quality, and latency. | Everyday work. Copilot Fusion selects one model for each task. |
| **Fusion High** | Balanced orchestration with moderate token savings. | Substantial, well-scoped coding tasks, such as fixing a complex bug or making a change across several files, when additional model calls may be worth the extra time and AI credits. |
| **Fusion Max** | Frontier capability while still considering token efficiency. | Tasks requiring the deepest possible reasoning and most thorough analysis. |
| **Fusion Fast** | Only used in scenarios that require fast models. | Not selectable by users. Only available in Visual Studio Code inline chat. |

> [!NOTE]
> * If Fusion Max is not available in your model picker, one or more of the models required for Fusion Max may be disabled. See [Configure Access To Ai Models](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-access-to-ai-models) and [Manage Availability Of Default Models](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-availability-of-default-models#configuring-models-available-for-copilot-fusion).
> * If you have installed either the MAI Code 1.1 Flash or {% data variables.copilot.qwen3.8-flash-next %} models locally, these are more likely to be used, where appropriate, on the Fusion Standard effort level. See [Selecting local models in Copilot Fusion](#selecting-local-models-in-copilot-fusion).

## Selecting local models in Copilot Fusion

> [!NOTE]
> This feature is in public preview and is subject to change.


If you use Windows on a computer with the required specifications, you can download and install the MAI Code 1.1 Flash model from within Copilot CLI, the Copilot app, or Visual Studio Code. See [Add Llm Models](https://docs.github.com/en/copilot/how-tos/github-copilot-app/add-llm-models#installing-a-local-model-from-the-model-picker), [Add Llm Models](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-llm-models#installing-a-local-model-from-the-model-picker), and [AI language models in VS Code](https://code.visualstudio.com/docs/agent-customization/language-models#_use-on-device-models).


Once this model is installed locally, Copilot Fusion can choose to use it when appropriate, but only from the Fusion Standard effort level.

Similarly, in Copilot CLI, if you install {% data variables.copilot.qwen3.8-flash-next %} locally, (using a model provider such as Ollama), and Copilot identifies it as "qwen3.8-flash-next-local", then Copilot Fusion, from the Fusion Standard effort level, can also use this local model. This is supported across Windows, macOS, and Linux.

While this is in public preview, you must enable experimental features to use it:

* **In the Copilot app**: Turn on **Local model auto routing** in the "Experimental" section of the app's settings.
* **In Copilot CLI**: Start the CLI with the `--experimental` option, or use `/experimental on` in an interactive session to enable experimental features for the current and future sessions.

As an alternative to Copilot Fusion, you can configure a custom agent to use a specific local model, and then, in your prompt, instruct Copilot to use that custom agent for the task, or for a specific part of the task. See [Create Custom Agents For CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli#delegating-focused-tasks-to-a-specific-model).

### Extend local coding with custom agents and skills

Explore the [Local Coding plugin in Awesome Copilot](https://github.com/github/awesome-copilot/tree/main/plugins/local-coding) to enable additional on-device coding scenarios through custom agents and skills.

## Policies and availability

Copilot Fusion is generally available in:

* Visual Studio Code
* Visual Studio
* Copilot CLI
* GitHub Copilot app
* JetBrains IDEs
* Copilot in the cloud on GitHub.com
* GitHub Mobile

### Copilot Fusion effort level availability by Copilot plan

{% rowheaders %}

| Effort level | Copilot Free | Copilot Student | Copilot Pro | Copilot Pro+ | Copilot Max | Copilot Business | Copilot Enterprise |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Fusion Standard | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} |
| Fusion High | {% octicon "x" aria-label="Not included" %} | {% octicon "x" aria-label="Not included" %} | {% octicon "x" aria-label="Not included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} |
| Fusion Max | {% octicon "x" aria-label="Not included" %} | {% octicon "x" aria-label="Not included" %} | {% octicon "x" aria-label="Not included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} |
| Fusion Fast | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} | {% octicon "check" aria-label="Included" %} |

{% endrowheaders %}

### Policies

When you use Copilot Fusion, it chooses from a defined list of supported models. See [Supported Models](https://docs.github.com/en/copilot/reference/ai-models/supported-models#supported-ai-models-for-copilot-auto-model-selection-and-copilot-fusion). The models available to you depend on your policies and subscription type, and may change over time.

Copilot Fusion, **won't** include these models:
* Models not available in your plan.
* Models excluded by administrator policies. See [Configure Access To Ai Models](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-access-to-ai-models) and [Manage Availability Of Default Models](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-availability-of-default-models#configuring-models-available-for-copilot-fusion).
* Models excluded by policies restricting Copilot to data-resident or FedRAMP-compliant models.
* Models excluded by policies restricting [Evaluation models](/copilot/reference/ai-models/supported-models#evaluation-models).

Copilot Fusion may use specific locally hosted models with the Fusion Standard effort level. See [Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion#selecting-local-models-in-copilot-fusion).

If none of the models Copilot Fusion uses are available to you, Copilot Fusion doesn't appear in the model picker.

## Billing for Copilot Fusion


> [!NOTE]
> Through December 31, 2026, users on paid Copilot plans receive a 30% discount on model costs when using Copilot Fusion.



When you use Copilot Fusion, you're billed for each model it uses, at that model's standard rate. There's no separate charge for Copilot Fusion. Because Fusion High and Fusion Max can use more than one model for a task, a task may consume more AI credits than it would with Fusion Standard. For per-model rates, see [Models And Pricing](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing).

Copilot Fusion keeps your main conversation on the same model whenever possible, so the conversation continues to benefit from cached tokens. Models that assist, such as a reviewer, receive only the context they need.

## Copilot Fusion limitations

* Copilot Fusion works separately from subagents and doesn't start them.
* If Copilot Fusion discards a draft, changes that the draft already made in your workspace, such as file edits, aren't undone automatically. Review changes before you commit them.
* The workflow patterns and model pool used may change over time.

## Further reading

* [Choose A Model](https://docs.github.com/en/copilot/how-tos/github-copilot-app/choose-a-model)
* [Choose A Model](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/choose-a-model)
