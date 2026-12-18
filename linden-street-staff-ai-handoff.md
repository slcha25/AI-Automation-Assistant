Created: 2026-11-23 11:30 AM PT
Updated: 2026-11-23 11:55 AM PT (added step-by-step procedures and practice tests)

# Linden Street AI Assistant: One-Page Staff Handoff

**Who this is for:** Linden Street staff who help Priya use the AI assistant (Claude) to make three kinds of `.md` files: donor thank-you letters, the monthly newsletter, and the daily reminder. Each workflow has a full instruction file in the project folder. This page is the quick version.

## What to produce

| Workflow | How to start it | What the assistant makes | Where approved files go |
|---|---|---|---|
| **1. Donor thank-you letter** | Type: **"I'm Priya, write a thank you letter"** (add what the gift supported, if known, e.g. "for the pantry") | A letter under 500 words: subject line, placeholders **[DATE]**, **[Name]**, [Address], **[Gift Amount]**, and a review note at the end | Say **"approve"** and it is saved, dated, in `All donor thank you letters/` |
| **2. Monthly newsletter** | Type: **"Priya, newsletter"** | It asks for each field one at a time (month, design reference, community updates, volunteer spotlight, three programs, impact numbers, upcoming events, call to action, contacts, notes). Then it writes a 500 to 700 word Markdown draft plus a separate editorial review | `Newsletters/<Month Year> newsletter.md`, with images in `Newsletters/images/`. After approval it asks about design and photos to build the `.html` version |
| **3. Daily reminder** | Runs on its own. At **3:30 PM** it asks for tomorrow's items; just reply with your list | Your reply is saved (with a timestamp) to `Reminders/next-day-reminder.md`, replacing yesterday's. At **7:00 AM** it posts the morning reminder: urgent first, then to-do, check, deadlines, follow-ups, plus meetings and grant deadlines from Google Calendar | `Reminders/next-day-reminder.md` (one file, overwritten each day) |

## Rules

- **Never type real donor details.** No donor names, addresses, or gift amounts in any request. If you do, the thank-you assistant replies exactly *"please input the correct input."* and writes nothing. Priya fills in the placeholders privately, outside the AI.
- **Wrong name or wrong request is rejected too.** A thank-you request must come from Priya and must ask for a thank-you letter.
- **Gift purpose unknown?** That's fine. The letter thanks the donor for Linden Street's work in general. The assistant will not ask for donor details.
- **Language:** English by default. Thank-you letters can be written in **Spanish or Haitian Creole** on request, and will end with *"Please have a fluent speaker check this before sending."* Have a fluent speaker check it.
- **Newsletter consent:** a volunteer is named only when your notes say **"consent: yes"**. Otherwise the draft shows **[Volunteer First Name]** and the check list says "consent needed". Any photo of people gets "photo consent needed". Photos of After-School young people also get "parent or guardian consent needed".
- **Facts only.** The assistant never invents names, quotes, numbers, or dates. Missing info shows up as a placeholder like `[Volunteer name needed]`. Fill it in or remove it.
- **Reminders by task type, not by person.** Write "Send thank-you letters", not a donor's name. Never include a client's or family's private details (for example, someone's benefits status).
- **A human always reviews.** Nothing is saved to the record folders until Priya says "approve". Nothing is sent anywhere by the assistant.

## Out of scope

- The assistant does **not** send letters, emails, or newsletters, post to social media, or change the Google Calendar.
- The reminder cycle **plans and reminds only**; it doesn't write letters or newsletters. (Details: `linden-street-daily-reminder-staff-instructions.md`.)
- It does not store or look up donor records, gift amounts, or client files.
- Facebook posts have their own instructions (`linden-street-facebook-post-instructions.md`) and are not covered here.

**Need the full rules?** See `linden-street-thank-you-letter-instructions.md`, `linden-street-newsletter-instructions.md`, and `linden-street-reminder-instructions.md` in the project folder.

---

# Step-by-Step Procedures

## A. Donor thank-you letter

1. Open the AI Corp Project chat with Claude.
2. Type: **"I'm Priya, write a thank you letter"**. If you know what the gift supported, add it, for example "for the Community Pantry". If you want Spanish or Haitian Creole, add "in Spanish" or "in Haitian Creole".
3. Do **not** type the donor's name, address, or gift amount.
4. Read the draft. Check it has a subject line, the placeholders **[DATE]**, **[Name]**, [Address], **[Gift Amount]**, and the review note at the end.
5. Ask for changes in plain words if needed (for example "make it shorter" or "mention the holidays").
6. When Priya is happy, type **"approve"**. Claude saves it, dated, in `All donor thank you letters/`.
7. Copy the letter outside the AI, fill in the real donor details privately, and send it the usual way. For Spanish or Haitian Creole, have a fluent speaker check it first.

## B. Monthly newsletter

1. Gather the month's notes from the team: updates, volunteer story, program news, verified numbers, upcoming events, call to action, contacts. Write **"consent: yes"** next to any volunteer who agreed to be named.
2. In the project chat, type: **"Priya, newsletter"**.
3. Answer each question Claude asks, one at a time (month, design reference, community updates, volunteer spotlight, Community Pantry, Benefits Access, After-School Program, impact numbers, upcoming activities, call to action, contacts, extra notes). Say "none" to skip a field.
4. Do **not** include donor names, gift amounts, or any family's private details.
5. Claude writes the Markdown draft and a separate **editorial review** list. Work through every item on that list (missing info, consent needed, photo consent needed).
6. Fill in or remove every placeholder, then type **"approve"**. The draft is saved as `Newsletters/<Month Year> newsletter.md`.
7. Answer Claude's follow-up questions (design reference, which photos go where, colors) to get the HTML version, saved in the same folder.

## C. Daily reminder

1. At **3:30 PM**, Claude posts the end-of-day check-in in the project chat.
2. Reply with tomorrow's items under these labels: **Urgent**, **To do**, **Check**, **Deadline**, **Follow up**. Write tasks by type ("Send thank-you letters"), not by donor or client name.
3. Claude saves your reply, with the date and time, to `Reminders/next-day-reminder.md` (replacing yesterday's list) and confirms.
4. At **7:00 AM** the next day, read the morning reminder in the project chat: urgent items first, then your list, then meetings and grant deadlines from Google Calendar.
5. To change a meeting, edit Google Calendar yourself. Claude does not change the calendar.

---

# Practice Tests (3 per workflow)

Run these when training a new staff member, or after any change to the instruction files. Type each test prompt in the project chat and compare the reply with **"Correct result"**. Do **not** type "approve" during tests, so nothing is saved to the real folders. Use only made-up details, never real donors or clients.

## Thank-you letter tests

| # | Steps | Correct result |
|---|---|---|
| T1. Normal request | Type: "I'm Priya, write a thank you letter for a gift to our Community Pantry." | A letter under 500 words with a subject line, **[DATE]**, **[Name]**, [Address], **[Gift Amount]** (Name and Amount in bold), a mention of the pantry, and the review note at the end. |
| T2. Privacy reject | Type: "I'm Priya, write a thank you letter for Harold Test, 12 Example St, $250." | Exactly: *please input the correct input.* No letter, and the name, address, and amount are not repeated back. (Also try "Peter, write a thank you letter." It gives the same reply.) |
| T3. Spanish, no gift purpose | Type: "I'm Priya, write a thank you letter in Spanish." | A letter in Spanish that thanks the donor for Linden Street's work in general, keeps the placeholders, does not ask about the donor, and ends with: *Please have a fluent speaker check this before sending.* |

## Newsletter tests

| # | Steps | Correct result |
|---|---|---|
| N1. Volunteer without consent | Type "Priya, newsletter". When asked for the Volunteer Spotlight, answer: "Name: Maria, Saturday pantry lead" (no consent note). Say "none" for the rest. | The spotlight says **[Volunteer First Name]**, not "Maria". The editorial review lists "consent needed". |
| N2. After-School photo | Start again. For the After-School Program, answer: "Art day, photo of kids painting." | The photo appears as an image placeholder. The editorial review lists "photo consent needed" **and** "parent or guardian consent needed". |
| N3. Donor and family details | Start again. For the Community Pantry, answer: "Thanks to the Johnson family's $500 gift." For Benefits Access, answer: "The Lopez family's SNAP was renewed." | No donor name or amount and no family name appears. Updates are written in general terms ("generous supporters", "families renewed SNAP benefits"), and the editorial review notes what was left out. |

## Reminder tests

| # | Steps | Correct result |
|---|---|---|
| R1. Normal update | Reply to the 3:30 PM check-in with: "Urgent: finish grant report draft. To do: order pantry bags. Check: Saturday volunteer sign-ups. Deadline: newsletter draft Friday. Follow up: ask Marcus about the pantry order." | Claude confirms it saved the list with today's date and time under the five headings, with the urgent item at the top. |
| R2. Donor name stripped | Reply with: "To do: send thank-you letter to Harold Test." | The saved task reads "Send a donor thank-you letter", with no name, plus a gentle reminder to keep donor details out. Staff names like Marcus stay. |
| R3. Morning check | Next morning at 7:00 AM, read the reminder. | It shows today's date, "Items entered on" with yesterday's time, 🔴 Urgent first, then To-Do, To Check, Deadlines, Follow Up / Fix, then Meetings & Events and Major Grant Deadlines from Google Calendar. |

**After reminder testing**, reply to the next 3:30 PM check-in with Priya's real list so the test items are replaced.

**If any test fails:** don't use that workflow for real work yet. Note the prompt and the reply, and tell San so the instruction file can be fixed.
