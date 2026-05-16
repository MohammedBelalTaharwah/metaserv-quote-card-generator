# Migration & Production Setup Guide
## MetaServ Quote Card Generator — Task #121

---

## 1. How to Replace Credentials (Production Setup)

When MetaServ imports this workflow into their n8n account, they need to replace these credentials:

### Step 1: Telegram Bot
```
1. Create new bot via @BotFather on Telegram
2. Send /newbot → follow instructions
3. Copy the Bot Token
4. In n8n → Credentials → Add → Telegram API
5. Paste Bot Token
6. Update ALL Telegram nodes to use new credential
7. Update Chat ID in all Send Message nodes:
   - Send a text message (Approve)
   - Send a text message1 (Changes)
   - Send a text message2 (Reject)
   - Answer Query a callback
```

### Step 2: hcti.io (Image Generation)
```
1. Create account at hcti.io
2. Go to Dashboard → copy User ID and API Key
3. In n8n → Credentials → Add → Basic Auth
   Name: HCTI Credentials
   User: YOUR_USER_ID
   Password: YOUR_API_KEY
4. Update HTTP Request node in Image Maker workflow
```

### Step 3: Google Sheets
```
1. Go to console.cloud.google.com
2. Create new project
3. Enable Google Sheets API
4. Create OAuth2 credentials (Web Application)
5. Add redirect URI:
   https://YOUR_N8N_DOMAIN/rest/oauth2-credential/callback
6. In n8n → Credentials → Add → Google Sheets OAuth2
7. Update all Google Sheets nodes
8. Create new Google Sheet with these columns:
   Timestamp | Reviewer | Decision | Quote | Theme | Version | Image URL | Feedback
9. Update Sheet ID in all Google Sheets nodes
```

### Step 4: Google Drive
```
1. Use same Google OAuth2 credential as Sheets
2. Create folder in Google Drive: "MetaServ Quote Cards/Approved"
3. Update Parent Folder in Google Drive Upload node
```

### Step 5: n8n Webhook URLs
```
After importing workflows:
1. Open Image Maker workflow
2. Copy the Production Webhook URL
3. Open Quote Card + Approval workflow
4. Update HTTP Request1 node URL to new webhook URL
5. Update HTTP Request node (in Changes route) to new webhook URL
```

---

## 2. How to Replace Telegram with WhatsApp

### What to Replace

| Current (Telegram) | New (WhatsApp) |
|-------------------|----------------|
| Telegram Bot | WhatsApp Business API |
| Send Photo node | HTTP Request → WhatsApp API |
| Telegram Trigger | Webhook node |
| Inline Keyboard | Interactive Buttons |

### Step-by-Step

#### Option A: Twilio WhatsApp (Easiest)

```
1. Sign up at twilio.com
2. Get WhatsApp sandbox number
3. Get Account SID and Auth Token

Replace "Send a photo message" node:
- Node: HTTP Request
- Method: POST
- URL: https://api.twilio.com/2010-04-01/Accounts/ACCOUNT_SID/Messages.json
- Auth: Basic Auth (Account SID + Auth Token)
- Body:
  To: whatsapp:+REVIEWER_NUMBER
  From: whatsapp:+TWILIO_NUMBER
  MediaUrl: {{ $json.url }}
  Body: Quote Card Visual – Approval Required ✅ Approve / ✏️ Changes / ❌ Reject

Replace "Telegram Trigger" node:
- Node: Webhook
- Path: whatsapp-response
- Parse: {{ $json.Body }} for text, {{ $json.ButtonPayload }} for buttons

Update Switch node rules:
- OLD: {{ $json.callback_query.data }} contains "approve"
- NEW: {{ $json.ButtonPayload }} === "approve"
      OR {{ $json.Body.toLowerCase() }} === "approve"
```

#### Option B: Meta Cloud API (Official)

```
1. Go to developers.facebook.com
2. Create WhatsApp Business App
3. Get Phone Number ID and Access Token

Send Image:
- POST https://graph.facebook.com/v17.0/PHONE_NUMBER_ID/messages
- Headers: Authorization: Bearer ACCESS_TOKEN
- Body:
{
  "messaging_product": "whatsapp",
  "to": "REVIEWER_PHONE",
  "type": "image",
  "image": { "link": "{{ $json.url }}" },
  "caption": "Quote Card Visual – Approval Required"
}

Send Buttons:
{
  "messaging_product": "whatsapp",
  "to": "REVIEWER_PHONE",
  "type": "interactive",
  "interactive": {
    "type": "button",
    "body": { "text": "Please review the quote card" },
    "action": {
      "buttons": [
        { "type": "reply", "reply": { "id": "approve", "title": "✅ Approve" }},
        { "type": "reply", "reply": { "id": "changes", "title": "✏️ Changes" }},
        { "type": "reply", "reply": { "id": "reject",  "title": "❌ Reject"  }}
      ]
    }
  }
}
```

---

## 3. How to Use for Another Brand

### Only 4 things need to change:

#### A. Logo
```
In Image Maker → HTTP Request node → HTML template
Find: <img src="https://www.metaserv.me/.../Logo.png" />
Replace with: <img src="YOUR_BRAND_LOGO_URL" />
```

#### B. Brand Colors
```
Find all: #c0392b (MetaServ red)
Replace with: YOUR_BRAND_COLOR

Find: background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #0a0a0a 100%)
Replace with: YOUR_BRAND_BACKGROUND
```

#### C. Domain
```
Find: metaserv.me
Replace with: yourbrand.com
```

#### D. Theme Options
```
In Quote Card workflow → Form Trigger → Theme dropdown
Update options to match new brand topics
```

---

## 4. How to Use for Another Image Format

### Currently Supported
```
Square    → 1080×1080px (Instagram, Facebook)
Portrait  → 1080×1350px (Instagram Portrait)
Landscape → 1920×1080px (Twitter, LinkedIn)
```

### Adding New Format (Example: Story 1080×1920)

```
Step 1: Add to Form Trigger dropdown:
  "Story (1080x1920)"

Step 2: In Image Maker → Code JS, add:
  if (format.includes('Story')) {
    width = 1080; height = 1920;
  }

Step 3: Done! HTML auto-adjusts ✅
```

---

## 5. How to Use for Another Quote Style

### Option A: Change Colors Only
```
In HTML template:
- Quote text color: change #ffffff
- Author color: change #c0392b
- Background: change gradient colors
- Accent color: change #c0392b
```

### Option B: Add New Template Style
```
In Image Maker → Code JS, add style field:

if (body.style === 'light') {
  htmlTemplate = '<div style="background: #ffffff; color: #333;">...</div>'
} else {
  htmlTemplate = '<div style="background: #0a0a0a; color: #fff;">...</div>'
}
```

### Option C: Use Different Font
```
In HTML template, change font-family:
font-family: 'Cairo', 'Georgia', serif
→ font-family: 'Roboto', Arial, sans-serif

And update Google Fonts link:
https://fonts.googleapis.com/css2?family=Roboto&display=swap
```

---

## 6. Quick Credential Replacement Checklist

Use this checklist during the live evaluation session:

```
□ Import Image Maker workflow
□ Import Quote Card + Approval workflow
□ Update Telegram Bot Token
□ Update Chat ID in all Telegram nodes (4 nodes)
□ Update hcti.io credentials
□ Update Google OAuth2 credentials
□ Update Google Sheet ID
□ Update Google Drive Folder ID
□ Copy Image Maker Production Webhook URL
□ Update HTTP Request1 URL in Quote Card workflow
□ Update HTTP Request URL in Changes route
□ Publish Image Maker workflow
□ Publish Quote Card + Approval workflow
□ Test end-to-end
```

---

## 7. Environment Variables Reference

```env
# Telegram
TELEGRAM_BOT_TOKEN=         # From @BotFather
TELEGRAM_CHAT_ID=           # Reviewer's chat ID

# Image Generation
HCTI_USER_ID=               # From hcti.io dashboard
HCTI_API_KEY=               # From hcti.io dashboard

# Google
GOOGLE_CLIENT_ID=           # From Google Cloud Console
GOOGLE_CLIENT_SECRET=       # From Google Cloud Console
GOOGLE_SHEET_ID=            # From Google Sheets URL
GOOGLE_DRIVE_FOLDER_ID=     # From Google Drive URL

# n8n
IMAGE_MAKER_WEBHOOK_URL=    # Production URL from Image Maker workflow
N8N_DOMAIN=                 # Your n8n instance URL
```

---

*Prepared by Mohammed Tahrawe — GROW AI Internship — MetaServ Task #121*
