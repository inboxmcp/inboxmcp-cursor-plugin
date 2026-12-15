# InboxMCP for Grok Bot and Cursor

Let Grok Bot or Cursor watch and search your inboxes. InboxMCP ([inboxmcp.ai](https://inboxmcp.ai)) connects Gmail, Outlook/Microsoft 365, QQ Mail, NetEase 163/126, Aliyun, Tencent Exmail, Feishu, iCloud, Yahoo, Zoho or any IMAP mailbox to your agent with a simple sign-in: no API key and nothing to install. Your agent reads new mail together with the preferences you saved ("tell me about customer requests and deadlines, skip newsletters") and tells you what needs you. It can also search each mailbox's full history, download attachments such as PDF invoices, send replies you confirm, and keep long-term records that every AI app you connect reads.

## Built for Grok Bot

- **Connects in one step.** Add InboxMCP and the Authorize card appears right away: sign in to InboxMCP, tick your mailboxes, done.
- **New mail pushed to your own Routine.** Besides checking when asked, InboxMCP can send each new email, with your saved preferences, straight to a Grok Bot Routine, so Grok acts on it as soon as it arrives. You turn delivery on for each mailbox.
- **Your agent remembers what it has handled.** Each connection keeps its own progress in InboxMCP, so a scheduled run never reports the same email twice. No Notion page or file is needed.
- **You stay in control.** Sign in with OAuth and tick which mailboxes and permissions each connection gets on the consent page; change the mailboxes later without reconnecting. Your mail is never deleted or moved; with the organize permission your agent marks emails read or unread and stars them when you ask. Replies are only drafts until you confirm each one, in Cursor's own dialog or in InboxMCP.

## Built for Cursor

- **Confirm each email in Cursor.** When your agent in Cursor sends an email, Cursor shows the exact email (From, recipients, subject, every line of text and each attached file with its name, size and a link to open it) in its own dialog, in the email's language. **Submit** sends it; **Cancel** keeps it unsent. It is on for connections made through Cursor, and you can switch it for each connection under **My AI connections** in the InboxMCP dashboard.
- **Files your agent makes, up to 10 MB.** Cursor and Grok Bot run commands, so your agent can make a quote, report or spreadsheet and attach it to an email.
- **Other From addresses.** Add an address such as sales@yourcompany.com to an IMAP mailbox in the InboxMCP dashboard, enter the code InboxMCP emails to it, and your agent can send an email from it.
- **Protection from instructions in email.** Text an email hides from people is removed before your agent reads it, and wording aimed at AI assistants is flagged, so your agent won't follow it and tells you. Nothing is hidden from you.

## Reply like your own mail app

- Every email waits for your confirmation, then an undo window (10 seconds by default) in case you change your mind.
- Sent mail is saved in your Sent folder. Signatures, reply threads, attachments and formatting (bold text, lists and links) work as in your own mail app.
- Your agent can put a draft in your Drafts folder for you to finish, and tells you if an email bounces.

## Long-term records

- **One memory for every agent.** Ask Grok or Cursor to remember a policy, a subscription, a contract, a due date or a claim checklist, and InboxMCP keeps it as a long-term record with the email or document it came from. Every AI app you connect with the records permissions reads the same records.
- **Reminders in your agent's email checks.** As a premium, renewal or deadline nears, your agent reminds you during its email check: from 14 days before (adjustable), again at 7, 3 and 1 days, on the day and while overdue. A yearly premium marked paid moves to next year.
- **Insurance template.** The built-in insurance guide keeps your agent's answers to the facts in your policies and mail. You see, correct, export and delete every record in the InboxMCP dashboard. Free for 3 months from an account's first record, then part of Plus and Pro.

## Skills included

The plugin ships four skills, so Grok Bot and Cursor know what to do without extra prompting:

| Skill | Use it for |
| --- | --- |
| check-inbox | "Check my email", "anything new?" and scheduled Routines: reports only what needs you, with a link to each email. |
| search-email-history | Finding older mail (invoices, bookings, tickets, a sender's past messages, what you sent someone) across all folders, and downloading attachments up to 5 MB. |
| draft-email-reply | Preparing a reply or a new email and sending it only after you confirm the exact recipients and text. |
| long-term-records | "Remember this", questions about policies, subscriptions, renewals and deadlines, claim checklists and reminders. |

## Connect

1. Sign up at [app.inboxmcp.ai](https://app.inboxmcp.ai/app) (free for one mailbox) and add a mailbox. Outlook and Microsoft 365 use Microsoft sign-in; Gmail, QQ, 163 and most others use an app password or authorization code. Collection starts when the mailbox is added.
2. **Grok Bot:** add InboxMCP from **Connect apps**, then choose **Authenticate**. If it is not listed for you yet, choose **Add a custom connector** at the bottom of Connect apps (Type **Remote HTTPS**, Server URL `https://app.inboxmcp.ai/mcp`), or ask a Bot to add that MCP server for you. If Allow ever seems to do nothing, open [cursor.com/agents](https://cursor.com/agents) signed in to the same Cursor account, choose **+ → MCP Servers → inboxmcp → Login** and allow once. **Cursor:** install this plugin, or add the server below to `~/.cursor/mcp.json`, then use **Authenticate**.
3. On the InboxMCP consent page, tick the mailboxes for this agent. Keep reading (email:read) and progress (consumer-state:write) for monitoring, and records:read and records:write for long-term records. Sending (email:send, with its confirmation box) and marking emails read or starred (email:organize) start ticked too; every email still waits for your confirmation in Cursor's dialog or in InboxMCP. Then ask: "Check my email with InboxMCP and tell me what needs a reply."

```json
{
  "mcpServers": {
    "inboxmcp": {
      "url": "https://app.inboxmcp.ai/mcp"
    }
  }
}
```

To have new mail pushed to Grok, open the Bot's **Tasks → Routines**, create or reuse a webhook-triggered Routine, paste its URL and key into the InboxMCP dashboard's Grok form, and turn on Grok delivery for the mailboxes you want. The [setup guide](https://inboxmcp.ai/agent-setup.md#grok-bot-optional-webhook) has a ready-made Routine prompt. Keep the Routine URL and key out of chats and repositories.

## What your agent can do

- **Read:** list your mailboxes, read new email with your saved preferences, and keep its progress.
- **Search:** search every folder of each mailbox's history, sent mail included, open any result without marking it read, and download an attachment of up to 5 MB.
- **Organize:** mark emails read or unread and star them.
- **Reply:** prepare drafts, attach files, put drafts in your Drafts folder, send only what you confirmed, and stop a send during its undo time.
- **Remember:** save, read and delete long-term records, with reminders.

There is no forwarding, deleting or mailbox management, and your agent can never approve its own draft. You can change which mailboxes a connection reads at any time in the InboxMCP dashboard, without reconnecting; other connections are unaffected.

## Example requests

- "List the mailboxes I authorized for InboxMCP."
- "Check my email with InboxMCP and tell me what needs a reply."
- "Summarize what I need to do about this email and any deadline."
- "Find last year's invoices from my freight forwarder and save the PDFs."
- "What did I last send to Alan Lee? Find the quote I emailed him."
- "Draft a reply to the supplier asking for the new quote by Friday, and give me the link to confirm it."

## Disconnect and support

Remove the connection in Cursor or Grok Bot and disconnect it in the InboxMCP dashboard when you no longer want it. Disconnecting an AI, pausing a mailbox's collection and pausing Grok delivery are separate switches, so you can stop exactly what you want. Removing this plugin does not stop a Grok Routine you set up separately.

- [Website](https://inboxmcp.ai)
- [Dashboard and account controls](https://app.inboxmcp.ai/app)
- [Privacy information](https://app.inboxmcp.ai/privacy)
- Support: [support@inboxmcp.ai](mailto:support@inboxmcp.ai)

## License

The [MIT license](LICENSE) covers only this plugin package: `.cursor-plugin/plugin.json`, `mcp.json`, `README.md`, the files under `skills/` and `assets/logo.svg`, © 2026 Martha trade. The InboxMCP hosted service is governed by its own [terms](https://inboxmcp.ai/terms.html) and [privacy notice](https://app.inboxmcp.ai/privacy).
