The command-line interface (CLI) for GitHub Copilot allows you to use Copilot directly from your terminal. For more information, see [Copilot CLI](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli).

## Prerequisite

Install Copilot CLI. See [Install Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli).

## Using Copilot CLI

1. In your terminal, navigate to a folder that contains code you want to work with.
1. Enter `copilot` to start Copilot CLI.

   Copilot will ask you to confirm that you trust the files in this folder.

   > [!IMPORTANT]
   > During this GitHub Copilot CLI session, Copilot may attempt to read, modify, and execute files in and below this folder. You should only proceed if you trust the files in this location. For more information about trusted directories, see [Copilot CLI](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli#trusted-directories).

1. Choose one of the options:

   **1. Yes**:

   Copilot can work with the files in this location for this session only.

   **2. Yes, and remember this folder for future sessions**:

   You trust the files in this folder for this and future sessions. You won't be asked again when you start Copilot CLI from this folder. Only choose this option if you are sure that it will always be safe for Copilot to work with files in this location.

   **3. No (Esc)**:

   End your Copilot CLI session.

1. If you are not currently logged in to GitHub, you'll be prompted to use the `/login` slash command. Enter this command and follow the on-screen instructions to authenticate.
1. Enter a prompt in the CLI.

   This can be a simple chat question, or a request for Copilot to perform a specific task, such as fixing a bug, adding a feature to an existing application, or creating a new application.

   As an alternative to typing, you can speak your prompt. See [Voice Input](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/voice-input).

   For some examples of prompts, see [Copilot CLI](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli).

1. Review any permission prompts that Copilot displays. Tools that modify or execute files—for example, `touch`, `chmod`, `node`, or `sed`
—can require approval, depending on your existing permissions and permission mode.

   Choose one of the options:

   **1. Yes**:

   Allow Copilot to use this tool. The next time Copilot wants to use this tool, it will ask you to approve it again.

   **2. Allow the tool for this location or session**:

   The wording and scope depend on the request. An option that says "don't ask again" in this repository or directory saves the approval for that location, including future sessions. An option that says "for the rest of the running session" applies only to the current session.

   Saving an approval is useful for many tools—such as `chmod`—as it avoids you having to approve similar commands repeatedly. However, be aware of the security implications of this option. For example, saving an approval for the command `rm` would allow Copilot to delete any file in the current directory or its subdirectories without asking for your approval.

   **3. No, and tell Copilot what to do differently (Esc)**:

   Copilot will not run the command. Instead, it ends the current operation and awaits your next prompt. You can tell Copilot to continue the task but using a different approach.

   For example, if you ask Copilot to create a bash script but you do not want to use the script Copilot suggests, you can stop the current operation and enter a new prompt, such as: `Continue the previous task but include usage instructions in the script`.

   When you reject a tool permission request, you can also give Copilot inline feedback about the rejection so it can adapt its approach without stopping entirely.

## Tips

Optimize your experience with Copilot CLI with the following tips.

### Stop a currently running operation

If you enter a prompt and then decide you want to stop Copilot from completing the task while it is still "Thinking," press <kbd>Esc</kbd> twice within half a second.

### Use plan mode

Plan mode lets you collaborate with Copilot on an implementation plan before any code is written. Press <kbd>Shift</kbd>+<kbd>Tab</kbd> to cycle in and out of plan mode.

### Include a specific file in your prompt

To add a specific file to your prompt, use `@` followed by the relative path to the file. For example: `Explain @config/ci/ci-required-checks.yml` or `Fix the bug in @src/app.js`. This adds the contents of the file to your prompt as context for Copilot.

When you start typing a file path, the matching paths are displayed below the prompt box. Use the arrow keys to select a path and press <kbd>Tab</kbd> to complete the path in your prompt.

### Attach images and PDFs

You can attach images and PDFs to your prompts when using a model that supports image input.

Copilot supports the following file types:

* JPEG (`.jpg`, `.jpeg`)
* PNG (`.png`)
* GIF (`.gif`)
* WEBP (`.webp`)
* PDF (`.pdf`)
* HEIC (`.heic`)
* HEIF (`.heif`)


Image and PDF attachments are available on all Copilot plans and are enabled by default, with no policy required to turn the feature on or off.


You can attach a file in the following ways during an interactive session:

* Reference the file in your prompt using `@` followed by the path to the file.
* Drag and drop a file into the interactive session.
* Copy an image to your clipboard, then paste it as an attachment.

### Work with files in a different location

To complete a task, Copilot may need to work with files that are outside the current working directory. If a prompt you have entered in an interactive session requires Copilot to modify a file outside the current location, it will ask you to approve access to the file's directory.

You can also add a trusted directory manually at any time by using the slash command:

```shell
/add-dir /path/to/directory
```

If all of the files you want to work with are in a different location, you can switch the current working directory without starting a new Copilot CLI session by using either the `/cwd` or `/cd` slash commands:

```shell
/cwd /path/to/directory
```

### Run shell commands

You can prepend your input with `!` to directly run shell commands, without making a call to the model.

```shell
!git clone https://github.com/github/copilot-cli
```

### Schedule prompts to run later

You can schedule prompts to run in the future using the `/every` and `/after` slash commands. The `/every` command schedules a prompt to run repeatedly, while the `/after` command schedules a one-shot prompt to run once after a specified delay. For example:

```shell
/every 1h Run frontend tests and report any failures
```

For more information, see [Schedule Prompts](https://docs.github.com/en/copilot/how-tos/copilot-cli/automate-copilot-cli/schedule-prompts).

### Resume an interactive session

You can use the `--resume` command-line option or the `/resume` slash command to select and resume an interactive CLI session, allowing you to pick up right where you left off, with the saved context. You can kick off a Copilot cloud agent session on GitHub, and then use GitHub Copilot CLI to bring that session to your local environment.

> [!TIP]
> To quickly resume your most recent local session, preferring one from the current repository or directory, enter this in your terminal:
>
> ```shell
> copilot --continue
> ```

### Use custom instructions

You can enhance Copilot’s performance, by adding custom instructions to the repository you are working in. Custom instructions are natural language descriptions saved in Markdown files in the repository. They are automatically included in prompts you enter while working in that repository. This helps Copilot to better understand the context of your project and how to respond to your prompts.

Copilot CLI supports:

* Repository-wide instructions in the `.github/copilot-instructions.md` file.
* Path-specific instructions files: `.github/instructions/**/*.instructions.md`.
* Agent files such as `AGENTS.md`.

For more information, see [Add Custom Instructions](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions).

### Use custom agents

A custom agent is a specialized version of Copilot. Custom agents help Copilot handle unique workflows, particular coding conventions, and specialist use cases.

Copilot CLI includes a default group of custom agents for common tasks:

<table>
  <thead>
    <tr>
      <th style="width:20%">Agent</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Explore</td>
      <td>Performs quick codebase analysis, allowing you to ask questions about your code without adding to your main context.</td>
    </tr>
    <tr>
      <td>Task</td>
      <td>Executes commands such as tests and builds, providing brief summaries on success and full output on failure.</td>
    </tr>
    <tr>
      <td>General purpose</td>
      <td>Handles complex, multi-step tasks that require the full toolset and high-quality reasoning, running in a separate context to keep your main conversation clearly focused.</td>
    </tr>
    <tr>
      <td>Code review</td>
      <td>Reviews changes with a focus on surfacing only genuine issues, minimizing noise.</td>
    </tr>
    <tr>
      <td>Research</td>
      <td>Performs deep research across your codebase, relevant repositories, and the web, producing a detailed report with citations.</td>
    </tr>
    <tr>
      <td>Rubber duck</td>
      <td>Acts as a constructive critic to provide feedback on some non-trivial tasks. Used automatically by Copilot CLI.</td>
    </tr>
  </tbody>
</table>

The AI model being used by the CLI can choose to delegate a task to a subsidiary subagent process, that operates using a custom agent with specific expertise, if it judges that this would result in the work being completed more effectively. The model may equally choose to handle the work directly in the main agent.

Some built-in custom agents, such as the rubber duck agent, are consulted automatically by Copilot on your behalf rather than invoked by you directly. You won't see them as separate options when you run `/agent`, but you may see Copilot mention them as it works through a task.

You can define your own custom agents using Markdown files, called agent profiles, that specify what expertise the agent should have, what tools it can use, and any specific instructions for how it should respond.

You can define custom agents at the user, repository, or organization/enterprise level:

| Type | Location | Scope |
| --- | --- | --- |
| User-level custom agent | local `~/.copilot/agents` directory | All projects |
| Repository-level custom agent | `.github/agents` directory in your local and remote repositories | Current project |
| Organization and Enterprise-level custom agent | `/agents` directory in the `.github-private` repository in an organization or enterprise | All projects under your organization and enterprise account |

In the case of naming conflicts, a system-level agent overrides a repository-level agent, and the repository-level agent would override an organization-level agent.

Custom agents can be used in three ways:

* Using the slash command in the CLI's interactive interface to select from the list of available custom agents:

  ```shell
  /agent
  ```

* Calling out to custom agent directly in a prompt:

  ```shell
  Use the refactoring agent to refactor this code block
  ```

  Copilot will automatically infer the agent you want to use.

* Specifying the custom agent you want to use with the command-line option. For example:

  ```shell
  copilot --agent=refactor-agent --prompt "Refactor this code block"
  ```

For more information, see [Create Custom Agents](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/create-custom-agents).

### Use skills

You can create skills to enhance the ability of Copilot to perform specialized tasks with instructions, scripts, and resources.

For more information, see [Add Skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills).

### Use hooks

You can use hooks to extend and customize the behavior of Copilot CLI. Hooks allow you to run custom shell commands automatically at key points during a CLI session.

For more information, see [Use Hooks](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/use-hooks).

### Add an MCP server

Copilot CLI comes with the GitHub MCP server already configured. This MCP server allows you to interact with resources on GitHub.com—for example, allowing you to merge pull requests from the CLI.

To extend the functionality available to you in Copilot CLI, you can add more MCP servers.

To add a remote HTTP server directly from your terminal without starting an interactive session, use:

```shell copy
copilot mcp add --transport http SERVER-NAME URL
```

For example:

```shell copy
copilot mcp add --transport http sentry https://mcp.sentry.dev/mcp
```

For local servers and additional options, see [Add MCP Servers](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers#using-the-copilot-mcp-add-subcommand).

Alternatively, add a server from an interactive session:

1. Use the following slash command:

   ```shell
   /mcp add
   ```

1. Fill in the details for the MCP server you want to add, using the <kbd>Tab</kbd> key to move between fields.
1. Press <kbd>Ctrl</kbd>+<kbd>S</kbd> to save the details.

Details of your configured MCP servers are stored in the `mcp-config.json` file, which is located, by default, in the `~/.copilot` directory. This location can be changed by setting the `COPILOT_HOME` environment variable. For information about the JSON structure of a server definition, see [Configure MCP Servers](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/configure-mcp-servers#writing-a-json-configuration-for-mcp-servers).

### Context management

Copilot CLI provides several slash commands to help you monitor and manage your context window:

* `/usage`: Lets you view your session statistics, including:
  * The amount of GitHub AI Credits used in the current session
  * The session duration
  * The total lines of code edited
  * A breakdown of token usage per model

* `/context`: Provides a visual overview of your current token usage
* `/compact`: Manually compresses your conversation history to free up context space

GitHub Copilot CLI automatically starts compressing your history in the background when your conversation approaches 80% of the token limit. This starting point is dynamic: when static context—your system messages and tool definitions—already uses a large share of the limit (roughly 75% or more), Copilot waits until usage is closer to 90% before compacting, because compressing the conversation reclaims less space in that situation. If usage reaches approximately 95% before background compaction has finished, the CLI waits for it to complete before continuing.

### Enable assisted permissions

Assisted permissions reduces approval prompts without granting blanket permissions. A large language model assesses eligible permission requests and automatically approves those it judges to be safe. Existing permissions and enterprise rules still apply, and requests that still need your approval are put to you. To turn it on during an interactive session, enter `/permissions assisted`. For more information, see [Allowing Safe Commands](https://docs.github.com/en/copilot/concepts/customizations/allowing-safe-commands).

> [!NOTE]
> To grant broad permissions without a model safety review, use the `--allow-all` or `--yolo` command line options (or the `/permissions allow-all` or `/yolo` slash commands within an interactive session). These options can allow destructive commands to run without individual approval, so only use them in a sandboxed or otherwise isolated environment. Deny rules and enterprise restrictions still apply.

### Use sandboxing

You can use sandboxing to restrict what Copilot can access. Local sandboxing does not run the CLI itself in a sandbox; instead, the commands and tools that Copilot CLI runs on your behalf are restricted, limiting their access to your filesystem, network, and system capabilities. To enable local sandboxing, enter `/sandbox enable` inside a session.

Alternatively, you can run the entire Copilot CLI session in a cloud sandbox. To start a Copilot CLI session in a cloud sandbox, run `copilot --cloud`. For more information, see [About Cloud Sandboxes](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes).

### Toggle model thinking visibility

Press <kbd>Ctrl</kbd>+<kbd>T</kbd> to show or hide the model's thoughts as it works on a task. This expands/collapses text in the model output in the conversation in your interactive session. This setting persists across sessions, allowing you to observe how Copilot works through complex problems.

### Configure settings

You can view and change your Copilot CLI settings using the `/settings` slash command.

* Run `/settings` in a local session to open the configuration dashboard. Select an area from the sidebar, or press <kbd>/</kbd> while the sidebar has focus to search settings, areas, and local resources. In a settings list, press <kbd>Ctrl</kbd>+<kbd>R</kbd> to remove the selected setting's saved value from the current scope.
* Run `/settings KEY VALUE` to change a setting directly in the CLI's prompt box. `KEY` is the name of the setting and `VALUE` is the value you want to set.
* Run `/settings show KEY` to display a setting's current value as text, without opening the editor.

For scripts outside an interactive session, use `copilot config`. See [CLI Command Reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference#using-copilot-config).

Most settings changes take effect immediately, without needing to restart Copilot CLI.

For more information, see [Change Settings](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/change-settings). For the full list of available settings, see [CLI Config Dir Reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference#configuration-file-settings).

## Find out more

For a complete list of the command line options and slash commands that you can use with Copilot CLI, do one of the following:

* Enter `?` in the prompt box in an interactive session.
* Enter `copilot help` in your terminal.

For additional information, use one of the following `copilot help` subcommands in your terminal:

* **Configuration settings**:

  `copilot help config`

* **Environment variables** that affect Copilot CLI:

  `copilot help environment`

* **Available logging levels**:

  `copilot help logging`

* **Permissions** for allowing or denying tool use:

  `copilot help permissions`

## Feedback

If you have any feedback about GitHub Copilot CLI, please let us know by using the `/feedback` slash command in an interactive session and choosing one of the options. You can complete a private feedback survey, submit a bug report, or suggest a new feature.


## Next steps

Copilot CLI can operate as a conversational assistant, answering questions and helping you write code interactively. Beyond chat, Copilot CLI supports a range of agentic modes that allow you to delegate tasks with greater autonomy.

You can work with agents in Copilot CLI to support a full task lifecycle, from delegating work to reviewing results:

* **Delegate tasks autonomously**: Run Copilot CLI in autopilot mode to complete multi-step tasks without requiring approval at each step. See [Delegate Tasks To Cca](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/delegate-tasks-to-cca).
* **Invoke custom agents**: Invoke specialized agents tailored to specific tasks, such as code review, documentation, or security audits. See [Invoke Custom Agents](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/invoke-custom-agents).
* **Steer agents**: Guide and refine agent behavior during task execution to keep work on track. See [Steer Agents](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/steer-agents).
* **Request a code review**: Use Copilot CLI to get an AI-powered review of your code changes. See [Agentic Code Review](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/agentic-code-review).

## Further reading

* [CLI Best Practices](https://docs.github.com/en/copilot/how-tos/copilot-cli/cli-best-practices)
* [CLI Command Reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference)
* [CLI Config Dir Reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference)
* [Acp Server](https://docs.github.com/en/copilot/reference/copilot-cli-reference/acp-server)
