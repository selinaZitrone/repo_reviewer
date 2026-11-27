# Use repo-reviewer in Claude chat

Works with a free Claude account.

## 1. Upload the skill

Open **Customize → Skills → Add → Upload skill**.

![Add a skill](../claude-paid/01-add-skill.png)

Select `repo-reviewer.zip`, check that the preview shows `repo-reviewer`, and click **Upload**.
Ensure the skill is enabled.

![Upload the skill ZIP](../claude-paid/02-upload-zip.png)

## 2. Upload your repository and request a review

Create a ZIP of your repository. Start a new regular Claude chat, attach the ZIP, and send:

```text
Use the repo-reviewer skill to review this repository.
```

![Upload the repository ZIP and request a review](01-add-zip-and-ask.png)

## 3. Save and use the report

Download `REVIEW.md` if an attachment is provided. Otherwise, save the complete report
from the chat as `REVIEW.md`.

Address the open items. Use the same chat for follow-up questions.
