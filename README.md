# 🤖 pdbot1 - Slack AI Bot with Vector Search

A powerful n8n workflow that creates an AI-powered Slack bot with vector search capabilities using Turbopuffer and OpenAI embeddings.

## 📋 Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Documentation](#documentation)
- [Configuration](#configuration)
- [Files](#files)
- [Architecture](#architecture)
- [Features](#features)
- [Troubleshooting](#troubleshooting)

---

## 🎯 Overview

**pdbot1** is an intelligent Slack bot that:
- ✅ Answers questions using historical Slack messages
- ✅ Uses vector embeddings for semantic search
- ✅ Stores conversation context in Turbopuffer vector database
- ✅ Classifies messages as questions vs. informational
- ✅ Provides cited sources with Slack permalinks
- ✅ Processes Slack message history incrementally

### How It Works

1. **Listens** to Slack messages via trigger
2. **Classifies** if the message is a question
3. **Searches** vector database for relevant historical messages
4. **Generates** AI response with citations
5. **Updates** Slack with the answer
6. **Vectorizes** new Q&A pairs for future searches

---

## 🚀 Quick Start

### Prerequisites

- n8n instance (self-hosted or cloud)
- Slack workspace with bot permissions
- Turbopuffer account (vector database)
- OpenAI API key (or compatible API via FuelIX)

### Installation Steps

**1. Import the Workflows**

```bash
# Import main workflow
Import pdbot1.json into n8n

# Import subworkflow
Import pdbotsub1.json into n8n
```

**2. Configure Credentials** (see [IMPORT_SETUP.md](IMPORT_SETUP.md))

You need 4 credentials:
- Slack API (OAuth token)
- Turbopuffer Bearer Token
- FuelIX API Key
- OpenAI API Key

**3. Update Configuration** (see [CONFIGURATION_GUIDE.md](CONFIGURATION_GUIDE.md))

Update the **CONFIG** node in both workflows:

```javascript
{
  "channel": "YOUR_SLACK_CHANNEL_ID",
  "vectors_user_id": "YOUR_TURBOPUFFER_USER_ID",
  "vectors_namespace": "YOUR_NAMESPACE",
  "last_message_identifier": "YOUR_IDENTIFIER"
}
```

**4. Update 3 Hardcoded Values**

- Slack Trigger: channel ID
- Get Permalink tool: channel ID  
- VectorSearch.Query1: namespace

**5. Activate & Test**

```bash
# Activate both workflows in n8n
# Send a test message in your Slack channel
# Bot should respond if it's a question!
```

---

## 📚 Documentation

| Document | Purpose |
|----------|---------|
| **[CONFIGURATION_GUIDE.md](CONFIGURATION_GUIDE.md)** ⭐ | Complete configuration instructions |
| **[IMPORT_SETUP.md](IMPORT_SETUP.md)** | Credential setup guide |
| **[TROUBLESHOOTING.md](TROUBLESHOOTING.md)** | Error solutions & fixes |
| **[VERSION_CONTROL_BEST_PRACTICES.md](VERSION_CONTROL_BEST_PRACTICES.md)** | Git workflow strategies |

**Start Here:** Read **CONFIGURATION_GUIDE.md** first!

---

## ⚙️ Configuration

### Main Workflow (pdbot1.json)

**CONFIG Node** - Centralized configuration:

```javascript
{
  // === REQUIRED: Update these 4 values ===
  "channel": "C075PSP9RH8",                                    
  "vectors_user_id": "user-JPDL1pUq1bydxyndJ5xt",             
  "vectors_namespace": "user-JPDL1pUq1bydxyndJ5xt-nstest2601",
  "last_message_identifier": "jchen-nstest2601-last-ts",
  
  // === DEFAULT: Usually don't need to change ===
  "embedding_model": "text-embedding-3-small",
  "dimensions": 1536,
  "distance_metric": "cosine_distance",
  "slack_history_limit": 500
}
```

### Subworkflow (pdbotsub1.json)

**CONFIG Node** - Vector search configuration:

```javascript
{
  "vectors_namespace": "user-JPDL1pUq1bydxyndJ5xt-nstest2601",
  "vectors_user": "JPDL1pUq1bydxyndJ5xt",
  "model": "text-embedding-3-small",
  "dimensions": 1536,
  "distance_metric": "cosine_distance",
  "top_k": 20
}
```

**⚠️ Important:** Both workflows must use the **same namespace and user ID**!

---

## 📁 Files

```
pdbot1/
├── README.md                              ← You are here
├── pdbot1.json                            ← Main workflow
├── pdbotsub1.json                         ← Vector search subworkflow
├── CONFIGURATION_GUIDE.md                 ← Setup instructions ⭐
├── IMPORT_SETUP.md                        ← Credential setup
├── TROUBLESHOOTING.md                     ← Error solutions
└── VERSION_CONTROL_BEST_PRACTICES.md      ← Git workflow guide
```

---

## 🏗️ Architecture

### Main Workflow (pdbot1)

```
Slack Trigger
    ↓
Validate Message
    ↓
Question Classifier (GPT-4o-mini)
    ↓
Is Question? → Yes → Initial Reply
                        ↓
                   Vector Search (calls pdbotsub1)
                        ↓
                   AI Agent (Gemini 2.5 Flash)
                        ↓
                   Update Slack Message
```

### Vectorization Workflow

```
Schedule Trigger
    ↓
Fetch Slack History (paginated)
    ↓
Filter Messages (Q&A pairs only)
    ↓
Create Embeddings (batched)
    ↓
Store in Turbopuffer
```

### Subworkflow (pdbotsub1)

```
Workflow Input (query)
    ↓
Create Query Embedding
    ↓
Search Turbopuffer
    ↓
Return Top 20 Results
```

---

## ✨ Features

### 🔍 **Semantic Search**
- Understands meaning, not just keywords
- Finds relevant answers even with different wording
- Ranks results by similarity

### 💬 **Question Detection**
- AI classifier determines if message needs response
- Avoids responding to statements
- Reduces noise and unnecessary bot activity

### 📚 **Contextual Answers**
- Cites exact Slack messages with permalinks
- Returns 2-5 most relevant sources
- Concise 3-5 sentence responses

### 🔄 **Incremental Indexing**
- Only processes new messages since last run
- Efficient pagination (handles 1000s of messages)
- Rate-limited to stay within Slack API limits (50 RPM)

### 🎯 **Smart Chunking**
- Handles long Q&A pairs by splitting intelligently
- Token-aware batching for embeddings API
- Overlap between chunks for context

### 🔐 **Centralized Config**
- Single CONFIG node for easy setup
- Consistent configuration across workflow
- Environment variable support for multi-env

---

## 🔧 Troubleshooting

### Error: "namespace not found"

**Cause:** Turbopuffer namespace doesn't exist or is misspelled

**Fix:**
1. Check CONFIG node has correct `vectors_namespace`
2. Verify namespace exists in Turbopuffer dashboard
3. Run vectorization workflow first to create namespace

**See:** [TROUBLESHOOTING.md](TROUBLESHOOTING.md#namespace-not-found)

---

### Error: "The resource you are requesting could not be found"

**Cause:** No last_ts vector exists in database (first run)

**Fix:** This is normal! The workflow will create it automatically.

**See:** [TROUBLESHOOTING.md](TROUBLESHOOTING.md#resource-not-found)

---

### Bot Not Responding

**Checklist:**
- [ ] Workflow is activated
- [ ] Slack trigger is configured for correct channel
- [ ] Message is recognized as a question
- [ ] Bot has permissions in Slack channel
- [ ] Credentials are valid

**See:** [TROUBLESHOOTING.md](TROUBLESHOOTING.md#bot-not-responding)

---

### Common Issues

| Issue | Solution |
|-------|----------|
| Namespace errors | Update CONFIG + 3 hardcoded nodes |
| Empty responses | Check vector database has data |
| Rate limits | Workflow already rate-limited (50 RPM) |
| Credential errors | Re-authenticate in n8n |
| Embeddings fail | Verify FuelIX/OpenAI API key |

**Full Guide:** [TROUBLESHOOTING.md](TROUBLESHOOTING.md)

---

## 🎓 Advanced Topics

### Environment Variables

For multi-environment deployments (dev/staging/prod):

```javascript
// CONFIG node
{
  "channel": "={{ $env.SLACK_CHANNEL_ID }}",
  "vectors_namespace": "={{ $env.TURBOPUFFER_NAMESPACE }}"
}
```

**See:** [CONFIGURATION_GUIDE.md#advanced-environment-variables](CONFIGURATION_GUIDE.md#advanced-environment-variables)

---

### Version Control

Best practices for managing workflow changes:

```bash
# Export workflow
curl -u user:pass http://n8n/api/v1/workflows/ID > pdbot1.json

# Commit changes
git add pdbot1.json
git commit -m "feat: update vector search parameters"
```

**See:** [VERSION_CONTROL_BEST_PRACTICES.md](VERSION_CONTROL_BEST_PRACTICES.md)

---

### Scaling

**For high-volume channels:**

1. Increase `slack_history_limit` (up to 1000)
2. Adjust chunking parameters in Code nodes
3. Use Redis for caching (optional)
4. Consider dedicated Turbopuffer namespace per channel

---

## 📊 Configuration Reference

### Required Values

| Setting | Where to Find | Example |
|---------|---------------|---------|
| `channel` | Slack → Channel details → Copy ID | `C075PSP9RH8` |
| `vectors_user_id` | Turbopuffer account | `user-JPDL1pUq1bydxyndJ5xt` |
| `vectors_namespace` | Custom (format: user-X-name) | `user-X-nstest2601` |
| `last_message_identifier` | Custom unique ID | `jchen-nstest2601-last-ts` |

### Optional Tuning

| Setting | Default | Purpose |
|---------|---------|---------|
| `embedding_model` | `text-embedding-3-small` | Embedding quality vs cost |
| `dimensions` | `1536` | Vector size (model-dependent) |
| `distance_metric` | `cosine_distance` | Similarity calculation |
| `slack_history_limit` | `500` | Messages per API call |
| `top_k` (subworkflow) | `20` | Max search results |

---

## 🤝 Contributing

Found a bug or have an improvement?

1. Document the issue clearly
2. Test your fix
3. Export updated workflow
4. Share changes (via file or pull request)

---

## 📝 License

This workflow is provided as-is for internal use.

---

## 🙏 Credits

- **n8n** - Workflow automation platform
- **Turbopuffer** - Vector database
- **OpenAI** - Embeddings and LLM
- **Slack** - Communication platform

---

## 🆘 Need Help?

1. **Check docs first:**
   - [CONFIGURATION_GUIDE.md](CONFIGURATION_GUIDE.md)
   - [TROUBLESHOOTING.md](TROUBLESHOOTING.md)

2. **Review workflow execution:**
   - Check n8n execution logs
   - Look for error messages in nodes

3. **Common fixes:**
   - Verify all 4 credentials
   - Update CONFIG node
   - Check namespace exists
   - Confirm Slack permissions

---

**Version:** 1.0  
**Last Updated:** February 2026  
**Status:** ✅ Production Ready
