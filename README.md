Daily Weather and Task Digest
An automated daily briefing built with n8n, Open-Meteo, Google Sheets,
Gmail, and Telegram. The workflow retrieves a one-day weather
forecast, combines it with tasks stored in Google Sheets, and sends a
personalized digest through Telegram and email.
Overview
The Daily Weather workflow brings two useful pieces of information into
one message: the day's weather forecast and a list of tasks. It runs on
a schedule, retrieves weather data from the Open-Meteo API, reads tasks
from a Google Sheets worksheet, formats a greeting and digest using
JavaScript, and delivers the message through Telegram and Gmail.
Features
- Scheduled Automation -- Configured to run daily at 7:00 PM.
- Weather Forecast Retrieval -- Uses the Open-Meteo Forecast API
  to retrieve the day's minimum and maximum temperatures and maximum
  precipitation probability.
- Google Sheets Task Integration -- Reads task entries from a
  worksheet named Tasks.
- Dynamic Greeting -- Generates a greeting based on the execution
  hour: Good morning, Good afternoon, or Good evening.
- Task Summary -- Lists tasks from the Task column, or displays
  "No tasks today" when no task entries are found.
- Telegram Delivery -- Sends the daily digest to a configured
  Telegram chat.
- Email Delivery -- Sends the same digest through Gmail.
Technologies Used
  Technology       Purpose
  n8n              Workflow automation and orchestration
Open-Meteo API   Daily weather forecast data
Google Sheets    Task storage and retrieval
JavaScript       Builds the greeting and digest message
Telegram         Delivers the digest as a chat message
Gmail            Delivers the digest by email
How It Works
1. Schedule Trigger -- Starts the workflow at the configured hour
   (7:00 PM).
2. Get Weather -- Makes an HTTP request to Open-Meteo for a one-day
   forecast, including:
   - Minimum temperature (temperature_2m_min)
   - Maximum temperature (temperature_2m_max)
   - Maximum precipitation probability
     (precipitation_probability_max)
3. Get Tasks from Google Sheets -- Reads rows from the Tasks
   worksheet.
4. Build Daily Digest -- A JavaScript Code node:
   - Reads the weather response.
   - Chooses a greeting based on the current hour.
   - Collects non-empty values from the Task column.
   - Uses "No tasks today 🎉" if no tasks are found.
   - Combines the information into one message.
5. Send Telegram Message -- Sends the formatted digest to the
   configured Telegram chat.
6. Send Email -- Sends the same digest using Gmail.
Workflow Architecture
Schedule Trigger (7:00 PM)
          |
          v
      Get Weather
          |
          v
 Get Tasks from Google Sheets
          |
          v
  Build Daily Digest (JavaScript)
          |
          +----------------------+
          |                      |
          v                      v
 Send Telegram Message      Send Gmail
Example Digest
Good evening! 👋

🌡 Today: 21°C to 30°C
🌧 Rain chance: 60%

📝 Your tasks:
• Prepare project report
• Review client messages
• Update task tracker
The values above are illustrative; actual weather values and tasks come
from the API response and spreadsheet.
Setup and Configuration
Requirements
- An n8n instance (cloud or self-hosted).
- An Open-Meteo API connection (the workflow uses the public forecast
  endpoint).
- A Google account and Google Sheets document.
- A Telegram bot and destination chat.
- A Gmail account connected to n8n.
Import the Workflow
1. Download the workflow JSON file from this repository.
2. Open your n8n instance.
3. Go to Workflows and choose Import from File.
4. Select the Daily Weather.json file.
5. Reconnect or select your own Google Sheets, Telegram, and Gmail
   credentials.
6. Confirm the spreadsheet and worksheet settings.
7. Review the weather API coordinates and schedule settings.
8. Test the workflow manually before activating it.
Configure Google Sheets
Create a spreadsheet with a worksheet named Tasks. Add a column with
the exact header:
Task
  Prepare project report
Review client messages
Update task tracker

The Code node reads values from the Task column. Rows without a task
value are ignored.
Configure the Weather Location
The HTTP Request node currently uses fixed coordinates in its Open-Meteo
URL:
latitude=7.025
longitude=124.592
Replace these coordinates with the latitude and longitude of the
location you want to monitor. The request uses timezone=auto and
requests one forecast day.
Configure the Schedule
The Schedule Trigger is configured for 7:00 PM. The workflow
timezone is set to Asia/Taipei (UTC+8).

Adjust the schedule and workflow timezone if you want the digest
delivered at a different local time.
Configure Delivery
- Telegram: Select your Telegram credentials and destination chat.
- Gmail: Select your Gmail credentials and confirm the recipient
  address and subject.
The current email subject is Your Morning Digest, although the
workflow is scheduled for 7:00 PM. Consider changing it to
Your Daily Weather & Task Digest or adjusting the schedule if a
morning briefing is intended.
Testing Checklist
  Test                                Expected Result
  Run the workflow manually           Weather and task data are retrieved

  Weather API responds successfully   Minimum/maximum temperature and
rain probability are available

  Tasks exist in the sheet            Each non-empty task is included in
the digest

  No task entries exist               Message displays "No tasks today
🎉"

  Run during morning hours            Greeting is "Good morning"

  Run during afternoon hours          Greeting is "Good afternoon"

  Run during evening hours            Greeting is "Good evening"

  Telegram node succeeds              Digest arrives in the configured
Telegram chat
Gmail node succeeds                 Digest arrives at the configured
email address
Important Notes and Recommended Improvements
The exported workflow shows the following configuration and potential
improvements:
1. Workflow is currently inactive -- The JSON has active: false.
   Activate it in n8n after testing.
2. Evening schedule and email subject -- The schedule is set to
   7:00 PM, while the Gmail subject says Your Morning Digest. Update
   one so they match.
3. Task recurrence -- The Google Sheets node reads rows from the
   Tasks worksheet without a date or completion-status filter. Unless
   the sheet is updated or tasks are filtered, the same task rows may
   appear in every daily digest.
4. Weather location is fixed -- The API request uses hard-coded
   coordinates. Change them to the intended location or make them
   configurable.
5. Forecast versus current conditions -- The API request retrieves
   a daily forecast, not live current weather conditions. The digest
   should be described as a daily forecast.
6. Error handling -- Consider adding an error path or notification
   for failed API requests, Google Sheets reads, or message delivery.
7. Weather data validation -- Add checks for missing or unavailable
   forecast values before building the message.
8. Digest date -- Consider including the forecast date in the
   message so recipients can identify which day the briefing covers.
Use Cases
- Personal daily planning.
- Freelancers organizing daily priorities.
- Remote workers tracking tasks and weather before starting the day.
- Small teams sharing a daily task and weather briefing.
- Anyone who wants a scheduled reminder delivered through both email
  and Telegram.
Project Status
Implemented in the exported workflow: - Scheduled trigger at 7:00
PM - One-day weather forecast retrieval through Open-Meteo - Google
Sheets task retrieval - Dynamic greeting and digest generation with
JavaScript - Telegram message delivery - Gmail delivery

Before production use: Reconnect credentials, verify the location
and recipient settings, resolve the schedule/subject mismatch, test the
workflow, and activate it.
Conclusion
The Daily Weather and Task Digest demonstrates how workflow automation
can combine external data and personal task tracking into a simple daily
briefing. By integrating n8n, Open-Meteo, Google Sheets, Telegram, and
Gmail, it reduces the need to check multiple apps and delivers useful
information through channels that are easy to access.

Built with n8n + Open-Meteo + Google Sheets + JavaScript + Telegram +
Gmail.
