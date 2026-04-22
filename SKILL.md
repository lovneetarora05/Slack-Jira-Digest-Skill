---
name: slack-jira-digest
description: >
  Sets up and runs a personal Slack-to-Jira digest for any PM or team member. Scans monitored Slack channels and DMs for action items, questions, or tasks directed at you, auto-creates Jira tickets for each one, summarises channel activity, and delivers everything in a single Slack DM. Works both on-demand (run it now) and as a recurring scheduled task (every 2 hours, daily, etc.).

  Use this skill whenever someone asks to: set up a Slack digest, auto-create Jira tickets from Slack mentions, monitor Slack channels for action items, get a Slack summary sent to them, or any combination of the above. Also trigger if someone says things like "watch my Slack for tasks", "turn Slack messages into Jira tickets", "send me a digest of what I missed", or "schedule a Slack monitor for me".
---

## Overview

This skill automates two recurring jobs for you:

1. **Jira ticket creation** — scans Slack for messages directed at you (mentions, name references, delegated tasks) and creates a Jira ticket for each one, with deduplication so you never get duplicates across runs.
2. **Slack channel digest** — reads all your monitored channels and DMs, summarises what happened, and surfaces anything you should be aware of even if not directly addressed.

Both are delivered in a single Slack DM to you.

---

## STEP 1 — Collect configuration

When this skill is triggered interactively (not as an automated scheduled task), ask the user for the following before doing anything else. Ask in a single conversational pass rather than one question at a time.

Required:
- **Slack user ID** — find it in Slack: click your avatar → Profile → ⋮ (More) → "Copy member ID". Looks like `U06G3UGP3J8`.
- **Display name / first name** — used for name-based search (e.g. "Sarah"). Just the first name is fine.
- **Jira project key** — the short code for your personal or team board (e.g. `LP`, `ENG`, `PROD`). This is where action-item tickets will be created.
- **Jira cloud hostname** — e.g. `yourcompany.atlassian.net`.
- **Slack channels to monitor** — a list of channel names (without `#`). Suggest including squad channels, cross-functional collab channels, pillar channels, and any high-signal FYI channels.
- **Run mode** — scheduled (and at what cadence: every 2 hours, every 4 hours, daily) OR on-demand only.

Optional:
- **Jira dedup label** — the label used to mark auto-created tickets (default: `slack-auto`). Only change if their project already uses that label for something else.
- **Lookback window** — default is 2 hours 15 minutes for a 2-hour cadence (scaled up for longer cadences). The 15-minute overlap prevents messages at run boundaries from being missed; deduplication handles any overlap safely.

Once you have this information, confirm it back to the user in a short summary and ask them to approve before proceeding.

---

## STEP 2 — Choose run mode

### On-demand run
If the user wants to run immediately (or just test things), proceed directly to the two jobs below using the collected config.

### Scheduled task
If the user wants a recurring schedule, use the `schedule` skill (or `create_scheduled_task` tool directly) to set up an automated run. The scheduled task prompt must be fully self-contained — embed all config values directly into the prompt so future runs don't need to ask any questions. Use this template as the task description, filling in the user's values:

```
name: slack-jira-digest-[firstname]
description: Every [cadence]: scan Slack channels & DMs for tasks/questions directed at [NAME], create Jira tickets in [PROJECT_KEY], and send a summary digest via Slack DM.

You are an automation assistant for [FULL NAME]. Every time you run, complete two jobs: (1) create Jira tickets for actionable Slack items directed at [NAME], and (2) send a summary digest of Slack discussions via Slack DM.

## CONFIG
- Slack user ID: [SLACK_USER_ID]
- Display name: [FIRST_NAME]
- Jira project key: [PROJECT_KEY]
- Jira instance: [JIRA_HOSTNAME]
- Jira dedup label: [DEDUP_LABEL, default: slack-auto]
- Lookback window: [LOOKBACK_MINUTES] minutes (e.g. 135 for a 2-hour cadence)

Channels to monitor:
[LIST EACH CHANNEL ON ITS OWN LINE]

Also monitor any DMs or group DMs where [FIRST_NAME] has received a message in the lookback window.

## INSTRUCTIONS
Follow the slack-jira-digest skill instructions. Config values are embedded above — do not ask the user for them.
```

Tell the user: the scheduled task will run autonomously. If they ever want to change their channel list or other settings, they can edit the task in Cowork's task manager.

---

## JOB 1 — Jira ticket creation

### 1a — Compute the lookback window

Get the current UTC timestamp (via bash: `date +%s`). Subtract the lookback seconds (e.g. 8100 for 135 minutes) to get `oldest_ts`. This is the Unix timestamp used for all channel reads and search filters.

### 1b — Mention and keyword search (REQUIRED — do this before or alongside channel reads)

Run two Slack searches using `slack_search_public_and_private`. This step is critical: `slack_read_channel` only surfaces top-level messages — thread replies on older threads won't appear in channel reads. These searches catch those replies.

1. `query="<@[SLACK_USER_ID]> after:YYYY-MM-DD"` with `after` set to `oldest_ts`. Catches any @mention of the user in any channel or thread.
2. `query="[FIRST_NAME] after:YYYY-MM-DD"` with the same `after`. Catches name references without a formal @mention.

For each matching message:
- If it's a thread reply, call `slack_read_thread` on the parent message to get full context.
- Evaluate against the ticket criteria in 1c.

### 1c — Ticket criteria

A message warrants a Jira ticket if it contains any of:
- A direct question addressed to the user
- A request or action item directed at the user ("can you...", "please...", "take a look at...", "@[name] to action")
- A task explicitly assigned or delegated to the user

When in doubt, create the ticket — it's easier to close an unnecessary ticket than to recover a missed action item.

Before creating any ticket, fetch existing tickets with the dedup label (JQL: `project = [PROJECT_KEY] AND labels = "[DEDUP_LABEL]" ORDER BY created DESC`) and check whether the same Slack message has already been ticketed by permalink or content match.

For each net-new ticket, create a Jira issue with:
- **Summary**: concise one-line description of the task or question
- **Issue type**: Task
- **Label**: the configured dedup label
- **Description**: original message text, sender's name, channel, Slack permalink, and any relevant thread context

Run the dedup check once and reuse the results — don't make repeated Jira API calls for each candidate message.

---

## JOB 2 — Slack channel digest

For each configured channel:
1. Resolve the channel ID if not already known — use `slack_search_channels` by name.
2. Read messages since `oldest_ts` using `slack_read_channel` with the `oldest` parameter.
3. If there are messages, summarise what happened. Focus on:
   - Decisions made
   - Key information shared
   - Open questions or blockers
   - Anything the user should be aware of, even if not directly addressed
4. Skip channels with no activity in the window.

Also check DMs: search for messages sent to the user in the lookback window using `to:<@[SLACK_USER_ID]>` or by reading recent DM channels directly.

Thread replies surfaced by the Step 1b search that add material context to ongoing threads should be incorporated here, since channel reads miss them.

---

## DELIVERY

Send a single Slack DM to the user (their Slack user ID) with this structure. Use single-asterisk `*bold*` (not double-asterisk), avoid em dashes, and keep URLs as plain text — inline markdown links can cause Slack block validation errors.

```
:robot_face: *Slack Digest - [HH:MM-HH:MM TZ]*

*:clipboard: New Jira Tickets Created*
[ticket number, title, channel/sender for each. "None this round." if none.]

*:newspaper: Channel Summaries*
[For each active channel: bold channel name, then a short paragraph. Skip inactive channels.]

*:speech_balloon: DM Summaries*
[Brief summary of any DM threads with activity. "None." if none.]
```

---

## CONSTRAINTS

- Do not mark any Slack messages as read.
- Only send messages to the user's own DM — never post to channels.
- Do not create tickets for general FYI messages not directed at the user.
- Do not create duplicate Jira tickets (enforced by the dedup label check).
- The lookback overlap (e.g. 135 min for a 2-hour cadence) is intentional — rely on Jira dedup rather than trimming the window.
- If a connector (Jira or Slack) is unavailable or needs re-authentication, note it clearly in the relevant digest section rather than failing silently.
