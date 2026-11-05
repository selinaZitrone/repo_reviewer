# Use repo-reviewer with Claude Code in the browser

Requires a paid Claude subscription. Tested with Claude Pro.

## 1. Upload the skill

Open **Customize → Skills → Add → Upload skill**.

![Add a skill](01-add-skill.png)

Select `repo-reviewer.zip`, check that the preview shows `repo-reviewer`, and click **Upload**.

![Upload the skill ZIP](02-upload-zip.png)

## 2. Switch to Code

Click the **Code** icon (`</>`) or open [claude.ai/code](https://claude.ai/code).

![Switch to Code](03-switch-to-code.png)

## 3. Select your repository

If prompted, [connect GitHub](https://code.claude.com/docs/en/web-quickstart#connect-github).
For a private repository, install the Claude GitHub App and grant it access to that repository.

Click **Repo** below the input box and select your repository and branch.

![Select a GitHub repository](04-connect-repo.png)

## 4. Request and save the review

Send:

```text
Use the repo-reviewer skill to review this repository.
```

![Request a repository review](05-ask-question.png)

Download `REVIEW.md` if an attachment is provided. Otherwise, save the complete report
from the chat as `REVIEW.md`.

## 5. Work through the report

Address the open items. Use the same chat for follow-up questions.
