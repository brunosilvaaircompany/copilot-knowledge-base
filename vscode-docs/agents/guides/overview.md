# Agent tutorials and guides

Find a tutorial or guide for the task you want to complete with agents in {% data variables.product.prodname_vscode_shortname %}. Learn with a sample project or apply a workflow to your own codebase.

## Choose where to start

New to AI coding? Start by exploring your own code without changing it, or use a sample project to practice making and reviewing changes.

<div class="card-grid">
    <a class="card" href="/docs/agents/guides/explore-a-codebase">
        <i class="codicon codicon-search" aria-hidden="true"></i>
        <div>
            <p><strong>Explore your own code</strong></p>
            <p>Ask about a behavior in your repository and verify the explanation without changing files.</p>
        </div>
    </a>
    <a class="card" href="/docs/agents/quickstart">
        <i class="codicon codicon-hubot" aria-hidden="true"></i>
        <div>
            <p><strong>Complete your first agent task</strong></p>
            <p>Build and validate a small web app in a sample project with no runtime or build tools required.</p>
        </div>
    </a>
    <a class="card" href="/docs/agents/agents-tutorial">
        <i class="codicon codicon-mortar-board" aria-hidden="true"></i>
        <div>
            <p><strong>Build, refine, and commit an app</strong></p>
            <p>Build a portfolio page across the {% data variables.copilot.agents_window %} and {% data variables.copilot.chat_view %}, then commit your changes.</p>
        </div>
    </a>
</div>

* **Already use AI coding tools:** Follow the [experienced-agent fast track](#experienced-agent-fast-track) to bring your workflow to your own repository.
* **Have a specific question or workflow snag:** Jump to [common questions and scenarios](#common-questions-and-scenarios) for direct answers and recovery steps.
* **Need a quick single-function edit:** Try a [focused edit with inline chat](../../chat/inline-chat.md#try-a-focused-edit) without starting an agent task.
* **Want a prompt to adapt:** Browse the [prompt examples](prompt-examples.md) for common coding tasks.
* **Not sure which AI feature to use:** Check the [AI features cheat sheet](../reference/ai-features-cheat-sheet.md#choose-a-feature) to match a task to its feature and first action.
* **New to {% data variables.product.prodname_vscode_shortname %}:** First [install the editor and open a workspace](https://code.visualstudio.com/docs/getstarted/overview).

Each guide below lists the project, agent harness, and interface it uses. Follow the steps in the specified harness and interface, because available tools and customization formats can differ even with the same model.

## Work on a project

| Guide | What you'll do | Setup |
|---|---|---|
| [Explore a codebase](explore-a-codebase.md) | Trace a behavior without editing files and verify explanations against source references. | Your repository, {% data variables.product.prodname_copilot_short %} in the {% data variables.copilot.chat_view %}. |
| [Work with AI in a large codebase](work-with-large-codebases.md) | Prepare project context, verify the setup, then scope, implement, and validate a focused change. | Your repository, {% data variables.product.prodname_copilot_short %} in the {% data variables.copilot.chat_view %}. |
| [Debug and fix a bug](fix-a-bug-with-agents.md) | Capture runtime evidence, inspect live state with the debugger or runtime tools, add a failing regression test, and verify a minimal fix. | Your repository with a reproducible bug or failure, {% data variables.product.prodname_copilot_short %} in the {% data variables.copilot.chat_view %}. |
| [Add a feature](add-a-feature.md) | Plan a feature with `/plan`, implement and approve tool calls, and review diffs and tests in your own project. | Your repository with working tests, {% data variables.product.prodname_copilot_short %} in the {% data variables.copilot.chat_view %}. |
| [Refactor safely](refactor-safely.md) | Plan a multi-file refactor with `/plan`, close regression test gaps, and verify callers, checks, and diffs while preserving behavior. | Your repository with working tests, {% data variables.product.prodname_copilot_short %} in the {% data variables.copilot.chat_view %}. |
| [Review a pull request](review-pull-request.md) | Inspect a pull request diff, address review comments or failing CI checks in an isolated worktree, verify fixes, and sync the branch. | Your {% data variables.product.prodname_github %}-backed repository, {% data variables.product.prodname_copilot_short %} in the {% data variables.copilot.agents_window %}. |
| [Work with Jupyter notebooks](notebooks-with-ai.md) | Create or edit a notebook, run cells, and review results. | Your data, the Jupyter extension, and a notebook kernel. |

If the change is already written, [review uncommitted changes with AI](https://code.visualstudio.com/docs/sourcecontrol/staging-commits#review-code-changes-with-ai) before you commit.

## Test and validate

| Guide | What you'll do | Setup |
|---|---|---|
| [Add tests to existing code](test-code-with-ai.md) | Generate and verify tests for existing behavior. | Your repository, {% data variables.product.prodname_copilot_short %} in the {% data variables.copilot.chat_view %}. |
| [Practice test-driven development](test-driven-development-guide.md) | Build new behavior test-first with a red-green-refactor loop. | Your repository with working tests, {% data variables.product.prodname_copilot_short %} in the {% data variables.copilot.chat_view %}. |
| [Validate a web app with browser tools](browser-agent-testing-guide.md) | Test interactive web UI flows using browser tools. | Sample web app (no build step), {% data variables.product.prodname_copilot_short %} in the {% data variables.copilot.chat_view %}. |

To reproduce a defect with a regression test, see [Debug and fix a bug](fix-a-bug-with-agents.md).

## Customize and coordinate agents

| Guide | What you'll do | Setup |
|---|---|---|
| [Adapt agents to your project](customize-copilot-guide.md) | Add project instructions for a convention the agent keeps missing, then compare the result on the same task. | Your repository. Works with {% data variables.product.prodname_copilot_short %}, {% data variables.product.prodname_anthropic_claude_short %}, or {% data variables.product.prodname_openai_codex_short %}. |
| [Set up a context engineering workflow](context-engineering-guide.md) | Combine custom instructions, Agent Skills, and planning and TDD custom agents for repeatable feature delivery. | Your repository, {% data variables.product.prodname_copilot_short %} in the {% data variables.copilot.chat_view %} or {% data variables.copilot.agents_window %}. |
| [Work on tasks in parallel](parallel-agent-tasks.md) | Choose the right interface and isolation for parallel work in one repository or across multiple projects. Complete one agent task first. | One or more Git repositories with tests, {% data variables.product.prodname_copilot_short %} in the {% data variables.copilot.agents_window %} or {% data variables.copilot.chat_view %}. |
| [Continue a cloud session in your terminal](../cloud-continuity-tutorial.md) `feature(cloud-sessions)` | Explore a repository in the cloud, then continue the same session in your terminal. | Your private repository, cloud session access, and {% data variables.copilot.copilot_cli_short %}. |

## Improve results and recover

| Guide | What you'll do | Setup |
|---|---|---|
| [Choose a model for your task](choose-a-model.md) | Get a starting recommendation for coding, debugging, or planning, then decide when an individual model or a comparison is worthwhile. | {% data variables.product.prodname_copilot_short %} in the {% data variables.copilot.chat_view %} or {% data variables.copilot.agents_window %}. |
| [Get an agent back on track](get-agent-back-on-track.md) | Decide whether to steer a request, recover unwanted changes, or reset conversation context. | Any workspace, {% data variables.product.prodname_copilot_short %} in the {% data variables.copilot.chat_view %} or {% data variables.copilot.agents_window %}. |
| [Reduce AI credit usage](optimize-usage.md) | Compare model costs and results, focus context, and scope tools to reduce unnecessary usage. | Any workspace, {% data variables.product.prodname_copilot_short %} in the {% data variables.copilot.chat_view %} or {% data variables.copilot.agents_window %}. |

## Common questions and scenarios

Use this table to jump straight to answers for common AI workflow questions and recurring snags:

| Question or scenario | Where to start |
|---|---|
| **The agent keeps ignoring my custom instructions.** | [Check customization diagnostics](../agent-troubleshooting/troubleshooting.md#check-customization-diagnostics) to verify discovery and activation, and review [model-driven versus deterministic behavior](../concepts/customization.md#model-driven-vs-deterministic-behavior) to move hard requirements to hooks or linters. |
| **I'm not sure whether to use instructions, skills, custom agents, hooks, or MCP.** | Use the [customization decision table](../../agent-customization/overview.md#choose-how-to-customize) or compare [customization building blocks](../concepts/customization.md#customization-building-blocks) to pick the smallest option that fits. |
| **The agent produced almost-right code or edited too many files.** | [Watch for almost-right changes](../best-practices.md#watch-for-almost-right-changes), [review and revert agent changes](../run/review-code-edits.md#choose-your-review-approach), or [choose a recovery action](get-agent-back-on-track.md#choose-a-recovery-action) to steer a running turn or restore a checkpoint. |
| **I'm working in a large repository or monorepo.** | Follow [Work with AI in a large codebase](work-with-large-codebases.md) to trace a bounded behavior, preserve useful project guidance, and validate changes across dependencies. |
| **Responses get worse in long chats, or context feels stale.** | [Keep sessions focused](../best-practices.md#keep-sessions-focused) to manage context pressure, or [reset conversation context](get-agent-back-on-track.md#reset-conversation-context) when earlier decisions or corrections conflict. |
| **I'm running low on AI credits or hitting rate limits.** | Follow [Reduce AI credit usage](optimize-usage.md) to trim context and compare model costs. Check [rate-limit guidance](../agent-troubleshooting/faq.md#my-request-is-rate-limited) if requests are blocked while monthly credits remain. |
| **I need safe defaults before running agents on a sensitive repository.** | Review the [recommended security baseline](../run/security.md#recommended-security-baseline) and confirm Workspace Trust, permissions, and sandboxing before running commands. |
| **I'm not sure whether to use an agent, inline chat, or inline suggestions.** | Compare interaction modes in [pick the right tool for the task](../best-practices.md#pick-the-right-tool-for-the-task) or the [AI features cheat sheet](../reference/ai-features-cheat-sheet.md#choose-a-feature). |
| **Which model should I choose for my task?** | Start with **Fusion Standard** when offered, or **Auto** if that's what your picker shows. Follow [Choose a model for your task](choose-a-model.md#choose-for-your-task-and-priorities) for task-specific recommendations. |
| **How do I compare models on the same task?** | Use [Compare models side by side](../run/compare-models.md) in the {% data variables.copilot.agents_window %} to run the same prompt with multiple candidates and review their results. |
| **Should I use the {% data variables.copilot.chat_view %} or {% data variables.copilot.agents_window %}, and where should the agent run?** | Use the [parallel-workflow decision table](parallel-agent-tasks.md#choose-your-parallel-workflow) to choose an interface and file isolation, and compare [execution environments](../concepts/agent-harnesses.md#relate-execution-environments-and-code-isolation) to decide where tools run. |
| **My MCP server or tool isn't available, or the agent doesn't call it.** | [Troubleshoot MCP servers](../agent-troubleshooting/troubleshooting.md#troubleshoot-mcp-servers) to check status and logs. If the tool is available, [check why it isn't being invoked](../agent-troubleshooting/chat-debug-view.md#an-mcp-tool-is-not-being-invoked). |

## Experienced-agent fast track

If you already use AI coding tools but are new to {% data variables.product.prodname_vscode_shortname %}, bring your workflow to your own repository without completing the sample tutorials:

1. [Open your repository as a workspace](https://code.visualstudio.com/docs/getstarted/overview#open-your-code).

1. Connect your existing account by following the [setup for your agent harness](../run/agent-harnesses.md#requirements-and-setup), or [connect a model with your own API key](../../agent-customization/model-providers.md#bring-your-own-language-model-key).

1. Choose your starting surface: open the [{% data variables.copilot.agents_window %}](../run/agents-window.md) if you are bringing an existing {% data variables.product.prodname_anthropic_claude_short %} or {% data variables.product.prodname_openai_codex_short %} workflow (such as Claude Code) or want to coordinate tasks across multiple projects. Use the [{% data variables.copilot.chat_view %}](../run/chat-view.md) when you want to work beside your editor, tests, and debugger in a single workspace.

1. Open the [Agent Customizations editor](../../agent-customization/overview.md#agent-customizations-editor) (**Chat: Open Customizations**) to inspect which project instructions, skills, hooks, and MCP servers your selected harness discovers.

Use this mapping when bringing conventions and integrations from another AI coding tool:

| Existing workflow piece | Equivalent in {% data variables.product.prodname_vscode_shortname %} |
|---|---|
| Project rules and instructions (`AGENTS.md`, `CLAUDE.md`, `.claude/rules`, or `.github/copilot-instructions.md`) | [Custom instructions](../../agent-customization/custom-instructions.md). Check [supported formats and locations](../reference/custom-instructions-reference.md#supported-formats-and-locations) for your selected harness. |
| Reusable prompts and multi-step slash commands | [Agent skills](../../agent-customization/agent-skills.md) or packaged bundles from a [customization marketplace](../../agent-customization/overview.md#discover-and-install-existing-customizations-preview). |
| External tools and service integrations | [MCP servers](../../agent-customization/mcp-servers.md) or managed [{% data variables.product.prodname_copilot_short %} connectors](../../agent-customization/copilot-connectors.md) `feature(copilot-connectors)`. |
| Event-driven formatters, checks, and scripts | [Agent hooks](../../agent-customization/hooks.md). Verify [cross-harness compatibility](../../agent-customization/overview.md#reuse-customizations-across-harnesses) when reusing files across harnesses. |

Start with a bounded task: [explore the codebase](explore-a-codebase.md) or [add a feature](add-a-feature.md). Check the guide's harness and interface requirements, and [review and validate edits](../run/review-code-edits.md) before you integrate them.

## Background and help

* [How agents work](../concepts/agents.md): understand the agent loop and the role of models, context, and tools.

* [Best practices for using AI](../best-practices.md): scope tasks, provide relevant context, and verify results.

* [Troubleshoot AI features](../agent-troubleshooting/troubleshooting.md): diagnose setup, sign-in, connection, and other technical issues.
