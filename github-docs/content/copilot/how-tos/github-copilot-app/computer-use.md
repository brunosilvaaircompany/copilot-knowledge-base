# Using the GitHub Copilot app to interact with desktop applications

> [!NOTE]
> Computer use is in public preview and subject to change.


## About computer use

Copilot can interact with desktop applications on your behalf by reading accessible application content and visual context, clicking controls, entering and editing text, pressing keys, scrolling, dragging, and navigating workflows across applications.

This capability is useful for workflows in legacy and GUI-only software that do not provide an API, command-line interface, or MCP integration. It is available for local sessions on macOS, Windows, and Linux, and for cloud sessions. For cloud sessions, see [Using computer use in cloud sessions](#using-computer-use-in-cloud-sessions) later in this article.

In local sessions, Copilot interacts with applications in the background where possible, so you can continue working in other applications. On Windows, it brings the target application into focus only when needed, then restores the previously active window.

For information about its capabilities, controls, and limitations, see [Computer Use](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/computer-use).

## Enabling computer use

These steps apply to local sessions. Computer use is turned on by default in cloud sessions.

1. Open the settings for the GitHub Copilot app.
1. In the sidebar, select **Computer Use**.
1. Under **Enable Computer Use**, turn on **Enable Computer Use**.
1. On macOS, under **Prerequisites**, grant both required permissions:
   * Grant **Accessibility** permission to allow computer use to interact with application controls.
   * Grant **Screen Recording** permission to allow computer use to inspect application windows when visual context is needed.
1. On macOS, if a permission change is not detected, click **Check again**.

You can also use the `/computer on` command in a local session. To check the current plugin and MCP status, use `/computer show`.

## Using computer use in local sessions

Computer use works best when you describe the outcome you want, the applications involved, and any important constraints.

For example:

```text copy
Open APP_NAME and summarize the status information shown in the
main window. Do not change any values or submit any forms.
```

Replace `APP_NAME` with the name of an application installed on your computer.

After you send the prompt, Copilot works directly in the applications on your computer to complete the task, opening them and clicking, typing, and navigating as needed. Because these actions affect your actual applications and data, review the applications and actions that Copilot asks to use.

Computer use follows the app's **Tool Permissions** setting. This setting determines whether Copilot asks for approval before controlling an application. To review or change the setting, open the app settings and select **Sessions**. When approval is required, check that the requested application and action match your prompt. Then choose **Allow** to grant access for the current computer-use session, **Always allow** to save the approval for future sessions, or decline or cancel the request.

On Linux, computer use turns on the desktop's accessibility setting if it's off and leaves it on after computer use stops. In a Wayland session, apps started by computer use run on XWayland.


> [!WARNING]
> If computer use runs as root on Linux, it starts Chromium-based browsers, such as Chrome and Edge, without their sandbox. This reduces protection against malicious web content. For example, computer use can run as root when you run GitHub Copilot CLI with `sudo` or run it as root in a container.


On Linux with recent versions of GNOME, the first time computer use types in an app, GNOME asks whether to allow remote interaction. Turn on **Allow Remote Interaction**, then click **Share**. GNOME may ask again later.


To interrupt an active operation, click **Stop** or press <kbd>Esc</kbd>.

## Using computer use in cloud sessions

In a cloud session, Copilot can use computer use in its cloud sandbox, a Linux environment hosted by GitHub that includes a desktop and a preinstalled web browser. Copilot can run, test, and debug applications and complete workflows in the browser, without you setting them up on your computer. You can watch Copilot work and take control when you want to step in.

In cloud sessions, computer use is turned on by default and tool permission controls are not available. The `/computer` command is also unavailable.

If your enterprise has disabled computer use, it is also unavailable in cloud sessions. You may still see the Cloud Computer's desktop, but Copilot can't use computer use.

1. Start a new session and select **Cloud** from the "Environment" dropdown menu. For more information, see [Agent Sessions](https://docs.github.com/en/copilot/how-tos/github-copilot-app/agent-sessions#using-cloud-and-local-sandboxes).
1. Ask Copilot to use computer use for the task. For example:

   ```text copy
   Run the app in this repository, then use computer use to open it in
   the browser and check that it works as expected. Fix any problems
   you find.
   ```

1. When you open a cloud session, a live preview of its Cloud Computer appears at the bottom of the sidebar. To watch in the side panel, click the preview. You can expand the Cloud Computer to full screen.
1. Optionally, to step in, hover over the Cloud Computer's screen, then click **Take control**. You can then use your mouse and keyboard in the Cloud Computer. Copilot continues its current turn while you're in control.
1. To return to watching, click **Release control** or press <kbd>Esc</kbd>. Hiding or closing the Cloud Computer also releases control.

## Reviewing always allowed applications

If you choose **Always allow** in a local session in the GitHub Copilot app or GitHub Copilot CLI, the approval is saved and applies to both surfaces on the same computer.

1. Open the settings for the GitHub Copilot app.
1. In the sidebar, select **Computer Use**.
1. Under **Always allowed apps**, click the delete icon next to the application.

Removing an application deletes its saved approval for future sessions in both the app and CLI. It does not revoke access already granted in a running session. Click **Stop** or press <kbd>Esc</kbd> to stop the current operation. End the session to revoke application access granted to that session.

## Disabling computer use

Open the settings for the GitHub Copilot app. In the sidebar, select **Computer Use**, then turn off **Enable Computer Use**.

You can also use `/computer off` in a local session.

## Troubleshooting computer use

* If the **Computer Use** settings page is not available, confirm that the feature is available for your account and operating system.
* On macOS, if computer use cannot interact with applications, confirm that both **Accessibility** and **Screen Recording** show **Granted** under **Prerequisites**.
