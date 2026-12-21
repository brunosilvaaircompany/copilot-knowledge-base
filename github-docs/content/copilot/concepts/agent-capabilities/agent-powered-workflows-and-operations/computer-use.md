# About computer use in GitHub Copilot

> [!NOTE]
> Computer use is in public preview and subject to change.


## About computer use

Copilot can interact with desktop applications on your behalf by reading accessible application content and visual context, clicking controls, entering and editing text, pressing keys, scrolling, dragging, and navigating workflows across applications.

Computer use is available in GitHub Copilot CLI and the GitHub Copilot app on macOS, Windows, and Linux. It is not available on Linux distributions that use musl, such as Alpine Linux. 

Computer use is also available in cloud sessions. See [Computer use in cloud sessions](#computer-use-in-cloud-sessions) later in this article.

In local sessions, Copilot interacts with applications in the background where possible, so you can continue working in other applications.

Computer use expands the tasks Copilot can help automate, including workflows in legacy and GUI-only software that do not provide an API, command-line interface, or MCP integration.

Computer use can help you complete tasks such as:

* Reviewing and summarizing information in a legacy desktop application.
* Updating content in a presentation.
* Entering or updating information in GUI-only software.
* Moving information between applications as part of a multi-step workflow.

> [!TIP]
> Computer use is designed for tasks that require interaction with a visual interface. If an API, MCP server, terminal command, filesystem tool, or dedicated browser tool can complete the task directly, that tool typically provides more structured information and predictable results.

Browser use is a separate capability for browser-based tasks. See [Browser Use](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/browser-use).

## Capabilities

When enabled, computer use allows Copilot to:

* Read accessible application content and visual context through your operating system's accessibility tree or screenshots when visual context is needed.
* Click controls.
* Enter and edit text.
* Press keys, scroll, and drag items.
* Navigate workflows across applications.

The agent selects these tools as it works through your prompt. You can review tool activity in the session.

## Computer use in cloud sessions

In a cloud session, Copilot uses computer use in its cloud sandbox instead of on your computer. The cloud sandbox is an isolated Linux environment hosted by GitHub that includes a desktop and a preinstalled web browser. Because computer use runs in the sandbox, it interacts with applications in the sandbox, not with applications or files on your computer.

In the sandbox, Copilot can run, test, and debug applications and complete workflows in the browser, without you setting them up on your machine. Computer use works across Copilot surfaces that support cloud sessions, including the GitHub Copilot app, Visual Studio Code, the GitHub website, and GitHub Mobile.

In cloud sessions, computer use is turned on by default. If your enterprise has disabled computer use, it is also unavailable in cloud sessions. You may still see the Cloud Computer's desktop in the GitHub Copilot app, but Copilot can't use computer use.

In the GitHub Copilot app, you can watch Copilot use the sandbox's desktop and take control when you want to step in. See [Computer Use](https://docs.github.com/en/copilot/how-tos/github-copilot-app/computer-use#using-computer-use-in-cloud-sessions).

For more information about cloud sandboxes, see [About Cloud Sandboxes](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes).

## Controlling access for computer use

In local sessions, computer use is disabled by default. You must enable it before an agent can use its tools. In cloud sessions, computer use is turned on by default.

In local sessions, computer use follows the tool permission settings for the Copilot surface where your session is running. These settings determine whether Copilot asks for approval before controlling a desktop application. You can change the tool permission settings for each surface. If prompted to approve access to an application, you can grant access for the current session, save the approval for future sessions, or deny access.

If you choose **Always allow** for a specific application, Copilot stores the decision locally. The decision applies to both GitHub Copilot CLI and the GitHub Copilot app on the same computer. In the app, you can review the list of always allowed applications and remove individual approvals. Removing an application deletes its saved approval for future sessions in both the app and CLI. It does not revoke access already granted in a running session.

Permission rules that deny a tool take precedence over automatic or saved approvals.

Enterprise administrators can disable computer use through managed settings. Enabling computer use locally does not override an enterprise policy. For configuration details, see [Enterprise Managed Settings](https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings#featurescomputeruse).

You can interrupt an active operation if computer use starts acting unexpectedly. In GitHub Copilot CLI, press <kbd>Esc</kbd> twice. In the GitHub Copilot app, click **Stop** or press <kbd>Esc</kbd>.

On macOS, computer use guides you through granting:

* **Accessibility** permission to interact with application controls.
* **Screen Recording** permission to inspect application windows when visual context is needed.

On Linux, computer use turns on your desktop's accessibility setting so that it can read and interact with applications. Computer use does not turn the setting back off.

## Limitations and risks

Computer use interprets interfaces that can change between application versions, operating systems, and window states. It can select the wrong control, enter text in the wrong location, or have difficulty with non-standard or dynamic controls and complex workflows. Changes in timing or window state can produce different results, cause computer use to repeat an action, or prevent it from continuing.

On Linux in a Wayland session, computer use starts applications on XWayland so that it can fully control them. It has limited control of applications that are already open in native Wayland windows.

> [!WARNING]
> Computer use can automate interactions across desktop applications, but it also introduces security risks. Ambiguous instructions or unexpected on-screen content may cause unintended actions that affect your device, data, or connected accounts, including access to personal, financial, or enterprise systems. Computer use is not a substitute for human judgment. Review the target application, requested permissions, and result, particularly before allowing actions that modify data or affect other people.

Application windows may display sensitive information, including information about other people. Only use computer use with applications and tasks whose visible content you are comfortable providing as context to Copilot.

If you choose **Always allow** for an application, later computer-use actions can control it without asking again. Avoid choosing **Always allow** for applications that contain sensitive information or support high-impact actions.

On Linux, if you run GitHub Copilot CLI or the GitHub Copilot app as the root user, computer use starts Chromium-based browsers, such as Google Chrome and Microsoft Edge, without their sandbox. The sandbox helps protect your computer from harmful web content. Avoid using computer use as the root user.

For comprehensive information about responsible use, see [Agents](https://docs.github.com/en/copilot/responsible-use/agents).

## Next steps

To enable and use computer use, see:

* [Computer Use](https://docs.github.com/en/copilot/how-tos/github-copilot-app/computer-use)
* [Computer Use](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/computer-use)
