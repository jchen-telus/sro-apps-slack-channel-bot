# 🎯 pdbot1 Workflow Configuration Guide

## ⚙️ Quick Configuration (3 Steps!)

Your workflow now uses **centralized configuration** - you only need to update values in **ONE place**!

### Step 1: Find the CONFIG Node

Look for the bright yellow/orange **CONFIG** node at position `[1344, 560]` in your workflow.

### Step 2: Update These Values

Open the CONFIG node and modify these 4 key values:

```javascript
{
  "channel": "C075PSP9RH8",                                    // ← YOUR SLACK CHANNEL ID
  "vectors_user_id": "user-JPDL1pUq1bydxyndJ5xt",             // ← YOUR TURBOPUFFER USER ID
  "vectors_namespace": "user-JPDL1pUq1bydxyndJ5xt-nstest2601", // ← YOUR TURBOPUFFER NAMESPACE  
  "last_message_identifier": "jchen-nstest2601-last-ts",      // ← YOUR UNIQUE IDENTIFIER
  
  // Leave these as default unless you know what you're doing:
  "embedding_model": "text-embedding-3-small",
  "dimensions": 1536,
  "distance_metric": "cosine_distance",
  "slack_history_limit": 500
}
```

### Step 3: Update 3 Hardcoded Nodes

Unfortunately, some nodes can't use variables. Update these manually:

#### 1️⃣ **Slack Trigger** Node
```json
"channelId": {
  "value": "C075PSP9RH8"  // ← Change to your channel ID
}
```

#### 2️⃣ **Get a message permalink in Slack** Node  
```json
"channelId": {
  "value": "C075PSP9RH8"  // ← Change to your channel ID
}
```

#### 3️⃣ **VectorSearch.Query1** Tool
```json
"workflowInputs": {
  "value": {
    "namespace": "user-JPDL1pUq1bydxyndJ5xt-nstest2601"  // ← Change to your namespace
  }
}
```

---

## 📝 Configuration Values Explained

### `channel`
- **What:** Your Slack channel ID
- **Where to find:** Right-click on channel in Slack → View channel details → Copy ID
- **Example:** `C075PSP9RH8`

### `vectors_user_id`  
- **What:** Your Turbopuffer user identifier
- **Where to find:** From your Turbopuffer account/API
- **Example:** `user-JPDL1pUq1bydxyndJ5xt`

### `vectors_namespace`
- **What:** Your Turbopuffer namespace (combines user ID + custom name)
- **Format:** `{vectors_user_id}-{custom_name}`
- **Example:** `user-JPDL1pUq1bydxyndJ5xt-nstest2601`

### `last_message_identifier`
- **What:** Unique identifier for tracking the last processed message
- **Format:** `{username}-{namespace_suffix}-last-ts`
- **Example:** `jchen-nstest2601-last-ts`

### `embedding_model`
- **What:** The embedding model to use
- **Default:** `text-embedding-3-small`
- **Options:** `text-embedding-3-small`, `text-embedding-3-large`

### `dimensions`
- **What:** Vector dimensions for embeddings
- **Default:** `1536` (for text-embedding-3-small)
- **Note:** Must match your embedding model

### `distance_metric`
- **What:** How to measure similarity between vectors
- **Default:** `cosine_distance`
- **Options:** `cosine_distance`, `euclidean_distance`

### `slack_history_limit`
- **What:** Number of messages to fetch per API call
- **Default:** `500`
- **Max:** `1000` (Slack API limit)

---

## ✅ Configuration Checklist

Before running the workflow, verify:

- [ ] CONFIG node has your Slack channel ID
- [ ] CONFIG node has your Turbopuffer user ID
- [ ] CONFIG node has your Turbopuffer namespace
- [ ] CONFIG node has your unique last_message_identifier
- [ ] Slack Trigger node has matching channel ID
- [ ] Get permalink node has matching channel ID
- [ ] VectorSearch.Query1 has matching namespace
- [ ] All 4 credentials are configured (see IMPORT_SETUP.md)

---

## 🔧 Advanced: Environment Variables

For production, use environment variables instead of hardcoded values:

### 1. Update CONFIG Node:
```javascript
{
  "channel": "={{ $env.SLACK_CHANNEL_ID }}",
  "vectors_user_id": "={{ $env.TURBOPUFFER_USER_ID }}",
  "vectors_namespace": "={{ $env.TURBOPUFFER_NAMESPACE }}",
  "last_message_identifier": "={{ $env.LAST_MESSAGE_ID }}"
}
```

### 2. Set environment variables:
```bash
export SLACK_CHANNEL_ID="C075PSP9RH8"
export TURBOPUFFER_USER_ID="user-JPDL1pUq1bydxyndJ5xt"
export TURBOPUFFER_NAMESPACE="user-JPDL1pUq1bydxyndJ5xt-nstest2601"
export LAST_MESSAGE_ID="jchen-nstest2601-last-ts"
```

### 3. Or use `.env` file:
```bash
# .env
SLACK_CHANNEL_ID=C075PSP9RH8
TURBOPUFFER_USER_ID=user-JPDL1pUq1bydxyndJ5xt
TURBOPUFFER_NAMESPACE=user-JPDL1pUq1bydxyndJ5xt-nstest2601
LAST_MESSAGE_ID=jchen-nstest2601-last-ts
```

**Benefits:**
- ✅ Different configs per environment (dev/staging/prod)
- ✅ No secrets in workflow JSON
- ✅ Easy CI/CD deployment

---

## 🚨 Common Mistakes

### ❌ Mistake 1: Mismatched channel IDs
**Problem:** CONFIG has one channel, but Slack Trigger has another  
**Solution:** Make sure all 3 places have the SAME channel ID

### ❌ Mistake 2: Wrong namespace format
**Problem:** Namespace doesn't match `{user_id}-{suffix}` format  
**Solution:** Use format: `user-XXXXX-your-namespace-name`

### ❌ Mistake 3: Forgetting hardcoded nodes
**Problem:** Updated CONFIG but forgot Slack Trigger  
**Solution:** Always update all 4 places (CONFIG + 3 hardcoded nodes)

### ❌ Mistake 4: Wrong last_message_identifier  
**Problem:** Identifier doesn't match what was used initially  
**Solution:** Keep it consistent across workflow runs

---

## 📊 Configuration Impact

| Config Value | Used By | Impact if Wrong |
|--------------|---------|-----------------|
| `channel` | Most nodes | Wrong Slack channel targeted |
| `vectors_namespace` | Turbopuffer nodes | Wrong vector database |
| `vectors_user_id` | Embedding nodes | Wrong user tracking |
| `last_message_identifier` | Query nodes | Can't track last message |
| `embedding_model` | Embedding API | Wrong model used |
| `dimensions` | Embedding API | Vector size mismatch |

---

## 🎓 Next Steps

1. ✅ Configure the workflow (this guide)
2. 📚 Set up credentials (see IMPORT_SETUP.md)
3. 🧪 Test the workflow
4. 📖 Read troubleshooting (see TROUBLESHOOTING.md)
5. 🔄 Set up version control (see VERSION_CONTROL_BEST_PRACTICES.md)

---

## 💡 Pro Tips

1. **Use meaningful names** for your namespace (e.g., `prod-support-channel`)
2. **Document your values** somewhere safe (password manager)
3. **Test in dev first** before running on production channels
4. **Keep identifiers consistent** across workflow updates
5. **Use environment variables** for multi-environment setups

---

Need help? Check:
- **Setup:** IMPORT_SETUP.md
- **Errors:** TROUBLESHOOTING.md  
- **Version Control:** VERSION_CONTROL_BEST_PRACTICES.md
- **Refactoring:** REFACTOR_VARIABLES.md
