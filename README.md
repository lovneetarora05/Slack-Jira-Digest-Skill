# Slack to Jira Digest Skill

A Cowork skill that monitors your Slack channels, auto-creates Jira tickets for anything directed at you, and sends you a summary digest — all on autopilot.

---

## What it does

Every time it runs, it does two things:

1. **Creates Jira tickets automatically** — scans your Slack channels and DMs for messages that contain a question, request, or task directed at you (by @mention or name). For each one it finds, it creates a Jira ticket in your project so nothing falls through the cracks. It's smart about duplicates — if the same message was already ticketed in a previous run, it won't create it again.

2. **Sends you a Slack digest** — reads all your monitored channels and summarises what happened: decisions made, key information shared, open questions, blockers, and anything you should be aware of even if you weren't directly tagged. Delivered as a single Slack DM to you.

---

## How to install

1. Download the `slack-jira-digest.skill` file from this repo
2. Drop it into your skills folder:
   - **Mac:** `~/.claude/skills/`
   - **Windows:** `C:\Users\YourName\.claude\skills\`
3. Restart Cowork — the skill will be available immediately

---

## How to set it up

Once installed, just tell Cowork something like:

> "Set up a Slack digest for me"

or

> "Watch my Slack for tasks and create Jira tickets automatically"

Cowork will ask you for a few details:

| What you'll need | Where to find it |
|---|---|
| Your Slack user ID | Slack → click your avatar → Profile → ⋮ → "Copy member ID" |
| Your Jira project key | The short code on your Jira board (e.g. `LP`, `ENG`, `PROD`) |
| Your Jira hostname | e.g. `yourcompany.atlassian.net` |
| Channels to monitor | The list of Slack channels you want scanned |
| How often to run | Every 2 hours, 4 hours, daily — your choice |

Once you confirm the details, Cowork sets up a scheduled task that runs automatically at your chosen cadence. You can also run it on-demand at any time by asking "run my Slack digest now."

---

## What you'll receive

A Slack DM each run that looks like this:

```
🤖 Slack Digest - 09:00-11:15 BST

📋 New Jira Tickets Created
ENG-42 - Review Q2 campaign brief (from Alex in #squad-marketing)
ENG-43 - Sync on creative direction (from Jordan in #collab-q2)

📰 Channel Summaries
#squad-marketing-internal
Team agreed to defer non-critical reporting to next sprint. Analytics 
dashboard bug identified — fix expected EOD.

#announcements
All-hands meeting this Friday at 2pm. Benefits enrolment closes end of week.

💬 DM Summaries
Alex Chen following up on the campaign brief review request.
```

---

## Requirements

- Cowork (Claude desktop app)
- Slack connector connected in Cowork
- Jira connector connected in Cowork

---

## Tips

- **Channels to include:** Your squad channel, any pillar or cross-functional channels you're in, company announcements, and any project channels where you're actively involved. You can always update the list later in Cowork's task manager.
- **Cadence:** Every 2 hours works well for busy periods. Daily is fine if you don't need real-time coverage.
- **Jira project:** Use your personal task board if you have one, or your squad board. The skill creates tickets with a `slack-auto` label so you can easily filter them.

---

*Built with Cowork by Lovneet Singh, Cleo*
