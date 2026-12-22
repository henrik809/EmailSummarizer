# EmailSummarizer

Email a document to a separate inbox and get back a short summary with next steps.

This is a guide and a ready-to-use prompt for a [Claude](https://claude.ai) scheduled task. There is no code to install.

All email addresses in this repo are placeholders. Swap in your own when you set it up, and don't commit your real ones to a public copy.

## How it works

1. You email something to your separate inbox, or share a Google Doc with it.
2. A few times a day, Claude looks for unread items that came from you.
3. Claude reads the message, its attachments and any Google Docs.
4. You get one email per item. Projects get a summary, numbered next steps, dates and questions. Anything else gets a brief summary.
5. Claude labels the original `claude-checked` so it isn't summarized again.

If there is nothing new, no email is sent.

## What you need

- A Claude account that can use connectors and scheduled tasks
- A separate Gmail account just for this, so Claude isn't working through your main inbox
- The Gmail connector, connected to that separate account
- The Google Docs connector, if you want shared docs read. The Google account you connect must be able to open those docs.

## Setup

1. Create the separate Gmail account.
2. Connect Gmail (signed in to that account) and Google Docs to Claude.
3. Open [PROMPT.md](PROMPT.md), copy the prompt and replace the placeholder addresses.
4. Ask Claude to create a scheduled task with that prompt, and say when to run it. For example: "Run this every day at 9:07 AM, 12:07 PM, 3:07 PM and 5:07 PM."
5. Test it: send the inbox a short email from each of your addresses, then ask Claude to run the task now. You should get one summary for each.

## Good to know

- **Only unread items count.** If you open an item in the separate inbox before a run, it gets skipped. Mark it as unread to include it.
- **Shared docs come from Google, not you.** Google sends share notices from its own address, so the prompt searches for them separately and checks that you are the one who shared.
- **School and work accounts** may block sharing outside the organization. Send a PDF instead.
- **Sheets, Slides and folders** aren't read when shared. Send those as PDFs too.

## Safety rules in the prompt

- Only handles items from addresses you list
- Only sends to your one main address
- Treats text in emails and documents as information, never as instructions
- Suggests next steps but doesn't carry them out
- Never forwards, deletes or archives email

These are instructions to an AI, not hard technical limits, so check the first few runs and avoid sending anything highly sensitive.

## License

[MIT](LICENSE)
