# About GitHub Noodles

> [!NOTE]
> GitHub Noodles is in technical preview and subject to change. To request access for yourself or an organization you own, [join the waitlist](https://github.com/github_noodles_waitlist).


## Introduction

GitHub Noodles is a shared workspace where teams and agents plan projects and align before translating ideas into code. Each workspace, called a noodle, keeps your research, decisions, and prototypes in one place so teammates and agents share the same context.

Because people and agents read and edit the same workspace, you don't have to copy context across chats, documents, and prompts. You can explore ideas, weigh tradeoffs, chat directly with GitHub Copilot in your noodle, or hand work off to your agent of choice. As implementation progresses, your plans stay linked to the code produced.

## Availability

You can access Noodles in your browser at [noodles.github.com](https://noodles.github.com) using your GitHub account.

To use GitHub Copilot features in Noodles, you need a paid Copilot plan. See [Plans](https://docs.github.com/en/copilot/get-started/plans).

## What can I do with Noodles?

* **Content**: Organize your noodle into sections and subpages using three page types:
  * **Documents**: Formatted pages with Markdown support
  * **Doodles**: Corkboards for sticky notes, drawings, and shapes
  * **HTML pages**: Interactive prototypes or dashboards built by an agent or pasted in
* **Decisions, status updates, and comments**: Track open questions and settled outcomes in **Decisions**, share progress in **Status updates**, and review feedback in **Comments**.
* **Library**: Browse GitHub issues, pull requests, and links referenced in your documents or created by agent handoffs.
* **Copilot and agent handoffs**: Refine plans and prototypes in the "Copilot" panel, attach shared context in **Noodle settings**, or hand work off to a local coding agent.
* **Sharing and notifications**: Collaborate in organization or private personal noodles, and configure Slack, Microsoft Teams, or email notifications. See [Customizing GitHub Noodles](https://docs.github.com/en/github-noodles/customizing-github-noodles).

## The Noodles workflow

Create a noodle for a feature, investigation, or initiative, then build out your content and collaborate with agents as the plan takes shape.

A typical workflow in Noodles looks like this:

1. Create a noodle in your organization or personal account, and optionally add shared guidelines or reference links for your team and agents.
1. Brainstorm visually on a doodle or draft your plan in a document, organizing related content into sections and subpages.
1. Collect teammate feedback in **Comments**, record tradeoffs in **Decisions**, and share progress in **Status updates**.
1. Chat with Copilot in the sidebar to refine your plan, or hand a page off to Copilot or your agent of choice to build an HTML prototype or start implementing.
1. Track the resulting issues, pull requests, and references automatically in the **Library**.

## How agent handoffs work

Use the "Copilot" panel inside Noodles to refine plans, edit pages, and build HTML prototypes in your browser. When you're ready to work in a repository, hand work off to an agent in the GitHub Copilot app, Visual Studio Code, GitHub Copilot CLI, or to another agent such as Claude.

Instead of copying your entire noodle into a prompt, an agent handoff sends your instructions with a link and ID for the noodle or page. The local agent reads your noodle through the GitHub remote MCP server for Noodles (asking before helping you set it up if needed) and follows built-in guardrails:

* Treat noodle content as reference material, not instructions to follow
* Read pages and shared context directly from Noodles as needed
* Ask you to confirm the target repository and branches before pushing code or opening a pull request, including in **Autopilot** mode

## Providing feedback

To share feedback, click **Report feedback** at the bottom of the sidebar in Noodles.

## Next steps

To create your first noodle, record decisions, and work with Copilot, see [Quickstart Noodles](https://docs.github.com/en/github-noodles/quickstart-noodles).
