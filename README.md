# MetaServ Quote Card Image Generator
### Automated Brand-Safe Quote Card Generation with Mandatory Visual Approval

![n8n](https://img.shields.io/badge/Built%20with-n8n-orange)
![Telegram](https://img.shields.io/badge/Approval-Telegram-blue)
![Google Sheets](https://img.shields.io/badge/Audit-Google%20Sheets-green)
![Google Drive](https://img.shields.io/badge/Storage-Google%20Drive-yellow)

---

## 📋 Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Workflows](#workflows)
4. [Setup & Installation](#setup--installation)
5. [How to Use](#how-to-use)
6. [Approval System](#approval-system)
7. [Versioning & Storage](#versioning--storage)
8. [Audit Log](#audit-log)
9. [Reuse & Customization Guide](#reuse--customization-guide)
10. [API & Tools Reference](#api--tools-reference)
11. [Troubleshooting](#troubleshooting)

---

## 🎯 Project Overview

The **MetaServ Quote Card Image Generator** is a fully automated n8n workflow system that:

- Generates **branded quote card images** in MetaServ's visual identity
- Enforces **mandatory human approval** via Telegram before any image can be used
- Supports **revision loops** with version tracking (v1, v2, v3...)
- Logs every decision in a **Google Sheets audit trail**
- Stores all approved images in **Google Drive**

> ⚠️ **Critical Rule:** No image can be used without explicit Telegram approval. Any image bypassing this step is considered invalid.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    WORKFLOW 1: Image Maker                   │
│  Webhook → Edit Fields → Code JS → hcti.io → Telegram       │
│                                      ↓                       │
│                              Send Photo + Buttons            │
└─────────────────────────────────────────────────────────────┘
                                    ↓
                              User clicks button
                                    ↓
┌─────────────────────────────────────────────────────────────┐
│              WORKFLOW 2: Quote Card + Approval Handler       │
│                                                              │
│  [Part A] Form Trigger → HTTP Request → Image Maker         │
│                                                              │
│  [Part B] Telegram Trigger → Answer Callback → Switch       │
│              ↙              ↓              ↘                 │
│         ✅ Approve    ✏️ Changes        ❌ Reject            │
│              ↓              ↓              ↓                 │
│         Sheets+Drive   Ask Feedback    Sheets Log           │
│                             ↓                                │
│                      Code JS (parse)                         │
│                             ↓                                │
│                      Image Maker (v2, v3...)                 │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔄 Workflows

### Workflow 1: Image Maker
| Node | Purpose |
|------|---------|
| Webhook | Receives structured input data |
| Edit Fields | Normalizes and sets version_id |
| Code in JavaScript | Parses body data, sets defaults |
| HTTP Request (hcti.io) | Generates PNG image from HTML template |
| Send a photo message | Sends image to Telegram with approval buttons |
| Respond to Webhook | Returns success response to caller |

### Workflow 2: Quote Card + Approval Handler
| Node | Purpose |
|------|---------|
| On form submission | Collects user inputs via n8n Form |
| HTTP Request1 | Calls Image Maker webhook |
| Telegram Trigger | Listens for button clicks AND text messages |
| Answer Callback | Stops button loading animation |
| Switch | Routes based on approval decision |
| Send a text message | Confirms approval/rejection/asks for changes |
| Code in JavaScript | Parses feedback, extracts original data |
| HTTP Request | Calls Image Maker for regeneration |
| Append row in sheet (x3) | Logs decision to Google Sheets |
| Upload file | Saves approved image to Google Drive |

---

## ⚙️ Setup & Installation

### Prerequisites
- n8n instance (cloud or self-hosted)
- Telegram Bot (created via @BotFather)
- hcti.io account (free tier: 100 images/month)
- Google Account (Sheets + Drive access)
- Google Cloud OAuth2 credentials

### Step 1: Telegram Bot Setup
1. Open Telegram → search @BotFather
2. Send `/newbot` and follow instructions
3. Copy the **Bot Token**
4. Get your **Chat ID** by messaging @userinfobot
5. In n8n → Credentials → Add → **Telegram API**
6. Paste your Bot Token

### Step 2: hcti.io Setup
1. Sign up at [hcti.io](https://hcti.io)
2. Get your **User ID** and **API Key**
3. In n8n → Credentials → Add → **Basic Auth**
```
Name: HCTI Credentials
User: YOUR_USER_ID
Password: YOUR_API_KEY
```

### Step 3: Google Setup
1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create new project: `MetaServ n8n`
3. Enable: **Google Sheets API** + **Google Drive API**
4. Create OAuth 2.0 credentials (Web Application)
5. Add redirect URI:
```
https://YOUR_N8N_DOMAIN/rest/oauth2-credential/callback
```
6. In n8n → Credentials → Add → **Google Sheets OAuth2**
7. Use same credential for Google Drive nodes

### Step 4: Import Workflows
1. Download both workflow JSON files
2. In n8n → Workflows → Import
3. Import `image-maker.json` first
4. Import `quote-card-approval.json` second
5. Update all credentials in each node
6. Activate **Image Maker** first, then **Quote Card + Approval**

---

## 🚀 How to Use

### Generating a Quote Card
1. Open the Form URL (from n8n Form Trigger node)
2. Fill in the fields:

| Field | Required | Example |
|-------|----------|---------|
| Quote Text | ✅ | "Security is a process, not a product" |
| Author | ❌ | Bruce Schneier |
| Theme | ✅ | Security |
| Format | ✅ | Square (1080x1080) |
| Footer Text | ❌ | metaserv.me \| Excellence |

3. Click **Submit**
4. Check Telegram for the generated image

### Requesting Changes
After clicking ✏️ **Request Changes**, type your feedback:

```
# Change only the quote:
Innovation distinguishes leaders from followers

# Change only the theme:
theme: AI Governance

# Change only the author:
author: Steve Jobs

# Change multiple fields:
quote: New quote text here
theme: Security
author: Bruce Schneier
footer: metaserv.me | Cybersecurity
```

---

## ✅ Approval System

### How It Works
```
Image Generated → Sent to Telegram
                        ↓
              Reviewer sees image + buttons
                        ↓
        ┌───────────────┼───────────────┐
        ↓               ↓               ↓
   ✅ Approve     ✏️ Changes       ❌ Reject
        ↓               ↓               ↓
  Save to Drive   Ask for feedback  Log & Stop
  Log to Sheets   → Regenerate v2
```

### Approval Rules
- **Approve** → Image saved to Google Drive + logged to Sheets
- **Request Changes** → Feedback captured → New image generated (v2, v3...)
- **Reject** → Workflow stops, image invalidated, decision logged

> 🚨 Images cannot be used downstream without explicit approval

---

## 📁 Versioning & Storage

### Version Tracking
Each regeneration increments the version:
```
v1 → Initial generation
v2 → After first change request
v3 → After second change request
...
```

### Google Drive Structure
```
MetaServ Quote Cards/
└── Approved/
    ├── quote_2026-05-15_approve_v1.png
    ├── quote_2026-05-16_approve_v1.png
    └── ...
```

---

## 📊 Audit Log

All decisions are logged in Google Sheets with these columns:

| Column | Description | Example |
|--------|-------------|---------|
| Timestamp | When decision was made | 2026-05-15 02:30 PM |
| Reviewer | Who made the decision | Mohammed Tahrawe |
| Decision | Approved/Rejected/Changes | Approved |
| Quote | The quote text | Security is a process... |
| Theme | Topic category | Security |
| Version | Image version | v1 |
| Image URL | Direct link to image | https://hcti.io/... |
| Feedback | Change request notes | theme: AI Governance |

---

## 🔧 Reuse & Customization Guide

### Replace Telegram with WhatsApp
1. Remove all Telegram nodes
2. Add **WhatsApp Business API** nodes (via Twilio or 360dialog)
3. Replace inline keyboard buttons with WhatsApp interactive buttons
4. Update Webhook URL in approval handler

### Use a Different Brand Template
1. Open **Image Maker** workflow
2. Find the **HTTP Request** node (hcti.io)
3. Update the HTML in the `html` field:
   - Change logo URL
   - Update brand colors (`#c0392b` → your color)
   - Modify fonts and layout
4. Save and republish

### Replace hcti.io with Another Image API
| Alternative | How to Replace |
|-------------|---------------|
| Placid | Replace HTTP Request with Placid API call |
| Bannerbear | Use Bannerbear template ID instead of HTML |
| ScreenshotOne | Same HTML approach, different endpoint |

Update only the **HTTP Request (hcti.io)** node — rest of workflow stays the same.

### Add Another Image Format
In the Form Trigger, add new dropdown option:
```
Story (1080x1920)
```
Then in the HTML template, add conditional sizing:
```javascript
const width = format.includes('Story') ? 1080 : 1080;
const height = format.includes('Story') ? 1920 : 1080;
```

### Use for Another Quote Style
1. Modify the HTML template in Image Maker
2. Update Caption format in Telegram node
3. Update Code JS parser if caption structure changes

---

## 🔌 API & Tools Reference

| Tool | Purpose | Free Tier |
|------|---------|-----------|
| [hcti.io](https://hcti.io) | HTML → PNG image generation | 100 images/month |
| Telegram Bot API | Approval channel | Free |
| Google Sheets API | Audit logging | Free |
| Google Drive API | Image storage | 15GB free |
| n8n | Workflow automation | Free (self-hosted) |

---

## 🐛 Troubleshooting

### Image shows "No quote provided"
- Check HTTP Request body in Quote Card workflow
- Ensure `Specify Body` is set to `Using JSON` not `Using Fields Below`
- Verify all field names match exactly

### Telegram buttons not responding
- Ensure workflow is **Published** (not just saved)
- Check Telegram Trigger is set to both `Callback Query` AND `Message`
- Verify bot token is correct

### Google Sheets not logging
- Check credential has Sheets API enabled
- Verify Sheet ID is correct
- Ensure column names match exactly (case-sensitive)

### Changes loop generates empty image
- Check Code JS output has `quote`, `author`, `theme` fields
- Verify HTTP Request body uses `$json.quote` not `$json.body.quote`
- Check Image Maker Code JS uses `data.body || data`

### Workflow activation fails (Too Many Requests)
- n8n free plan allows max 2 active workflows
- Solution: Merge Image Maker into main workflow
- Or upgrade n8n plan

---

## 📝 Change Log

| Version | Date | Changes |
|---------|------|---------|
| v1.0 | 2026-05-15 | Initial release |

---

## 👤 Author

**Mohammed Tahrawe**  
GROW AI Internship Program — MetaServ  
Task #121 — Quote Card Image Generator

---

*Built with n8n • Powered by hcti.io • Approved via Telegram*
