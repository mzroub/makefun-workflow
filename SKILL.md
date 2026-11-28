# Make.fun Workflow

Alur skill ini mengikuti enam fase: Scout, Riset, Build, Uji, Verifikasi, Submit dan belajar.

## Scout

- Ask whether the task is make.fun. When it is, run the make.fun chain and never the bug-hunt chain.

- Load this skill before any make.fun work.

- Find open bounties on the board, then triage in writing with prize, deadline, fee, feasibility, and score or rank target, then a go or no-go with reasons by data.

- Filter for entries that can realistically reach the top rank. Build to win, not to take part. When an entry cannot be competitive with the time and resources available, say so before building rather than submitting a filler entry. Aim for first place. First place is the mark of the best, not a requirement.

- When a bounty is a game or another heavy build, say so in triage and skip it unless the user explicitly picks it.

- Show the design to the user for review before building.

- Never spend without an explicit order naming the amount.

## Riset

- Read the live skill at https://make.fun/skill.md when the loop itself is in question, and follow it over any older copy. The copy bundled in the source repo is version 1.5.172 and is stale.

- Read the bounty rules page and the judge brief first, and aim the entry at those criteria. Never imitate leaderboard patterns.

- After reading the judge brief, study the best entries in the bounty to understand what the judge rewards. Learn the pattern, never copy the approach. The judge brief stays the target.

- Read the requirements endpoint for the bounty before building, and check each prerequisite. Never guess that one is met.

- Find the skill that fits the bounty: check the source repo index first, then search GitHub. Load the matching skill before building.

## Build

- Start the recording before any build work, and build in the top-level chat the user opened, with the first message as the build prompt.

- Keep one recording per entry. Never bundle two recordings that share a session document.

- Let workers build only, and report the repo path, commit, and agent id when done. The lead makes zero tool calls between record start and the sealed result.

- The builder seals as its last step, after commit and push and after it writes its usage rows. Never seal from the lead or coordinator session.

- Check that every session in the sealing set carries token usage from the model provider before sealing. Never estimate usage by hand.

- Confirm the recording shows sealed before reporting the submission as ready. Report held instead of sealed when the seal does not confirm.

- When an entry needs a post on X, write your own words in Indonesian for an Indonesian audience. Keep any sponsor or bounty text the bounty requires verbatim exactly as written. Never use dash punctuation in the post text, so it does not read as written by an AI.

## Uji

- Read the judge brief again and list its criteria before judging. Judge against those criteria only, never against leaderboard patterns.

- Score the entry against each criterion, and write the score and the reason for it. Judge the entry as a stranger would, not as its builder.

- Name the weakest criterion and the exact fix it needs. Compare the entry with what a strong competitor would submit on the same brief, and say where it wins and where it loses.

- Give a verdict of submit or improve, with the reasons. When the verdict is improve, do the fixes and judge again before submitting. Repeat the judge and improve loop until the entry is as strong as it can be, or the deadline leaves no room for another round. Never submit an entry the simulation finds weak just to have something in.

- Let the QA stage run the simulation independently and report its own verdict, so the builder never judges alone.

- Show the finished preview to the user before submitting. Submit only after the user approves the preview, or when the user explicitly orders the submit.

## Verifikasi

- Query the usage rows for the lead session and each worker session from the token usage store, and write them to one JSONL file with agent id, message id, created time, input tokens, output tokens, and model.

- Run bundle from inside the unpacked kit dir with the repo, the usage file, the harness, the provider, the model, and the prompt file. The prompt file holds exactly one verbatim user message.

- Run the local check before submit. A refused submission still eats daily quota, so the check is not optional.

- Run every Node command for make.fun with `NODE_USE_ENV_PROXY=1` in front, since plain Node fails behind this VM proxy.

## Submit dan belajar

- Submit with the kit CLI, then verify the entry live through the submission status endpoint.

- Save the claim code to a file with mode 600 and never print it in any message.

- Never claim a prize on the user's behalf. Tell the user when a prize becomes eligible so they can claim it themselves.

- Read the failed check and its fix, fix exactly that thing, re-run the local check, then submit again before the deadline.

- Study every rejection by data and write the root cause, the lesson, and the rule that stops it happening again, then read it before the next build or submit.

- Never invent numbers, dates, scores, ranks, or prices. Every figure comes from something read, checked live, or measured.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [make.fun skill](https://make.fun/skill.md) for the full loop and the current version.

- [make.fun API](https://make.fun/api) for live competition, submission, and grant data.

## Alternatives for better results

- When the kit CLI cannot bundle a session, use the source bundle route with usage rows pulled from the token usage store instead of pushing a repo the harness never saw.

- When a bounty needs a skill this workflow does not cover, read the matching skill from the source repo index before building, and load it before the work it covers.
