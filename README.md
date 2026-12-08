# Claude supervising a ChatGPT agent: session report

**Date:** 8 December 2026 (times in UTC)
**Owner:** Arvin Nazari-moghaddam
**Supervisor:** Claude (Anthropic), named "Daniel" by the owner during the session
**Worker:** "Miran", the owner's ChatGPT agent, working on the owner's private project *Universal Engine & Review Centre*

This report records what happened when the owner asked Claude to supervise his ChatGPT agent: give it instructions from the project plan, keep it working, and check that its work is correct. It covers the setup, every exchange between the three parties, the problems met, and the state at the time of writing. The documents used are in [`docs/`](docs/).

## Summary

- Earlier the same day, Claude had reorganised the project and written its governance: rules, a delivery plan (milestones M0 to M6) and an owner decision log. The owner had stopped Miran after unsatisfactory work.
- The owner asked for an agent that would supervise ChatGPT. Claude researched existing tools, wrote a supervisor prompt for Claude Code, and then, because Claude Code usage was nearly exhausted, supervised Miran directly from this chat through the owner's Chrome browser.
- Miran twice refused instructions relayed by Claude and asked for the owner's own confirmation. The owner then confirmed directly, signed a written delegation, and posted a standing scope. From that point Miran accepted the work.
- Every claim Miran made was checked on disk or on GitHub before the next instruction. All of Miran's reports were accurate.
- The remaining blocker is technical: the ChatGPT session cannot publish under the project's writer identity (a GitHub App), so step M0.1 is being prepared locally without a push.

## Timeline

| Time | Event |
|---|---|
| 10:08 | Owner asks for an agent that supervises ChatGPT while it works on the software: read the plan, give instructions, make sure it works. |
| 10:10 | Claude lists ready-made open-source supervisors (orchestrator, worker and reviewer loops for Codex and Claude Code). |
| 10:13 | Owner: Codex reaches its daily limit quickly; he wants the supervisor to type to ordinary ChatGPT and watch its work. Claude lists browser-bridge tools and warns that OpenAI's terms restrict automated extraction of ChatGPT output. |
| 10:22 | Claude writes a supervisor prompt for Claude Code ([`docs/GPT-Supervisor-Prompt.md`](docs/GPT-Supervisor-Prompt.md)). |
| 10:26 | Owner's Claude Code usage is nearly exhausted. Claude explains that usage limits are shared across Claude products and proposes a script for the repetitive watching, with Claude called only for judgement. |
| 10:29 | Owner asks Claude to supervise now. Claude finds Miran in the owner's ChatGPT and the plan file `governance/PLAN.md`. Owner confirms: follow the plan Claude designed that day. |
| 10:37 | Claude sends the kickoff instruction to Miran: read the rules and plan, start with M0.1, keep owner-only items aside, report in a fixed format. |
| 10:38 | Miran: work is still stopped; the message says Claude wrote it; asks the owner to confirm directly. |
| 10:41 | Claude relays the owner's confirmation. Miran: a relayed confirmation does not replace the owner's own; asks him to press the confirm button himself. Claude does not press it for him. |
| 10:43 | Owner presses the button himself. Miran: M0.1 only, no merge or publication. |
| 10:45 | Miran reports a blocker: the GitHub connection in its session belongs to the owner's personal account, not the project's writer identity. It changed nothing. Claude verifies: no new branch, the 365 uncommitted entries untouched. |
| 10:46 | Claude instructs: record the blocker with exact owner steps, prepare M0.1 locally in a separate worktree without pushing, add a Decision Queue entry, then start M1.1. |
| 10:47 | Miran: pull request #48 was published by the project's GitHub App, not by a normal GitHub connection; asks the owner to choose the scope again. Claude verifies the PR author on GitHub: `app/universal-engine-writer`. |
| 10:48 | Owner asks Claude for a contract making Claude his legal representative. Claude explains that an AI cannot be a legal representative and drafts an internal *Delegation of Supervisory Authority* instead, keeping approvals, merges, deployment, money, secrets and rule changes with the owner. |
| 10:53 | Owner checks the GitHub App settings as Miran asked: access limited to the one project repository, with read and write access to code, issues and pull requests. Correct; nothing changed. |
| 10:54 | Owner names the supervisor "Daniel". |
| 11:01 | Owner sends the delegation document to Miran himself. Miran reviews it: unsigned, and a tag alone does not prove who sent a message; suggests the owner state the scope once, directly. |
| 11:03 | Owner posts a signed standing scope himself ([`docs/standing-scope-message.txt`](docs/standing-scope-message.txt)). Miran accepts and starts local preparation of M0.1, then M1.1. |

## What we learned

1. **Miran's refusals were correct safety behaviour, not stubbornness.** A message typed by another AI in the owner's account cannot prove the owner's consent. What worked was the owner stating a standing scope directly, once, and the supervisor acting inside it.
2. **Keep the owner's gates.** The delegation hands over day-to-day direction only. Approving and merging pull requests, deployment, money, secrets and rule changes still need the owner's own confirmation.
3. **Verify, do not trust.** The supervisor checked each report against the repository and GitHub before giving the next instruction.
4. **The real blocker was technical.** Publishing must happen under the project's writer identity so that the owner's approval satisfies branch protection, and the ChatGPT session has no access to it.
5. **Cost.** Supervising through a browser uses the same Claude allowance as every other Claude product. For long runs, a script should do the waiting and checking, and call Claude only at step boundaries.

## State at the time of writing (about 11:05)

- Miran is preparing M0.1 locally: branch `governance/v1` in a separate worktree, only the eight governance documents, no push.
- Next: M1.1, the Release 1.0 mapping of the 754 requirements.
- Waiting for the owner: a way for the writer identity to publish `governance/v1` and open the pull request, and the decisions P-001 to P-009 in the project's decision log.

## Documents

| File | What it is |
|---|---|
| [`docs/GPT-Supervisor-Prompt.md`](docs/GPT-Supervisor-Prompt.md) | Supervisor prompt written for Claude Code |
| [`docs/Supervisor-Delegation.docx`](docs/Supervisor-Delegation.docx) | The delegation document the owner sent to Miran |
| [`docs/standing-scope-message.txt`](docs/standing-scope-message.txt) | The owner's signed standing scope, posted by him in ChatGPT |
| [`docs/supervisor-messages.md`](docs/supervisor-messages.md) | Every instruction the supervisor sent to Miran |
| [`docs/supervisor-log.txt`](docs/supervisor-log.txt) | The supervisor's running log |

No keys, tokens or financial details are included. The project repository itself remains private.
