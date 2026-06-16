# n8n VAPI Phone Booking Agent

n8n workflow templates for building AI-powered phone agents using [VAPI](https://vapi.ai), with Google Calendar scheduling and Gmail notifications.

## Workflows

| Workflow | Description |
|---|---|
| [VAPI Phone Agent — Booking Pipeline](workflows/vapi-phone-agent-booking/) | Handles inbound AI phone calls via VAPI: answers FAQs, checks calendar availability, books appointments, and sends confirmation emails |

## Quick Start

1. Pick a workflow from the table above and open its folder for full setup instructions.
2. Import the `.json` file into n8n (**Workflows → Import from file**).
3. Configure credentials and replace the `{{PLACEHOLDER}}` values as described in the workflow's README.
4. Point your VAPI assistant's server URL to the n8n webhook endpoint.
5. Test with a sandbox call before going live.

## Requirements

- Self-hosted or cloud n8n instance
- [VAPI](https://vapi.ai) account with an AI assistant configured
- Google Calendar and Gmail OAuth2 credentials set up in n8n

---

## About

**Greg Wojt** is the founder of [AIdaptive Strategies](https://aidaptivestrategies.com), an AI consulting firm helping Canadian small businesses implement practical automation. He holds a PhD in Educational Technology and specializes in healthcare and professional services verticals.

---

## Work With Me

Visit [aidaptivestrategies.com](https://aidaptivestrategies.com) to learn more, or connect on [Upwork](https://www.upwork.com/freelancers/~01a9be945ff9510944) for custom automation projects tailored to your business.
