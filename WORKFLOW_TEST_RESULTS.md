# Workflow test results

Updated: 2026-11-05. Findings reported by Selina; collector execution and complete
reports have not been independently inspected unless stated below.

## Current findings

- Claude Free browser chat: installing the skill once and attaching a repository
  ZIP works according to Selina's test.
- ChatGPT Plus browser chat: attaching the skill ZIP and repository ZIP together
  works according to Selina's test.
- ChatGPT Free browser chat: both ZIPs can be attached; full pipeline completion
  has not yet been recorded explicitly.
- Claude Code browser: generated a report, but pushing it to GitHub failed.
- Copilot Pro browser: setup stopped at an access error before a review could run.

Copilot testing is deferred at Selina's request until her full GitHub Education
benefits are active. Whether those benefits will resolve the access error is unknown.

## Route details

| Route | Account | Skill and repository input | Observed result | Still to record |
|---|---|---|---|---|
| Local agent | Not recorded | Not recorded | Previously tested by Selina | Agent, account, report delivery, collector execution |
| Claude Code in browser | Paid Claude | Account-uploaded skill; GitHub fixture repository | Report generated. A commit was made; pushing failed with GitHub 403. | Final report retrieval and collector execution |
| Claude regular browser chat | Free Claude | Skill installed through the same upload flow as paid Claude; repository ZIP attached to chat | Selina reports that the workflow works | Collector execution, report completeness and delivery, usage |
| ChatGPT browser chat | Plus | Skill ZIP and repository ZIP attached together | Selina reports that the workflow works | Collector execution, report completeness and delivery, usage |
| ChatGPT browser chat | Free | Skill ZIP and repository ZIP attached together | Both ZIPs can be attached | Completed review, collector execution, report delivery, usage |
| GitHub Copilot cloud | Pro, personal account; Education benefits pending | Planned: repository skill on a test branch | Setup interrupted: repository picker showed no results; a subsequent screen said "Access denied — Single sign-on to view this chat." Selina confirms personal context, with no organization selected. Testing deferred. | After Education activation, record actual plan, retry access, then test full workflow and delivery |
| Codespaces + Copilot CLI | To check | Planned: personal skill inside Codespace | Not tested | Full workflow and allowances |
| Codex cloud | Paid Codex available | Planned: repository skill on a test branch | Not tested | Full workflow and delivery |

## Reusable installation

- Claude: uploading the skill through Customize works in the tested setup.
- ChatGPT: attaching the skill ZIP works for a chat. Persistent installation in the
  Plus browser has not been tested. Project storage and plugin packaging were
  discussed as possible routes; neither is a confirmed result.

## Copilot browser access issue

- Other personal-account users report the same misleading SSO message in
  [GitHub Community discussion #196334](https://github.com/orgs/community/discussions/196334).
- This is a matching user-reported issue, not a confirmed diagnosis or a verified
  fix for Selina's account. No reviewer run has completed on this route yet.
- A private-window retry was suggested; its outcome has not been reported.
- Student access has not been tested. The current attempt used Copilot Pro.

## Open evidence for the final comparison

- Collector execution, all 58 checks accounted for, and exact report delivery.
- Which fixtures were completed on each route; real-repository results on free plans.
- Setup time, usage limits encountered, and any automatic setup or repository changes.
- Persistent skill installation in the ChatGPT browser remains untested.

## Reported tool behaviour in the first Claude Code cloud run

- Report summary accounted for 58 checks: 41 passing, 14 not applicable, and 3 manual tasks.
- Collector execution was not established by the response alone.
- Claude gave extra recommendations outside the checklist and removed the required
  model identifier from the report before committing it.
- Report download/chat fallback instructions were subsequently added to the skill;
  rebuilt package version: `user-route-test-2`.
