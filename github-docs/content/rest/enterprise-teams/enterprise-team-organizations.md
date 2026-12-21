# REST API endpoints for enterprise team organizations

## About enterprise team organizations


These endpoints are only available to authenticated members of the enterprise team's enterprise or to GitHub Apps installed on the enterprise. Classic personal access tokens and OAuth apps require the `read:enterprise` [scope](/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps) for `GET` requests and `admin:enterprise` for other requests.


GitHub generates the enterprise team's `slug` from the team `name` and adds the `ent:` prefix.
