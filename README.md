# Daily Weather and Task Digest

An n8n workflow that sends a short morning message with today's weather and your task list, to Telegram or by email.

> **Status:** working project, built to practice schedules, API calls, and message formatting in n8n.

![Workflow canvas](docs/workflow.png)

## What it does

Every morning at a set time, the workflow:

1. Gets the weather for your city
2. Reads today's tasks from a Google Sheet
3. Builds one short, readable message
4. Sends it to Telegram or by email, whichever you choose

## Example message

```
☀️ Good morning!

Weather in YOUR-CITY
Partly cloudy, 29°C (feels like 33°C). Chance of rain: 20%.

Today's tasks
• Reply to client emails
• Update the weekly report
• Gym at 6 PM
```

## How it works

```mermaid
flowchart LR
  A["Schedule Trigger<br/>every morning"] --> B["Get weather"]
  A --> C["Get tasks<br/>Google Sheets"]
  B --> D["Merge"]
  C --> D
  D --> E["Code<br/>build the message"]
  E --> F{"Channel"}
  F --> G["Telegram"]
  F --> H["Gmail"]
```

## Nodes used

| Node | Purpose |
|---|---|
| Schedule Trigger | Runs every morning (set the timezone to your own) |
| Weather (OpenWeatherMap or HTTP Request) | Gets today's forecast for your city |
| Google Sheets | Reads the tasks that are due today and not done |
| Merge | Combines the weather and the tasks into one item |
| Code | Formats the message text |
| Telegram and Gmail | Deliver the digest |

## Setup

1. **Credentials in n8n:** a weather API key, Google Sheets OAuth2, a Telegram bot (create it with @BotFather and get your chat ID), and Gmail OAuth2 if you want email.
2. **Google Sheet:** a tab named `Tasks` with the columns `task`, `due`, and `done`. Store `due` as plain text in `YYYY-MM-DD` format.
3. **Settings to change:** your city, the send time, and the channel (Telegram, email, or both).
4. **Import:** in n8n choose **Workflows → ⋯ → Import from file** and select `workflow.json`, then select your own credentials on each node.

## Test and activate

1. Click **Execute workflow** and check that the message arrives.
2. Add a task due today and confirm it appears. Mark it `done` and confirm it disappears.
3. In the workflow settings, set the **Timezone** (for example `Asia/Manila`), then turn the workflow **Active**.

## Troubleshooting

| Problem | Likely cause |
|---|---|
| No tasks in the message | The `due` dates aren't plain text `YYYY-MM-DD`, or every task is marked done |
| The workflow stops after Google Sheets | Turn on **Always Output Data** for that node, so an empty tab doesn't end the run |
| The message arrives at the wrong hour | The workflow timezone isn't set |
| Telegram says "chat not found" | Send your bot a message first, then use your own chat ID |

## Ideas for next steps

- [ ] Add an umbrella reminder when the chance of rain is high
- [ ] Include today's calendar events
- [ ] Send a short evening summary of what was finished

## What this project shows

- Scheduled automation with timezone handling
- Calling an external API and merging data from two sources
- Formatting data into a readable message and delivering it on more than one channel

## Author

Built by **Rajahmuden Dalaten**, Data x AI Automation Specialist.
