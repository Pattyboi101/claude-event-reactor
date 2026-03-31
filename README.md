# claude-event-reactor

Event-driven reactor for Claude Code agents. Watches your production database for new events (signups, claims, traffic spikes, errors) and triggers notifications or actions automatically.

## The Problem

Your AI agents check production manually every hour. By the time you notice a new user signed up, it's been 3 hours. This tool turns polling into real-time reactions.

## How It Works

```
Production DB → Event Reactor → Notification (Telegram/Slack/webhook)
                     ↓
              Orchestra dispatch (optional)
```

Polls your database at a configurable interval. When something new happens (a signup, a claim, a traffic spike), it notifies you immediately and optionally triggers an action.

## Quick Start

```bash
# Single check
python3 event_reactor.py

# Watch mode (polls every 60s)
python3 event_reactor.py --watch

# Custom interval
python3 event_reactor.py --watch --interval 30
```

## What It Detects

| Event | How | Default Threshold |
|-------|-----|-------------------|
| New signups | Queries users table | Any new user |
| Tool claims | Queries claim tokens | Any used token |
| Traffic spikes | Hourly page view count | 3x average |
| Search spikes | Hourly search count | 3x average |

## State Persistence

The reactor saves state to `.orchestra/reactor_state.json` so it doesn't re-alert on the same events after a restart.

## Customization

Edit the `check_*` functions to query YOUR database schema. The pattern is:
1. Query for recent events
2. Compare against known state
3. If new → add to events list
4. Reactor notifies and logs

Built for [IndieStack](https://indiestack.ai) using [claude-orchestra](https://github.com/Pattyboi101/claude-orchestra). MIT License.
