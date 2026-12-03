# Connecting to your code locally

So far, you've worked in the browser. In this tutorial, you'll use GitHub Desktop to clone your repository to your computer so you can edit files in your own code editor.

> [!NOTE]
> As you follow this series, if you use GitHub Enterprise Cloud with data residency or GitHub Enterprise Server, you will need to substitute references and links to GitHub.com with your enterprise's dedicated URL.


## Prerequisites

* A `stargazers-log` repository. If you haven't created it yet, see [Creating A Repository For Your Project On GitHub](https://docs.github.com/en/get-started/start-your-journey/creating-a-repository-for-your-project-on-github).
* GitHub Desktop installed on your computer.

## Installing GitHub Desktop

If you don't have GitHub Desktop yet, install it before you continue. [Download GitHub Desktop](https://desktop.github.com/?ref_product=desktop&ref_type=engagement&ref_style=button).

> [!TIP]
> GitHub Docs contains documentation for all of GitHub's plans, and where relevant, tools and operating systems. To find content that matches your setup, use the **Version** dropdown in the top left corner of an article to select your plan, and select the tool or operating system tabs below the article's introduction.

## Signing in to GitHub Desktop

Sign in so that GitHub Desktop can access your repositories.

1. Open GitHub Desktop.
1. From the welcome screen, click **Sign in to GitHub.com**.
1. Follow the prompts to authenticate with your GitHub account and authorize the app.
1. Follow the steps to configure Git with your name and email address, which will be used for commits you make in GitHub Desktop.

If you don't see the welcome screen, follow the steps in [Configuring Basic Settings In GitHub Desktop](https://docs.github.com/en/desktop/configuring-and-customizing-github-desktop/configuring-basic-settings-in-github-desktop) to sign in and manage your settings from the GitHub Desktop menu.

## Cloning your repository

Cloning creates a copy of your repository on your computer that stays connected to the version on GitHub.

1. From the "Let's get started!" screen, select **`stargazers-log`** from the list of "Your repositories".
1. Directly below the repositories list, click **Clone OWNER/stargazers-log**, where OWNER is your GitHub personal account.
1. Accept the default repository URL and local path, and click **Clone**.

If you don't see the "Let's get started!" screen, follow the steps in [Cloning a repository](/desktop/adding-and-cloning-repositories/cloning-and-forking-repositories-from-github-desktop#cloning-a-repository) to clone your `stargazers-log` repository.

## Using the command line instead

This series uses GitHub Desktop, but you can also clone your repository with Git in the terminal. If you haven't installed Git yet, see [Set Up Git](https://docs.github.com/en/get-started/git-basics/set-up-git).

1. On GitHub, navigate to the main page of your `stargazers-log` repository.
1. Above the list of files, click **{% octicon "code" aria-hidden="true" aria-label="code" %} Code**, then copy the HTTPS URL.
1. In the terminal, change to the directory where you want to store your project, then enter the following command. Replace `REPOSITORY-URL` with the URL you copied.

   ```shell copy
   git clone REPOSITORY-URL
   ```

For more information, see [Cloning A Repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).

If you only want a copy of a repository's files, without connecting it to GitHub, you can download the files instead. See [Downloading Files From GitHub](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-files-from-github).

## Opening your code in an editor

With your repository cloned, open it in a code editor to start working on the files.

1. In GitHub Desktop, select **Repository**, then click **Open in EDITOR**.
    * If you haven't set an editor yet, install one such as [Visual Studio Code](https://code.visualstudio.com/) (VS Code), then choose it in the **Advanced** section of GitHub Desktop settings.

1. Confirm that you can see your `index.html` and `README.md` files in the editor.

## What you accomplished

| Task | Outcome |
| ---- | ------- |
| Signed in to GitHub Desktop | You connected GitHub Desktop to your account. |
| Cloned your repository | You created a local copy of `stargazers-log` on your computer. |
| Opened your code | You opened the website files in a code editor, ready to make changes. |

## Next steps

* Now that your code is on your computer, build the first feature for your website. Continue to [Writing And Storing Your Code](https://docs.github.com/en/get-started/start-your-journey/writing-and-storing-your-code).
