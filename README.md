# AI Workflow Automation for Small Teams and Non-Profits

Two connected projects that use automation and AI assistants to take repetitive work off people's plates:

1. **Sign-Up Automation** — a no-code pipeline built in Make.com that collects sign-ups, writes a personal thank-you email with Google Gemini, and books every person into a meeting slot automatically.
2. **AI Assistants for a Non-Profit** — a set of Claude assistants, each driven by a Markdown instruction file, that draft donor thank-you letters and newsletters and keep staff on top of their daily tasks, with privacy rules and human review built in.

---

## Demo Videos

Click a thumbnail to watch the demo on YouTube.

<table>
  <tr>
    <th align="center">Make.com Sign-Up Automation</th>
    <th align="center">AI Assistants for a Non-Profit</th>
  </tr>
  <tr>
    <td align="center">
      <a href="https://www.youtube.com/watch?v=-Q4ObnUlaXs">
        <img src="https://img.youtube.com/vi/-Q4ObnUlaXs/hqdefault.jpg" alt="Make.com Sign-Up Automation demo video" width="400">
      </a>
    </td>
    <td align="center">
      <a href="https://www.youtube.com/watch?v=OX6cNJwEtcI">
        <img src="https://img.youtube.com/vi/OX6cNJwEtcI/hqdefault.jpg" alt="AI Assistants demo video" width="400">
      </a>
    </td>
  </tr>
  <tr>
    <td align="center"><a href="https://www.youtube.com/watch?v=-Q4ObnUlaXs">Watch on YouTube</a></td>
    <td align="center"><a href="https://www.youtube.com/watch?v=OX6cNJwEtcI">Watch on YouTube</a></td>
  </tr>
</table>

---

## Table of Contents

- [Demo Videos](#demo-videos)
- [Why I Built This](#why-i-built-this)
- [Project 1: Sign-Up Automation (Make.com)](#project-1-sign-up-automation-makecom)
  - [Architecture](#architecture)
  - [Scenario A: Thank-You Email Draft](#scenario-a-thank-you-email-draft)
  - [Scenario B: Meeting Scheduler](#scenario-b-meeting-scheduler)
  - [Scheduling Rules](#scheduling-rules)
  - [Problems I Solved Along the Way](#problems-i-solved-along-the-way)
- [Project 2: AI Assistants for a Non-Profit (Claude)](#project-2-ai-assistants-for-a-non-profit-claude)
  - [Assistant 1: Donor Thank-You Letter](#assistant-1-donor-thank-you-letter)
  - [Assistant 2: Newsletter](#assistant-2-newsletter)
  - [Assistant 3: Daily Workflow Reminder](#assistant-3-daily-workflow-reminder)
- [Guardrails and Privacy](#guardrails-and-privacy)
- [Tech Stack](#tech-stack)
- [Results](#results)
- [What I Learned](#what-i-learned)
- [Next Steps](#next-steps)

---

## Why I Built This

Small teams and non-profits spend a large part of every week on work that repeats the same way each time: copying form answers into a spreadsheet, writing the same kind of thank-you message, deciding who goes into which meeting slot, drafting newsletters, and remembering what needs to happen tomorrow.

None of this work is hard, but it adds up. It takes time away from the people the organization is there to serve, and when it is done by hand under time pressure, mistakes slip in.

My goal was simple: **let automation and AI handle the repetitive parts, and keep people in charge of the decisions.** Every AI output in these projects is a *draft* that a person reviews before anything is sent.

| Before | After |
|---|---|
| Copy each form response into a spreadsheet by hand | Every response lands in Google Sheets automatically |
| Write each thank-you email from scratch | Gemini drafts a personal email; staff review and send |
| Count sign-ups per session and juggle dates | Make assigns day and session automatically, 5 people per session |
| Write donor letters and newsletters from a blank page | Claude drafts from approved instructions, with privacy rules enforced |
| Remember tomorrow's tasks | A scheduled reminder arrives each morning |

---

## Project 1: Sign-Up Automation (Make.com)

[![Make.com Sign-Up Automation demo](https://img.youtube.com/vi/-Q4ObnUlaXs/hqdefault.jpg)](https://www.youtube.com/watch?v=-Q4ObnUlaXs)

**Demo video:** [Make.com Sign-Up Automation](https://www.youtube.com/watch?v=-Q4ObnUlaXs)

A person fills out a sign-up form. Within 15 minutes, with no manual steps:

- their details are stored in Google Sheets,
- a sincere, personal thank-you email is waiting in Gmail Drafts for review, and
- they have a confirmed meeting date and session in the schedule, ready to export to Excel.

### Sign-up form fields

| Field | Type |
|---|---|
| First Name | Short text (required) |
| Last Name | Short text (required) |
| Email Address | Short text (required) |
| Phone Number | Short text (required) |
| Best Time to Contact | Single choice: Morning (9:00 a.m. - 11:00 a.m.), Afternoon (12:00 p.m. - 4:00 p.m.), Evening (5:00 p.m. - 7:00 p.m.) |

### Architecture

```mermaid
flowchart LR
    A[Google Form<br/>Sign-up] -->|native link| B[(Google Sheet<br/>Form Responses 1)]

    subgraph S1[Make Scenario A: Thank-You Draft]
        direction TB
        C1[Watch new rows] --> C2[Gemini 2.5 Flash<br/>write thank-you email<br/>max 200 words]
        C2 --> C3[Gmail<br/>create draft]
    end

    subgraph S2[Make Scenario B: Meeting Scheduler]
        direction TB
        D1[Watch new rows] --> D2[Data store<br/>get session count]
        D2 --> D3[Data store<br/>count + 1]
        D3 --> D4[Google Sheets<br/>add row to Meeting Schedule]
    end

    B --> C1
    B --> D1
    C3 --> E[Staff review<br/>and send]
    D4 --> F[(Meeting Schedule tab)]
    F -->|Download as Excel| G[Excel .xlsx]
```

The two scenarios watch the same sheet but run independently. If one fails, the other keeps working, and each one keeps track of which rows it has already processed.

### Scenario A: Thank-You Email Draft

| Step | Module | What it does |
|---|---|---|
| 1 | Google Sheets: Watch New Rows | Checks the response sheet every 15 minutes for new sign-ups |
| 2 | Filter | Skips empty rows (no email address) |
| 3 | Google Gemini AI: Simple Text Prompt | Writes the email body using the person's first name and preferred contact time |
| 4 | Gmail: Create a Draft | Saves the email as a draft addressed to the new sign-up |

**Prompt requirements given to Gemini**

- Open with "Hi [First Name],"
- Sincerely thank them for signing up
- Tell them the team will reach out as soon as possible, during their preferred time
- Tone: sincere, warm and engaging; invite them to reply with questions
- 200 words maximum
- Plain text only: no subject line, no bracketed placeholders, no markdown

The email is saved as a **draft, not sent**, so a person always reads it before it reaches anyone.

### Scenario B: Meeting Scheduler

| Step | Module | What it does |
|---|---|---|
| 1 | Google Sheets: Watch New Rows | Picks up each new sign-up |
| 2 | Data Store: Get a Record | Reads how many people are already booked for the chosen session |
| 3 | Data Store: Add/Replace a Record | Adds one to that session's count |
| 4 | Google Sheets: Add a Row | Writes the meeting date, day, session, time, slot number and contact details to the **Meeting Schedule** tab |

The scenario runs **sequentially**, one sign-up at a time, so two people can never be given the same slot.

### Scheduling Rules

- Each session (Morning, Afternoon, Evening) holds **5 people per day**.
- When a session is full, the next person is moved to the **same session on the next weekday**.
- **Weekdays only**: overflow from Friday moves to Monday.
- The first meeting day is a configurable start date.

```mermaid
flowchart TD
    A[New sign-up chooses a session] --> B[n = people already booked<br/>in that session]
    B --> C[day index = floor n / 5]
    C --> D[Skip weekends:<br/>offset = floor day / 5 x 7 + day mod 5]
    D --> E[Meeting date = start date + offset]
    E --> F[Slot = n mod 5 + 1]
    F --> G[Write row to Meeting Schedule]
    G --> H[Session count = n + 1]
```

**Worked example** (start date Monday, Dec 14)

| Sign-up # in the Morning session | Meeting date | Slot |
|---|---|---|
| 1 - 5 | Mon, Dec 14 | 1 - 5 |
| 6 - 10 | Tue, Dec 15 | 1 - 5 |
| 21 - 25 | Fri, Dec 18 | 1 - 5 |
| 26 | Mon, Dec 21 | 1 |

**Meeting Schedule output columns**

`Meeting Date | Day | Session | Time | Slot # (of 5) | First Name | Last Name | Email Address | Phone Number | Signed Up At`

### Problems I Solved Along the Way

| Problem | Cause | Fix |
|---|---|---|
| `429 RESOURCE_EXHAUSTED` errors from Google Forms every 15 minutes | The Google Forms trigger reads through a per-minute quota shared by all Make users | Linked the form to Google Sheets with Google's built-in "Link to Sheets" and switched the trigger to **Watch New Rows** in Sheets, which has a much larger quota |
| The old trigger came back after it was fixed | The scenario was still open in the Make editor and was saved again from a stale browser tab | Close or refresh the editor before saving; check the run history after every change |
| `valueInputOption is required` when adding rows | A required Google Sheets setting was missing | Set `valueInputOption: USER_ENTERED` and `insertDataOption: INSERT_ROWS` |
| `BundleValidationError` in the scheduler | The data store "Get a record" module needed an explicit option at run time | Added the missing option, then confirmed with a test run |
| Phone numbers losing leading zeros | Sheets treats them as numbers | Prefix with an apostrophe so they are stored as text |

---

## Project 2: AI Assistants for a Non-Profit (Claude)

[![AI Assistants for a Non-Profit demo](https://img.youtube.com/vi/OX6cNJwEtcI/hqdefault.jpg)](https://www.youtube.com/watch?v=OX6cNJwEtcI)

**Demo video:** [AI Assistants for a Non-Profit](https://www.youtube.com/watch?v=OX6cNJwEtcI)

Built during my AI Tech Corps training for a community non-profit case study, **Linden Street Community Partners**, which runs a Community Pantry, a Benefits Access program and an After-School Program.

Each assistant is a Claude project driven by a **Markdown instruction file**. The file defines the role, the input check, the output format, the word limit, what the assistant must never do, and where a human reviews the work. Staff do not need to write prompts; they give the assistant the facts, and the instruction file does the rest.

```mermaid
flowchart LR
    U[Staff member] --> R{Input check}
    R -->|fails: wrong user, wrong task,<br/>or sensitive data entered| X[Rejected:<br/>please input the correct input]
    R -->|passes| G[Claude drafts<br/>using the instruction file]
    G --> H[Human review<br/>and approval]
    H -->|changes needed| G
    H -->|approved| O[Send or publish]
```

### Assistant 1: Donor Thank-You Letter

Instruction file: `thank-you-letter.md`

| Rule | Detail |
|---|---|
| Role | Development and Communications Manager |
| Input check (first, every time) | Writes only when the authorized staff member identifies themselves **and** asks for a thank-you letter. Any other request, missing name, or sensitive data in the input is rejected immediately with: *"please input the correct input."* |
| Length | Under 500 words |
| Format | Subject line, then a short thank-you message; donor name and gift amount in bold |
| Placeholders | `[DATE]`, `[Name]`, `[Address]`, `[Gift Amount]`; details are never guessed |
| Tone | Sincere, friendly and appreciative |
| Never | Include private details about a family; ask the donor for sensitive information such as bank details or ID numbers |
| Missing information | Ask the staff member; never guess |
| Human check | Every draft is reviewed by the staff member before it is sent |

### Assistant 2: Newsletter

Instruction file: `newsletter.md`

```mermaid
flowchart LR
    A[Staff enter program<br/>updates and facts] --> B[Claude drafts the newsletter<br/>using newsletter.md]
    B --> C{Privacy check}
    C -->|client info without consent| B
    C -->|only consented or public info| D[Staff review]
    D -->|approved| E[Attach sample design<br/>or design link]
    E --> F[Final, well-formatted newsletter]
```

| Rule | Detail |
|---|---|
| Input | Staff provide the relevant program information for the issue |
| Output | A complete newsletter draft in the required structure and format, ready for review |
| Privacy | Never discloses client information **unless the client has already given consent** for it to be used |
| Review | Staff review and approve the draft before any design work |
| Design | After approval, a sample design or design link is attached so the final newsletter is produced in a consistent, polished layout |

### Assistant 3: Daily Workflow Reminder

A scheduled task that keeps everyone's day organized without anyone having to remember to check a list.

```mermaid
sequenceDiagram
    participant E as Employee
    participant A as Claude scheduled task
    Note over E: End of the workday
    E->>A: Enter tasks for tomorrow
    Note over A: Overnight
    A->>E: Next morning: reminder with today's workflow and tasks
    Note over E: Starts the day with a clear plan
```

- At the end of each workday, staff enter their upcoming tasks.
- The next morning, at the start of their workday, the reminder is delivered with the day's workflow and those tasks.
- Nothing is lost between days, and no one has to rebuild their to-do list from memory.

---

## Guardrails and Privacy

Both projects follow the same principles:

1. **AI drafts, people decide.** Emails are saved as Gmail drafts; letters and newsletters are reviewed and approved before they are used.
2. **Reject bad input early.** The assistants check who is asking and what is being asked before doing anything, and refuse inputs that contain client or sensitive data.
3. **Never guess facts.** Missing names, dates, addresses or amounts become clear placeholders for a person to fill in.
4. **Consent before disclosure.** Client stories or details appear only with prior consent.
5. **Minimal data.** The sign-up form collects only what is needed to follow up and schedule a meeting.
6. **No secrets in this repository.** Real form links, spreadsheet IDs, connection IDs and email addresses are left out.

---

## Tech Stack

| Area | Tools |
|---|---|
| Automation | Make.com (scenarios, data store, scheduling) |
| Forms and data | Google Forms, Google Sheets |
| AI writing | Google Gemini 2.5 Flash (via Make), Claude (projects with Markdown instruction files) |
| Email | Gmail (drafts) |
| Reporting | Google Sheets export to Excel (.xlsx) |
| Reminders | Claude scheduled tasks |

---

## Results

- **Zero manual data entry** for sign-ups: every response is stored automatically.
- **A personal thank-you draft within 15 minutes** of each sign-up, at 200 words or less.
- **Automatic, conflict-free scheduling** that respects a capacity of 5 people per session and skips weekends.
- **Consistent, on-brand donor letters and newsletters** that follow privacy rules every time.
- **Staff time moves from repetitive writing and admin to reviewing, deciding and serving people.**

---

## What I Learned

- Design around **API limits**: the same data can often be reached through a service with a much larger quota.
- **Keep scenarios small and independent.** Two simple flows are easier to debug than one large one.
- **State needs memory.** Counting bookings reliably required a data store and sequential processing.
- **Prompts are specifications.** Clear rules for role, input checks, format, length and prohibited content make AI output predictable.
- **Human review is a feature, not a delay.** It is what makes an AI workflow safe to use with real people.

---

## Next Steps

- Add the meeting date and time to the thank-you email so people know their slot right away.
- Send a calendar invitation for each booked meeting.
- Add a cancellation and reschedule flow that frees up the slot.
- Generate the Excel schedule automatically each week and share it with the team.
- Track time saved per week to measure impact.

---

## Author

**Sok Leng Chan (Sandra)** —  AI Tech Corps - AI solution associate, building practical AI and automation workflows for small teams and non-profits.

- 🔗 [linkedin.com/in/sok-chan](https://linkedin.com/in/sok-chan)
- 💻 [github.com/slcha25](https://github.com/slcha25)

