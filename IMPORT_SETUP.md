# n8n Workflow Import & Setup Instructions

## Overview
This document provides step-by-step instructions to import and configure the pdbot1 workflow in n8n.

---

## Step 1: Import the Workflow

1. **Open n8n** in your browser
2. **Click on "Workflows"** in the left sidebar
3. **Click "Import from File"** or use the import icon
4. **Select** `pdbot1.json` from this directory
5. **Click "Open"** to import

The workflow will be imported with all nodes configured, but you'll need to set up credentials.

---

## Step 2: Configure Credentials

The workflow requires 3 different credentials. You'll need to create/connect them:

### Credential 1: Slack API (slackApi)

**Used in nodes:**
- Slack Trigger
- Initial Reply  
- Update a message
- HTTP: Get Message Replies
- Slack: Fetch History
- Get a message permalink in Slack

**Setup:**
1. In n8n, go to **Settings** → **Credentials**
2. Click **"Add Credential"** → Search for **"Slack"**
3. Enter your **Slack OAuth credentials**:
   - OAuth Token (starts with `xoxb-`)
   - Bot User OAuth Token from your Slack App
4. **Test the connection**
5. **Name it:** `sro_pdbot1` (or update all nodes to use your credential name)

**How to get Slack credentials:**
- Go to https://api.slack.com/apps
- Create or select your Slack App
- Go to "OAuth & Permissions"
- Copy the "Bot User OAuth Token"

---

### Credential 2: HTTP Bearer Auth for Turbopuffer (httpBearerAuth)

**Used in nodes:**
- Turbopuffer: Insert Vectors
- Vectors: query turbopuffer
- Turbopuffer: Clear DB
- Turbopuffer: Insert Last TS Vector

**Setup:**
1. Go to **Settings** → **Credentials**
2. Click **"Add Credential"** → Search for **"Header Auth"** or **"HTTP Bearer Auth"**
3. Enter your **Turbopuffer API Token**
4. **Name it:** `vectors1` (or update nodes)

**How to get Turbopuffer credentials:**
- Log into your Turbopuffer/FuelIX account
- Navigate to API keys section
- Copy your API key/bearer token

---

### Credential 3: HTTP Bearer Auth for FuelIX API (httpBearerAuth)

**Used in nodes:**
- FuelIX: Create Embeddings1
- FuelIX: Create Last Message Embedding

**Setup:**
1. Go to **Settings** → **Credentials**
2. Click **"Add Credential"** → **"HTTP Bearer Auth"**
3. Enter your **FuelIX API Token**
4. **Name it:** `myFuelixApiToken` (or update nodes)

---

### Credential 4: OpenAI API (openAiApi)

**Used in nodes:**
- GPT-4o-Mini
- Gemini 2.5 flash (uses OpenAI-compatible endpoint)

**Setup:**
1. Go to **Settings** → **Credentials**
2. Click **"Add Credential"** → **"OpenAI"**
3. Enter your **API Key** and configure **Base URL** if using FuelIX/custom endpoint:
   - API Key: Your OpenAI or FuelIX API key
   - Base URL: `https://api.fuelix.ai/v1` (if using FuelIX)
4. **Name it:** `john.chen.1` (or update nodes)

---

## Step 3: Update Configuration Values

Open the workflow and update these nodes with your specific values:

### Node: "Set: Channel & Turbopuffer Config"

Update these values:
```javascript
{
  "channel": "C075PSP9RH8",              // ← Your Slack channel ID
  "vectors_user_id": "user-YOUR-ID",     // ← Your user ID for turbopuffer
  "vectors_namespace": "your-namespace",  // ← Your turbopuffer namespace
  "last_message_identifier": "your-identifier-last-ts"  // ← Unique identifier
}
```

### Node: "Set: Channel & Turbopuffer Config (Slack Bot)"

Update these values (same as above):
```javascript
{
  "channel": "C075PSP9RH8",              // ← Your Slack channel ID
  "vectors_user_id": "user-YOUR-ID",     // ← Your user ID
  "vectors_namespace": "your-namespace"   // ← Your namespace
}
```

### Node: "VectorSearch.Query1"

Update the namespace in workflowInputs:
```javascript
"namespace": "=user-YOUR-ID-your-namespace"  // ← Match your namespace
```

### Node: "Slack Trigger"

Update the channel ID:
```javascript
"channelId": {
  "value": "C075PSP9RH8"  // ← Your Slack channel ID
}
```

---

## Step 4: Configure Sub-Workflow (Optional)

This workflow uses a tool that calls another workflow (`pdbotsub1` with ID `x3QdfmvH6g4M57j3iGyzm`).

**If you have the sub-workflow:**
1. Import it separately
2. Note its workflow ID
3. Update the **"VectorSearch.Query1"** node:
   - workflowId → value: "your-sub-workflow-id"

**If you don't have the sub-workflow:**
- You can remove the "VectorSearch.Query1" tool from the Slack Chat Agent
- Or create a new sub-workflow for vector search

---

## Step 5: Test the Workflow

### Test Schedule Trigger (Vector Indexing)

1. **Open** the "Schedule Trigger" node
2. **Click "Execute Node"** or **"Test workflow"**
3. **Watch the execution** - it should:
   - Fetch Slack message history
   - Create embeddings
   - Insert vectors into turbopuffer
   - Complete successfully

**Expected duration:** Depends on message count (50 messages per minute due to Slack rate limits)

### Test Slack Trigger (Bot Responses)

1. **Activate the workflow** (toggle at top right)
2. **Go to your Slack channel**
3. **Send a question** or **@mention the bot**
4. **Bot should:**
   - Reply with "Processing request..."
   - Search vectors
   - Update message with answer and sources

---

## Step 6: Troubleshooting

### Common Issues:

**1. "Namespace not found" error**
- **Solution:** Run the Schedule Trigger first to create and populate the namespace

**2. "Credentials not found"**
- **Solution:** Make sure credential names match exactly, or update node configurations

**3. "No messages in Slack"**
- **Solution:** Check channel ID is correct and bot has access to the channel

**4. Workflow doesn't trigger on messages**
- **Solution:**  
  - Make sure workflow is **activated**
  - Verify Slack app has proper event subscriptions
  - Check bot is added to the channel

**5. Empty embeddings or vectors**
- **Solution:** Verify FuelIX API credentials are correct and have sufficient quota

---

## Configuration Summary

| Item | Current Value | Your Value |
|------|---------------|------------|
| Slack Channel ID | `C075PSP9RH8` | __________ |
| Vectors User ID | `user-JPDL1pUq1bydxyndJ5xt` | __________ |
| Vectors Namespace | `user-JPDL1pUq1bydxyndJ5xt-nstest2601` | __________ |
| Last Message ID | `jchen-nstest2601-last-ts` | __________ |
| Embedding Model | `text-embedding-3-small` | __________ |
| Dimensions | `1536` | __________ |

---

## Next Steps

After successful import and setup:

1. ✅ Run Schedule Trigger to index existing Slack messages
2. ✅ Activate the workflow
3. ✅ Test by asking a question in Slack
4. ✅ Monitor executions for any errors

For additional troubleshooting, see `TROUBLESHOOTING.md`.
