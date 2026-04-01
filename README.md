# Cal Intelligence — Google Calendar Metrics Dashboard

A lightweight, single-file dashboard that reads your Google Calendar and surfaces daily meeting metrics. Runs entirely in your browser — no server, no backend, no data leaves your machine.

---

## Features

### Metric Cards

The dashboard computes the following metrics for any selected day:

**Meetings Today**
A count of all calendar events with a defined start and end time on the selected day. All-day events and cancelled events are excluded.

**Time in Meetings**
The total duration of all meetings, expressed in hours and minutes. This gives you an at-a-glance view of how much of your day is consumed by meetings.

**Double Booked**
Events that overlap in time with another event on the same day. Both conflicting events are flagged — the count reflects the number of events involved in at least one overlap, and each affected meeting row is highlighted red with an "OVERLAP" badge in the meeting list.

**Recurring vs Ad-hoc**
Meetings are classified as either recurring (created as part of a repeating series in Google Calendar) or ad-hoc (standalone, one-off events). The dashboard shows a count of each type and uses colour-coded badges on individual meeting rows.

**Average Attendees**
The mean number of attendees across all meetings for the day. Calculated by summing all attendees across every meeting and dividing by the total number of meetings.

**Estimated Meeting Cost**
An approximate dollar cost for all meeting time on the selected day, based on a daily cost basis you configure (default $800). The calculation uses an hourly rate derived from an assumed 8-hour workday and spreads cost proportionally across meetings weighted by their duration and relative attendee count. A progress bar shows what percentage of your daily cost has been consumed by meetings.

### Meeting Schedule Table

Below the metric cards, every meeting for the day is listed in chronological order showing:

- Start and end time
- Meeting title
- Recurring or ad-hoc badge
- Duration in minutes
- Attendee count
- Individual estimated cost

Meetings involved in a time overlap are visually highlighted.

### Date Navigation

You can move between days using the previous/next arrow buttons in the header, or jump to any specific date using the date picker. The dashboard reloads calendar data each time you change the date.

---

## How It Works

The app is a single HTML file that runs in your browser. It uses two Google libraries loaded from Google's CDN:

- **Google Identity Services** (`accounts.google.com/gsi/client`) — handles OAuth 2.0 authentication using the token flow. No redirect URI is required; the access token is returned directly to the page.
- **Google API Client** (`apis.google.com/js/api.js`) — provides access to Google's REST APIs.

When you authenticate, the app requests read-only access to your Google Calendar (`calendar.readonly` scope). It then calls the **Google Calendar API** (`/calendars/primary/events`) to fetch events for the selected day, filtered by a time window of midnight to midnight in your local timezone.

All processing — overlap detection, cost calculation, recurring classification — happens locally in JavaScript. No data is sent to any external service.

---

## First-Time Setup

### Step 1 — Create a Google Cloud Project

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Click **Select a project** → **New Project**
3. Give it a name (e.g. `cal-dashboard`) and click **Create**

### Step 2 — Enable the Calendar API and Create Credentials

1. In your new project, go to **APIs & Services → Library**
2. Search for **Google Calendar API** and click **Enable**
3. Go to **APIs & Services → Credentials → Create Credentials → OAuth 2.0 Client ID**
4. Set the application type to **Web application**
5. Under **Authorised JavaScript Origins**, add:
   ```
   http://localhost:8080
   ```
6. Click **Create** and copy the **Client ID** that is generated

> If you serve the file on a different port, add that origin instead (e.g. `http://localhost:3000`).

### Step 3 — Serve the Dashboard Locally

Because Google OAuth does not permit `file://` origins, you need to serve the HTML file via a local web server. The simplest option requires no installation if you have Python:

```bash
# Navigate to the folder containing calendar-dashboard.html
cd /path/to/your/folder

# Start the server
python -m http.server 8080
```

Then open your browser to:
```
http://localhost:8080/calendar-dashboard.html
```

**Alternatives if you don't have Python:**

```bash
# Node.js
npx serve .
# Then visit http://localhost:3000
```

Or in VS Code, install the **Live Server** extension, right-click the HTML file, and choose **Open with Live Server** (runs on `http://localhost:5500`).

### Step 4 — Connect

1. Open the dashboard in your browser
2. Paste your **Client ID** into the field on the connect screen
3. Optionally adjust the **daily cost basis** (defaults to $800)
4. Click **Connect with Google** — a Google sign-in popup will appear
5. Sign in with the Google account whose calendar you want to analyse

Your credentials are stored only in the browser tab's memory and are never persisted or transmitted.

---

## Configuring for a Specific Google Account

The Client ID identifies your application, not your personal account. Whoever signs in through the OAuth popup determines which calendar is read. For a personal dashboard this means you simply sign in as yourself each time.

To skip the account picker and go straight to your account, you can add a `hint` parameter to the OAuth call in the source code:

```js
const client = google.accounts.oauth2.initTokenClient({
  client_id: clientId,
  scope: SCOPES,
  hint: 'yourname@gmail.com',
  callback: ...
});
```

---

## Cost Calculation Methodology

The cost estimate is based on the following assumptions:

- Your `daily cost basis` represents your total cost for an 8-hour working day
- Hourly rate = `daily cost basis ÷ 8`
- Each meeting's base cost = `(duration in minutes ÷ 60) × hourly rate`
- This base cost is then weighted by the meeting's attendee count relative to the average attendee count across all meetings, to reflect that larger meetings consume proportionally more total organisational resource

The total meeting cost and its percentage of the daily basis are displayed on the cost card.

---

## File Structure

```
calendar-dashboard.html    # The entire application — open this in your browser
README.md                  # This file
```

No dependencies to install. No build step. No framework.
