# Inspecting and testing Copilot's work in a cloud sandbox

When Copilot works in a cloud sandbox, you can access the sandbox too, so you can debug and test its changes like you would on your own machine. Browse, download, and upload files, run commands in a terminal, and open the apps it builds in your browser, without checking out the branch or deploying anything.

File access, the terminal, and port forwarding are only available for sessions that run in a cloud sandbox, not for sessions that run on GitHub Actions. For more information, see [About Cloud Sandboxes](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes).

## Browsing, uploading, and downloading files

Use the file browser to check the current state of the sandbox, give Copilot files to work with, or download files that it creates. The file browser is available on GitHub.com, in the GitHub Copilot app, and in Visual Studio Code.

To use the file browser on GitHub.com:

1. In the session, click {% octicon "sidebar-expand" aria-label="Open workbench" %} to open the workbench.
1. Click {% octicon "plus" aria-label="New workbench tab" %}, then click **Files**.
1. Choose what to do:

   * **Preview a file**: Click the file. You can preview text files up to 1 MB.
   * **Download a file**: Click the file, then click {% octicon "download" aria-label="Download file" %}.
   * **Upload files**: Drag the files onto a folder, or click **Upload files**.

## Opening a terminal

Open a terminal to debug like you would locally. For example, run the test suite, check the output, then tell Copilot what to fix.

* **GitHub.com**: In the session, click {% octicon "sidebar-expand" aria-label="Open workbench" %} to open the workbench. Then click {% octicon "plus" aria-label="New workbench tab" %} and choose **Open terminal**.
* **GitHub Copilot app**: In a cloud session, click **Toggle panel**, then click **Terminal**.
* **GitHub Mobile**: Open the session, tap {% octicon "kebab-horizontal" aria-label="More options" %}, then tap **Terminal**.

You can also open a terminal for a cloud session in Visual Studio Code.

## Testing a web app running in a sandbox with port forwarding

You can set up port forwarding so you can test a web app or API running in Copilot's cloud sandbox from your local machine, like you would a local development server, without deploying to a staging environment.

Forwarded ports are private. Only you can open the URL, after you sign in with your GitHub account. To forward a port, you need write access to the repository.

### Asking Copilot to forward a port

You can ask Copilot to forward a port in any client that supports cloud sessions.

1. Ask Copilot to start the app and forward its port. For example:

   ```text copy
   Start the development server and forward its port so I can try the app.
   ```

1. Open the URL that Copilot returns.

If the page doesn't load, check that the app is running. A port can be forwarded before anything is listening on it, but its URL only works once the app starts.

### Forwarding a port yourself

To forward a port on GitHub.com:

1. Open the session, then click {% octicon "plug" aria-label="Forwarded ports" %} in the header.
1. Under "App port", type the port that your app listens on, then click **Forward port**.
1. Click **Open preview**.

To stop forwarding a port, click {% octicon "x" aria-label="Stop forwarding port" %} next to it. The app keeps running in the sandbox.

The GitHub Copilot app also has controls to forward ports and view your forwarded ports.
