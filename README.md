# Trigger.dev build logs

Build logs from moving real projects to Trigger.dev with a coding agent. Each post covers every step, the prompts used, what broke, and product feedback for the Trigger.dev team.

Read them at https://opencolin.github.io/trigger-blog/

## Posts

- [trigger.community on Trigger.dev: rebuilding AgentCamp](agentcamp-on-trigger/): a browser-based Linux machine's boot, keep-alive and cleanup moved to Trigger.dev tasks that call back to the app, so no task holds a secret (December 4, 2026)
- [colin.chat on Trigger.dev, and the database that reset on every deploy](colin-chat-on-trigger/): an AI connector's email jobs, a production database that reset on every deploy, and a reusable migration prompt (December 4, 2026)
- [bob.chat on Trigger.dev: a Slack agent, starting from the wrong prompt](bob-slack-agent-on-trigger/): the migration prompt on a project with no jobs, and the Slack agent we built instead (December 4, 2026)
- [buildweek.ai on Trigger.dev](buildweek-on-trigger/): moving buildweek.ai's daily job off a GitHub Action that committed JSON to git, with a reusable migration prompt (December 4, 2026)
- [colinslist.org on Trigger.dev](colinslist-on-trigger/): moving colinslist.org's daily jobs off Vercel functions and a GitHub Action (December 3, 2026)

## Adding a post

1. Make a folder named after the post, with the post as `index.html` inside it.
2. Add it to the top of the list in the root `index.html` and to the list above.
3. Before pushing, check the post has no secrets, database addresses, project IDs or private data.

GitHub Pages publishes `main` as it is, with no build step.
