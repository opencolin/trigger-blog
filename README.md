# The Build Log

My personal projects built on or moved to Trigger.dev, mostly with a coding agent. This is an unofficial personal site: it isn't the Trigger.dev blog and isn't affiliated with or endorsed by Trigger.dev. The front page shows the projects, with a screenshot and use case for each, and the migration prompt with a copy button. The launch post, [What I learned building on Trigger.dev](what-i-learned/), sums up the lessons, how the prompt grew, and the product feedback counted across projects. Each post covers every step, the prompts used, what broke, and product feedback for the Trigger.dev team.

Read them at https://trigger.blog/ (the old address, https://opencolin.github.io/trigger-blog/, redirects there).

## Posts

- [Rattle on Trigger.dev: an agent proposes, the prover runs, a person decides](rattle/): running the Rattle prover on code an AI agent writes, with a person approving the exact bytes before release; built with Devin, now eleven tasks, all run on staging, including a bot that checked 13 projects from rattle.skin; the hosted builder ran out of disk on the 14 GB toolchain, so it deploys with `--local-build` (December 22-24, 2026)
- [A Disney trip planner on Trigger.dev: live park data from three scheduled jobs](disney-trip-on-trigger/): the site that planned our family Thanksgiving week (https://disneydisney.com), turning into a planner for anyone; park hours, a 524-place catalogue and a daily what's-on list that used to be typed by hand, on three schedules writing to Vercel Blob; the AI key moved from Anthropic to AISA midway; each task run once, with a migration prompt for jobs that keep data fresh (December 4, 2026)
- [A daily Python data pipeline on Trigger.dev: score only what's new, build beside live, swap behind a guard](lead-crm-on-trigger/): a lead CRM's nightly pipeline as tasks with `python.runScript`, model answers keyed so only new rows are scored, a write guard for an account-wide database token, a checked swap with rollback, and a migration prompt for jobs that rebuild a database; run against the real database, deploy next (December 4, 2026)
- [What I learned building on Trigger.dev](what-i-learned/): the launch post: what the site is, a line on each project, the migration prompt and how it grew, lessons learned, and the feedback table (December 4, 2026)
- [RevOps Agent Factory on Trigger.dev: five Python agents on schedules in 20 minutes, with no rewrite](revops-agent-on-trigger/): RevOps agents that only ran by hand, put on schedules with python.runScript; deployed and tested from the CLI, with a revised migration prompt (December 4, 2026)
- [wassup.dog: OpenInstinct, rebuilt on Trigger.dev](openinstinct-on-trigger/): rebuilding an open source iMessage agent (OpenInstinct) with a cloud browser and approvals on waitpoint tokens, with a migration prompt for agents (December 4, 2026)
- [freecreditguy on Trigger.dev: the migration prompt on a site with no jobs](freecreditguy-on-trigger/): two tasks for a company intake form, a least-privilege database login, eight rounds of security review, and a revised migration prompt; built and tested, not yet deployed (December 4, 2026)
- [trigger.community on Trigger.dev: rebuilding AgentCamp](agentcamp-on-trigger/): a browser-based Linux machine's boot, keep-alive and cleanup moved to Trigger.dev tasks that call back to the app, so no task holds a secret (December 4, 2026)
- [colin.chat on Trigger.dev, and the database that reset on every deploy](colin-chat-on-trigger/): an AI connector's email jobs, a production database that reset on every deploy, and a reusable migration prompt (December 4, 2026)
- [bob.chat on Trigger.dev: a Slack agent, starting from the wrong prompt](bob-slack-agent-on-trigger/): the migration prompt on a project with no jobs, and the Slack agent we built instead (December 4, 2026)
- [buildweek.ai on Trigger.dev](buildweek-on-trigger/): moving buildweek.ai's daily job off a GitHub Action that committed JSON to git, with a reusable migration prompt (December 4, 2026)
- [colinslist.org on Trigger.dev](colinslist-on-trigger/): moving colinslist.org's daily jobs off Vercel functions and a GitHub Action (December 3, 2026)

## Adding a post

1. Make a folder named after the post, with the post as `index.html` inside it.
2. Add a project card to the root `index.html`, with a screenshot in `img/` (1400 px wide JPEG), and add it to the list above.
   Link it from the previous post's `postnav`, and in the cross-project feedback table in `what-i-learned/index.html` add a square for it to every row and update the "N of M" counts.
3. Add a line for it to "The projects, in a line each" in the launch post, and a bullet to "How it grew" if it changed the prompt. If it changes the general prompt, update `migration-prompt.txt` and the copies in the root `index.html` and the launch post.
4. Before pushing, check the post has no secrets, database addresses, project IDs or private data.

GitHub Pages publishes `main` as it is, with no build step, at trigger.blog. The `CNAME` file holds the domain; its DNS is in Vercel (the `dablclub` team), pointing at GitHub Pages. Keep `CNAME` in the repo.
