# VAPI Phone Agent — Booking Pipeline

An n8n workflow that powers an AI phone agent (via [VAPI](https://vapi.ai)) with Google Calendar scheduling and Gmail notifications. When a caller asks to book an appointment, the agent checks availability, creates the calendar event, and sends a confirmation email — all in real time during the call.

---

## How It Works

1. **VAPI** handles the phone call and sends tool call events to the n8n webhook.
2. The workflow routes each tool call (`getBusinessInfo`, `searchFaq`, `checkAvailability`, `createBooking`, `transferToHuman`, `takeMessage`) to the appropriate handler.
3. For booking requests, it checks for calendar conflicts, creates the event in Google Calendar, and sends a confirmation email via Gmail.
4. Results are returned to VAPI as a JSON response, which the AI voice agent reads back to the caller.

### Workflow Map

```
Vapi Webhook
  └── Is Tool Call Event?
        ├── YES → Parse Tool Calls → Route Tool Call
        │           ├── getBusinessInfo    → Get Business Info
        │           ├── searchFaq          → Search FAQ
        │           ├── checkAvailability  → Get Calendar Events → Process Availability
        │           ├── createBooking      → Validate Business Hours
        │           │     ├── OUTSIDE HOURS → Outside Business Hours Response
        │           │     └── IN HOURS     → Normalize Booking Data
        │           │           └── Get Existing Events → Check Conflict
        │           │                 ├── CONFLICT → Conflict Response
        │           │                 └── CLEAR   → Create Calendar Event
        │           │                               → Send Booking Email
        │           │                               → Add Calendar Reminder
        │           │                               → Booking Response
        │           ├── transferToHuman    → Transfer to Human
        │           └── takeMessage        → Take Message
        │                 └── (all paths) → Aggregate Results → Respond Tool Calls
        └── NO → Respond OK
```

---

## Requirements

- **n8n** (self-hosted or cloud) — workflow import target
- **VAPI account** — set up an AI assistant and configure the webhook URL to point to your n8n instance
- **Google Calendar** — used for availability checks, event creation, and reminders
- **Gmail** — used to send booking confirmation emails

---

## Required n8n Credentials

Set these up in **Settings → Credentials** before importing the workflow:

| Credential Name | Type | Used By |
|---|---|---|
| Google Calendar account | Google Calendar OAuth2 | Get Calendar Events, Get Existing Events, Create Calendar Event, Add Calendar Reminder |
| Gmail account | Gmail OAuth2 | Send Booking Email |

After importing, open each node that references a credential and select yours from the dropdown.

---

## Configuration Placeholders

After importing, replace each `{{PLACEHOLDER}}` with your real values.

### In `Get Business Info` and `Search FAQ` (Code nodes)

| Placeholder | Description | Example |
|---|---|---|
| `{{BUSINESS_NAME}}` | Your business name | `Acme Dental Clinic` |
| `{{BUSINESS_ADDRESS}}` | Street address | `123 Main Street, Suite 100` |
| `{{BUSINESS_PHONE}}` | Contact phone number | `(416) 555-0100` |
| `{{BUSINESS_TIMEZONE}}` | IANA timezone string | `America/Toronto` |
| `{{PARKING_INFO}}` | Parking instructions for the FAQ | `Free parking in the rear lot.` |

### In `Send Booking Email` (Gmail node)

| Placeholder | Description |
|---|---|
| `{{NOTIFICATION_EMAIL}}` | Email address that receives new booking notifications |

### In all Google Calendar nodes

| Placeholder | Description |
|---|---|
| `{{GOOGLE_CALENDAR_ID}}` | Google Calendar ID — use `primary` for the primary calendar, or the full calendar ID (e.g. `abc123@group.calendar.google.com`) |

---

## VAPI Setup

1. Create a VAPI assistant and configure its **server URL** (webhook) to:
   ```
   https://your-n8n-instance.com/webhook/vapi-webhook
   ```
2. In your VAPI assistant, define the following tools so VAPI knows when to call each:

| Tool Name | Description |
|---|---|
| `getBusinessInfo` | Returns business hours, address, and contact info |
| `searchFaq` | Answers common questions from a configurable FAQ list |
| `checkAvailability` | Returns available appointment slots for the next 14 days |
| `createBooking` | Creates a calendar event and sends a confirmation email |
| `transferToHuman` | Transfers the call to a human agent |
| `takeMessage` | Records a message to be followed up on |

3. Pass `toolCallList` in your VAPI message payload — the workflow handles both the default n8n webhook wrapper shape and VAPI's passthrough shape automatically.

---

## Customizing Business Hours

Business hours are configured in two places:

- **`Get Business Info`** — the `bh` object defines open/close times per day and is returned to the caller.
- **`Validate Business Hours`** — enforces the same hours when a booking is attempted outside allowed times.
- **`Transfer to Human`** — uses the same hours to decide whether to connect a live transfer or take a message.

Update all three consistently when changing your hours.

---

## Customizing the FAQ

The FAQ is defined in the `Search FAQ` code node as a `faqs` array. Each entry has:
- `answer` — the response text
- `kw` — keywords that trigger this answer when found in the caller's query

Add, remove, or edit entries directly in the node.

---

## Output

- **Google Calendar event** created for each successful booking, with a 30-minute popup reminder.
- **Gmail notification** sent to `{{NOTIFICATION_EMAIL}}` with caller name, phone, service type, and appointment time.
- **VAPI tool call response** returned immediately so the AI voice agent can confirm the booking verbally.

---

## Import Instructions

1. In n8n, go to **Workflows → Import from file** and select `vapi-phone-agent-booking.json`.
2. Configure the two credentials (Google Calendar OAuth2, Gmail OAuth2).
3. Replace all `{{PLACEHOLDER}}` values as described above.
4. Set the VAPI webhook URL to your n8n instance's webhook endpoint.
5. Test with a VAPI sandbox call or the curl examples in the VAPI docs before going live.
