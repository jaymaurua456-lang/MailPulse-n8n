# MailPulse-n8n

**Turn your sent Gmail job applications into an automated Google Sheets tracker — zero manual copy-pasting.**

**Tech Stack:** n8n · Gmail API · JavaScript · Google Sheets

---

## Why I Built This
Applying for internships and jobs means sending dozens of emails — and losing track of **who you emailed, when you emailed them, and what you sent**.  
**MailPulse-n8n** automates that entire headache. With one click, it pulls your sent job-related emails from Gmail, cleans and formats the timestamps in JavaScript, and logs everything neatly into Google Sheets.

---

## How It Works

```text
[ Manual Trigger ] ──► [ Gmail: Get Many ] ──► [ Code: JavaScript ] ──► [ Google Sheets: Append Row ]
                         (in:sent filter)        (Clean & Format)        (Dynamic Expressions)
```
### Workflow Preview
![MailPulse-n8n Workflow](./Screenshot%202026-12-19%20180213.png.jpg)
