# Copilot AI adoption phases

The Copilot impact dashboard groups users into adoption cohorts based on the features they engage with. The same classification applies to enterprise and organization API reports, including 1-day and 28-day reports.

## How users are classified

A user is engaged with a feature when they use it on at least two distinct days within the trailing 28-day window. A user is assigned the highest phase they qualify for. They don't need to qualify for earlier phases first.

| Phase | Engagement criteria |
|:--|:--|
| Chat-first users (`No Cohort` in the API) | The user isn't engaged with any feature that qualifies for a phase. This doesn't mean the user is inactive. They can still use Copilot regularly and consume premium requests. |
| Phase 1: Code first | Engaged with inline code completions or agent edits written directly to files. |
| Phase 2: Agent first | Engaged with exactly one of these agent surfaces: Copilot CLI, Copilot cloud agent, or Copilot code review. Active and passive Copilot code review count together as a single surface. |
| Phase 3: Multi-agent | Engaged with the Copilot app, or with two or more of the agent surfaces listed for Phase 2. |

Only the first-party agent surfaces listed in the table affect a user's phase. Activity from partner-built agent apps doesn't affect the phase.

Phase assignment is recalculated each day using the trailing 28-day window. A user's phase can change as older activity leaves the window, even if their current habits haven't changed. This is expected behavior, not a data error.

## Why active users can appear as chat-first

Using IDE chat or agent mode doesn't qualify a user for Phase 1 unless it produces inline code completion or agent edit activity. For example, asking a question in agent mode without letting Copilot edit files records conversational activity, not an agent edit. Copying code out of a chat response also doesn't produce either qualifying signal.

A user whose activity is entirely conversational stays in the chat-first group, even though they are actively using Copilot and can still incur premium request usage.

## Classification signals in API reports

Classification uses feature-level engagement over the 28-day window. A single day's `used_*` indicators do not establish engagement, and `code_acceptance_activity_count` is not used for classification. This count includes chat-based acceptances, such as "apply to file" and the **Copy** button, that aren't inline completion activity.

| Qualifying activity | API signal |
|:--|:--|
| Inline code completions | `code_completion` value of the `feature` dimension |
| Agent edits written directly to files | `agent_edit` value of the `feature` dimension |
| Copilot CLI | `copilot_cli` value of the `feature` dimension |
| Copilot cloud agent | `used_copilot_cloud_agent` |
| Copilot code review | `used_copilot_code_review_active` or `used_copilot_code_review_passive` |
| Copilot app | `copilot_app` value of the `feature` dimension |

Conversational agent-mode activity is recorded as `chat_panel_agent_mode`, not `agent_edit`.

For the phase objects and population counts in API reports, see [AI adoption phase fields](/copilot/reference/copilot-usage-metrics/metrics-api-fields#ai-adoption-phase-fields). For guidance on using cohort trends to plan enablement, see [Interpret Copilot Metrics](https://docs.github.com/en/copilot/reference/copilot-usage-metrics/interpret-copilot-metrics).
