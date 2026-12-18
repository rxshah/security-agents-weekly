# Security agents weekly

Security agents weekly is the skill a Grok Bot loads when a weekly security routine fires. It launches one read-only Cursor cloud agent to audit a bot fleet's code repo, then delivers the findings when that agent finishes.

## Install

### As a plugin

1. Install this plugin from the repo's marketplace listing. The add link goes here once Cursor lists it.

### By hand

1. Copy `skills/security-agents-weekly` into the agent's skills folder.

## What it does

The routine that calls the skill supplies the repo URL, the reviewer bot, the report folder, the coordinator bot, and any scope extras. The launch is idempotent: one agent per week, with no secrets or environment passed to it.

The audit brief covers secrets, dependency risk, API surface, injection from untrusted inbound text, documented data-boundary rules, trading or mandate guards, and unsafe file writes. The audit agent never commits, opens pull requests, or calls a live API.

On completion, the skill checks that the agent changed nothing, masks anything that looks like a secret, saves the report, and sends the reviewer bot a short summary with the cloud agent id. Fixes are proposals only and are never applied by this skill.


## Contributing

Changes go through pull requests and are reviewed automatically before merge.
## License

MIT. See LICENSE.
