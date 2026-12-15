To find out about Copilot CLI before you install it, see [Copilot CLI](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli).

## Prerequisites

* **An active GitHub Copilot subscription**, unless you use your own model provider or sign in with an eligible Microsoft Entra account. Your model provider may charge separately for usage. Microsoft Entra sign-in is currently supported only on Windows and macOS. For account requirements, see [Authenticate Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli).
* (On Windows) **PowerShell**. Copilot CLI can also use Windows PowerShell 5.1.
* (On macOS) **macOS 14 or later**. Startup on macOS Ventura 13.5 and later Ventura releases is best effort. The CLI doesn't start on versions earlier than 13.5.
* (On Linux) **OpenSSL runtime libraries**. Install the `libssl` and `libcrypto` libraries for OpenSSL 3, or use a matching OpenSSL 1.1.1 pair maintained by your distribution.

If you have access to GitHub Copilot via your organization or enterprise, you cannot use Copilot CLI if your organization owner or enterprise administrator has disabled it in the organization or enterprise settings. See [Manage Policies](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/manage-policies).

## Installing or updating Copilot CLI

You can install Copilot CLI using WinGet (Windows), Homebrew (macOS and Linux), npm (all platforms), or an install script (macOS and Linux).

### Installing with npm (all platforms)

Prerequisite: Node.js 22 or later.

```shell copy
npm install -g @github/copilot
```

> [!NOTE]
> If you have `ignore-scripts=true` in your `~/.npmrc` file, you must use the command:
>
> ```shell copy
> npm_config_ignore_scripts=false npm install -g @github/copilot
> ```

To install the prerelease version:

```shell copy
npm install -g @github/copilot@prerelease
```

### Installing with WinGet (Windows)

```powershell copy
winget install GitHub.Copilot
```

To install the prerelease version:

```powershell copy
winget install GitHub.Copilot.Prerelease
```

### Installing with Homebrew (macOS and Linux)

```shell copy
brew install --cask copilot-cli
```

To install the prerelease version:

```shell copy
brew install --cask copilot-cli@prerelease
```

### Installing with the install script (macOS and Linux)

```shell copy
curl -fsSL https://gh.io/copilot-install | bash
```

Or:

```shell copy
wget -qO- https://gh.io/copilot-install | bash
```

To run as root and install to `/usr/local/bin`, use `| sudo bash`.

To install to a custom directory, set the `PREFIX` environment variable. It defaults to `/usr/local` when run as root or `$HOME/.local` when run as a non-root user.

To install a specific version, set the `VERSION` environment variable. It defaults to the latest version.

For example, to install version `v0.0.369` to a custom directory:

```shell copy
curl -fsSL https://gh.io/copilot-install | VERSION="v0.0.369" PREFIX="$HOME/custom" bash
```

### Download from GitHub.com

You can download the executables directly from [the `copilot-cli` repository](https://github.com/github/copilot-cli/releases/?utm_source=docs-article-cli-releases&utm_medium=docs&utm_campaign=ignite-nov-2026).

Download the executable for your platform, unpack it, and run.

## Authenticating with Copilot CLI

On first launch, if you're not currently logged in and no custom model provider is configured, you'll be prompted to use the `/login` slash command. Enter this command and follow the on-screen instructions to authenticate with your GitHub account or your Microsoft Entra account. For more information on the authentication process, see [Authenticate Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli).

### Authenticating with a personal access token

You can also authenticate using a fine-grained personal access token with the "Copilot Requests" permission enabled.

1. Visit [Fine-grained personal access tokens](https://github.com/settings/personal-access-tokens/new).
1. Under **Resource owner**, select your **personal account**. Do not select an organization. The **Copilot Requests** permission is only available on user-owned fine-grained personal access tokens.
1. Under **Repository access**, select the level of access appropriate for your use case:
   * **Public repositories** if you only need to work with public repos.
   * **All repositories** if you need access across all your current and future repos.
   * **Only select repositories** if you want to restrict access to specific repos.
1. Under **Permissions**, select the **Account** tab. 
1. Click **Add permissions** and select **Copilot Requests**.
1. Click **Generate token**.
1. Export the token in your terminal or environment configuration. Use the `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, or `GITHUB_TOKEN` environment variable (in order of precedence).


## Next steps

You can now use Copilot from the command line. See [Overview](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview).

For a list of commands for Copilot CLI, including the command to update, see [CLI Command Reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference).
