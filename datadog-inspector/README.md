# datadog-inspector

A Tracks plugin that investigates with Datadog. Work in progress: details to follow.

## Settings

- `environments`: your Datadog `env` tags, comma-separated, the default first (for example `production, staging`). The train maps an environment named in the task to one of them; empty means all environments.
- `window`: the time window when the task names none (default `1h`).
