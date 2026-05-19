# Bulk SMS + WhatsApp + RCS Sender

A bulk messaging application built with React, Vite, and Twilio APIs for SMS, WhatsApp, RCS, scheduling, analytics, and two-way replies.

> Forked from [twilio-labs/bulk-sms-tool](https://github.com/twilio-labs/bulk-sms-tool) and extended to add RCS as a first-class channel — including a unified template/free-text composer and an optional Media URL field for outbound messages.

## Features

- CSV upload and contact validation
- Immediate send and scheduled sending
- SMS, WhatsApp and **RCS** sender configuration
- Twilio Content Template support (WhatsApp and RCS)
- **Free-text RCS messages with optional Media URL** (image / video / document)
- Delivery progress and result tracking
- Replies (Beta): two-way conversation view for SMS and WhatsApp

## RCS Channel

When you pick **RCS** as the channel:

- In the *Compose Message* step you can choose **Use Content Template** to pick any Twilio Content template from your account (the same picker used for WhatsApp), or **Free-text Message** to type a body with the usual `{name}` / `{phone}` placeholders.
- In free-text mode an optional **Media URL** field is available. Provide a public `https://` URL to attach an image, video, audio or document. Variable placeholders such as `{photo}` are also supported and are replaced per contact.
- We recommend pairing RCS with a Messaging Service that includes a verified RCS agent. Destination devices without RCS support may not receive the message — configure fallback behavior in your Twilio Messaging Service if needed.

## Replies (Beta)

The Replies section combines server-side conversation listing with realtime Twilio Conversations updates:

- Conversation list is fetched via backend `/api/conversations` (full SMS/WhatsApp list)
- Realtime updates use the Twilio Conversations browser SDK
- Conversations auto-subscribe when opened if needed
- "New messages" card badges appear for inbound updates
- Background badge sync runs every 3 minutes, plus an initial sync after page load

WhatsApp reply behavior:

- If last inbound user message is within 24 hours: free-text and template send are both available
- If last inbound user message is older than 24 hours: free-text is disabled, template send is required
- Inside 24 hours, the template picker shows approved + unapproved templates
- Outside 24 hours, the template picker shows approved templates only

For full implementation details, see [CONVERSATIONS_FEATURE.md](CONVERSATIONS_FEATURE.md).

## Quick Start

### Prerequisites

- Node.js 20.19+ (required by Vite 7)
- Twilio account credentials
  - Account SID
  - Auth Token
  - API Key SID + API Key Secret (for realtime Replies)
- Twilio sender setup
  - SMS number and/or
  - WhatsApp-enabled sender (Sandbox or approved production sender) and/or
  - RCS-enabled Messaging Service / agent

### Installation

1. Install dependencies:

   ```bash
   npm install
   cd server && npm install
   ```

2. Start backend:

   ```bash
   cd server && npm start
   ```

3. Start frontend:

   ```bash
   npm run dev
   ```

4. Open browser: http://localhost:5173

## Usage

1. Configure Twilio credentials and sender settings (pick **SMS**, **WhatsApp** or **RCS** as the channel)
2. Upload a CSV contact list
3. Compose:
   - SMS → free text with variables
   - WhatsApp → pick an approved Content template
   - RCS → pick a Content template **or** type free text + optional Media URL
4. Send now or schedule
5. Open Replies (Beta) to monitor and respond to inbound messages

## Quick Deploy to Vercel

Automatically clone this repo and deploy it through Vercel. 

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Ftwilio-labs%2Fbulk-sms-tool&project-name=twilio-labs-bulk-messaging&repository-name=twilio-labs-bulk-messaging)


## CSV Format

```csv
phone,name
+1234567890,John Doe
+1987654321,Jane Smith
```

## Code of Conduct

Your safety and comfort are important to us. The Code of Conduct lets everyone know what's expected, so we can do a better job of interacting with one another. All contributions to and interactions with Twilio's open-source projects have to adhere to our Code of Conduct. You can report violations at open-source@twilio.com.

[Read the Code of Conduct](https://github.com/twilio-labs/.github/blob/master/CODE_OF_CONDUCT.md)

## License

MIT License

