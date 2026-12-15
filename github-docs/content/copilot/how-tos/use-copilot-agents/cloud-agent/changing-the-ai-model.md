# Changing the AI model for GitHub Copilot cloud agent

> [!NOTE]
> For an overview of Copilot cloud agent, see [Copilot On GitHub](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github).

## Introduction

In supported entrypoints, you can select the model used by Copilot cloud agent.

You may find that different models perform better, or provide more useful responses, depending on the type of tasks you give Copilot.

> [!NOTE]
> Model selection for Copilot cloud agent is only supported when assigning an issue to Copilot on GitHub.com, when mentioning `@copilot` in a pull request comment on GitHub.com, when starting a task from the agents tab, agents panel, GitHub Mobile or the Raycast launcher, or from the Slack or Microsoft Teams integrations. Where a model picker is not available, Auto will be used automatically. See [Start Copilot Sessions](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions).

## Supported models

The following options are currently available:

* Auto 
* Claude Opus 5.5
* Claude Sonnet 5.5
* Claude Haiku 4.5
* Claude Haiku 5.5
* Gemini 3.8 Flash
* Gemini 4 Argon
* Gemini 4 Carbon
* Gemini 4 Hydrogen
* Gemini 4 Neon
* GPT-5.6 Luna
* GPT-5.6 Sol
* GPT-6 Astra
* GPT-6 Luna
* GPT-6 Sol
* GPT-6.1 Sol
* GPT-6.1 Terra
* GPT-6.2 Astra
* GPT-6.2 Sol
* GPT-6.3 Astra
* Grok 4.5
* Grok 4.6
* Grok 4.7
* MAI Code 1.1 Flash
* MAI Code 2
* MAI Code 2 Flash


> [!NOTE] 
> If you select **Auto**, auto model selection will select the best model based on the task. See [Auto Model Selection](https://docs.github.com/en/copilot/concepts/models/auto-model-selection).


## Reasoning level

Some models support configurable reasoning levels, which control how much time and effort the model spends reasoning before it responds. Higher reasoning levels can improve the quality of responses to complex tasks, but may take longer and use more AI credits.

If you select a model that supports configurable reasoning, a second dropdown menu appears so you can choose the reasoning level you want Copilot cloud agent to use for that task. For more information about which models support configurable reasoning, see [Supported Models](https://docs.github.com/en/copilot/reference/ai-models/supported-models#models-with-extended-capabilities).
