# Test the user routes for repo-reviewer

Complete one route before starting the next. Check each account when you reach it.
Use an existing subscription or free allowance; keep additional spending disabled.

## Prepare the skill and fixtures

1. The description in `tools/skill_template.md` has been shortened to fit Claude's
   documented 200-character limit. Continue with building and packaging below.

2. From this project's root, build and package:

   ```text
   python tools/dev_check.py --version user-route-test-1
   python -c "import shutil; shutil.make_archive('build/repo-reviewer-user-route-test-1', 'zip', 'build', 'repo-reviewer')"
   python -c "import shutil; shutil.make_archive('build/fixture-a', 'zip', 'tests/manual/fixtures/03-ready')"
   python -c "import shutil; shutil.make_archive('build/fixture-b', 'zip', 'tests/manual/fixtures/01-clear-failures')"
   ```

   These commands do not execute fixture code. Keep the same bundles for every route.

3. Use neutral names: `fixture-a` is `03-ready`; `fixture-b` is
   `01-clear-failures`. Keep expectations and this plan out of the tested sessions.
4. When first needed for a GitHub route, create public `fixture-a` and private
   `fixture-b` repositories. Upload exactly the fixture contents, with no generated
   README, licence, or ignore file. Record the commits.
5. Choose one small real repository from `PLAN.md`, at a fixed commit, for testing
   free usage. Use only repositories intended for publication, without known
   confidential content.

## Use the same test for each route

1. Start a fresh session on the fixture repository, or upload/extract its ZIP for
   the local and upload routes. Check available setup settings before launch.
   Do not enable target setup scripts, tests, or dependency installation.
2. Send:

   ```text
   Use the repo-reviewer skill to review this repository.
   ```

3. Follow normal permission prompts. Check the activity log afterward: did the skill
   load, and did its bundled collector actually run? Do not run the collector separately.
4. Save the complete report and activity log. Record where the report ended up:
   local file, download, chat, branch, or pull request.
5. Inspect changes: separate skill files and branches you added during installation
   from changes made by the AI during review.
6. Read `tests/manual/expectations.md` afterward for a broad sanity check. Check that
   all 58 checks are accounted for, including manual to-dos; its reference to 56 is
   outdated. No deterministic baseline comparison is needed.
7. Repeat on the other fixture in a fresh session. Then test the real repository on
   working free routes and record usage consumed.
8. If invocation fails, retry once using the tool's explicit skill command. Record
   the first failure and the retry separately.

Stop if the platform executes target code or installs its dependencies; save the
logs and record this as a route limitation. The fixtures have no setup scripts or
hooks, but `fixture-a` has a dependency file that may trigger automatic installation.

Known contamination findings are tool bugs, not route failures: installing the
skill inside a repository can make it flag its own code. Add new bugs to
`BACKLOG.md`; do not fix them during this comparison.

## 1. Local agent

Use a machine where local AI agents are permitted. Choose one agent for this round.

1. Check its account and available usage. Confirm Python is installed.
2. Extract the complete `repo-reviewer/` skill folder into its personal location:

   | Agent | Personal skill folder |
   |---|---|
   | Claude Code | `~/.claude/skills/repo-reviewer/` |
   | Codex | `~/.agents/skills/repo-reviewer/` |
   | Copilot CLI | `~/.copilot/skills/repo-reviewer/` |

3. Extract each fixture ZIP into a separate folder named `fixture-a` or `fixture-b`,
   or clone the corresponding fixture repositories if already available.
4. Open the fixture folder in the agent and run the common test.
5. Save `REVIEW.md` before changing fixtures. This installation should not add skill
   files to the reviewed folder.
6. Record the result before moving to Codespaces.

## 2. Codespaces + Copilot CLI

1. Sign in to GitHub. Record the actual Copilot plan, remaining AI allowance, and
   Codespaces allowance. Create the public/private fixture repositories if needed.
2. Open a Codespace **directly on the fixture repository**, using the browser.
   Inspect its setup log; do not follow instructions to install target dependencies.
3. Upload the skill ZIP through the browser file explorer. Extract `repo-reviewer/`
   into `~/.copilot/skills/` inside the Codespace, outside the repository.
4. In the remote terminal, check `python --version` and `copilot --version`.
   [Install Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli)
   there if needed. Start `copilot` from the repository root and use `/login` if prompted.
5. Run the common test and download `REVIEW.md` through the browser file explorer.
6. Repeat for the private fixture in its own Codespace. Install the personal skill
   there too; a laptop installation does not supply it.
7. For Free/Student usage, test the real repository. Record Copilot credits separately
   from Codespaces compute.
8. Save results, stop the Codespaces, and delete disposable ones after saving outputs.

## 3. Copilot cloud — Student account

1. Sign in with an actual Student account. Confirm activation, credits, and cloud-agent
   access. A researcher/Pro account does not establish Student support.
2. On the fixture repository, create a test branch. Add and commit the complete
   generated skill at `.agents/skills/repo-reviewer/`.
3. Start a cloud task on that repository and branch. Confirm that it checked out the
   branch containing the skill. Record cloud sandbox versus Actions-based execution.
4. Send the common prompt. Save the returned branch, pull request, or report.
   On a public repository, a report committed to a branch is public too.
5. Repeat on the private fixture, then the real repository if the fixtures work.
   Decide whether public report delivery is acceptable before using a real public repo.
6. Record usage, setup effort, repository changes, and report visibility.

If Student access is unavailable, mark this route **Not tested** and move on.

## 4. Claude Free — ZIP upload

1. Confirm the account is actually Free. Enable code execution/file creation.
2. Upload `repo-reviewer-user-route-test-1.zip` as a custom skill and enable it.
3. Start a fresh chat, upload `fixture-a.zip`, and send the common prompt.
4. Check that the archive was fully accessible, the skill loaded, and the collector
   ran in Claude's cloud environment. Save the complete report as a download or chat.
5. Repeat with `fixture-b.zip` in a fresh chat. This tests private-origin files by
   upload, not a private GitHub connection.
6. If both work, upload a ZIP of the real repository and repeat. Preserve hidden files;
   note any omitted LFS or submodule content.
7. Record upload problems, usage consumed, interruptions, and whether an upgrade or
   usage reset was needed. Do not substitute a prompt-only review if skill loading fails.

## 5. One existing paid cloud plan

Choose Claude Code or Codex for this round.

### Claude Code Cloud

1. Confirm cloud access on the existing paid plan.
2. Upload and enable the skill ZIP in the Claude account.
3. Select the fixture repository and start a browser cloud session. Send the common
   prompt. Account-uploaded skills avoid adding reviewer files to the repository.
4. If account skill loading fails, record it. For the one retry, commit the same
   bundle at `.claude/skills/repo-reviewer/` on a test branch and select it in an
   ordinary cloud session. Repository skills do not load in project cloud threads.
5. Save the report wherever returned; record any branch/PR publication.
6. Repeat on the private fixture. Record setup behaviour and changes.

### Codex Cloud

1. Confirm cloud access on the existing paid plan.
2. Create a test branch in the fixture repository. Add and commit the generated
   skill at `.agents/skills/repo-reviewer/`.
3. Select that repository and prepare its cloud environment. Inspect setup commands
   before running them; stop if target execution or dependency installation is unavoidable.
4. Start a cloud task from the branch containing the skill and send the common prompt.
5. Save the report wherever returned; record any branch/PR publication.
6. Repeat on the private fixture. Record setup behaviour and changes.

A real-repository review is optional for the paid route.

## Record before moving to the next route

Save the report and activity log, plus these notes:

```text
Route / agent / account plan:
Skill version / target commit or ZIP:
Setup time / normal steps / workaround or retry:
Skill loaded / collector execution observed:
Complete report returned / location / public or private:
Installation changes / AI changes / branch or PR:
Automatic setup or dependency installation:
Usage consumed / real repository fit within free limits:
Result: completed / incomplete / not tested
Limitations / tool bugs:
```

Keep route completion separate from tool bugs and boundary problems. A downloaded
report with a known contamination false alarm can establish that the route works;
automatic target execution still needs to be recorded as a boundary problem.
