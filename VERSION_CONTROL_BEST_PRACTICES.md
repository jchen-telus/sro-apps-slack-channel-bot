# n8n Workflow Version Control Best Practices

## Current Approach: JSON Files ✅

You're currently using **JSON export files**, which is a good starting point, but there are better approaches for production use.

---

## Recommended Approaches (Best to Good)

### 🥇 **Option 1: n8n with Git Integration (BEST)**

**Use n8n's built-in Git integration** (available in n8n Cloud or self-hosted with Git setup)

**Pros:**
- ✅ Automatic version control
- ✅ Built directly into n8n UI
- ✅ Track changes with commits
- ✅ Branch management
- ✅ Easy rollback
- ✅ Collaboration-friendly
- ✅ Audit trail of who changed what

**Setup:**
1. Go to n8n Settings → Version Control
2. Connect your GitHub/GitLab repository
3. Configure auto-sync or manual commits
4. Changes are automatically tracked

**When to use:** Production environments, team collaboration, need for audit trails

---

### 🥈 **Option 2: n8n CLI + Git (RECOMMENDED FOR YOUR CASE)**

**Export workflows via CLI and commit to Git**

**Pros:**
- ✅ Full version control
- ✅ Works with any n8n instance
- ✅ Can automate with scripts
- ✅ Better diffs than JSON exports
- ✅ Can split credentials from workflows

**Setup:**

```bash
# Install n8n CLI
npm install -g n8n

# Export workflow
n8n export:workflow --id=<workflow-id> --output=./workflows/

# Or export all workflows
n8n export:workflow --all --output=./workflows/

# Commit to Git
git add workflows/
git commit -m "Update pdbot1 workflow"
git push
```

**Project Structure:**
```
n8n-workflows/
├── .gitignore              # Ignore credentials
├── README.md
├── workflows/
│   ├── pdbot1.json
│   ├── pdbotsub1.json
│   └── ...
├── credentials/            # Gitignored - store separately
│   └── .env.example        # Template only
└── docs/
    ├── SETUP.md
    └── TROUBLESHOOTING.md
```

**When to use:** Self-hosted n8n, need automation, multiple workflows

---

### 🥉 **Option 3: Manual JSON Export + Git (WHAT YOU'RE DOING)**

**Your current approach: Export JSON manually**

**Pros:**
- ✅ Simple to understand
- ✅ Works with any n8n instance
- ✅ No additional tools needed
- ✅ Good for small projects

**Cons:**
- ❌ Manual process (easy to forget)
- ❌ Includes credential IDs (security concern)
- ❌ Large diffs in JSON
- ❌ No automatic tracking

**Improvements for your current approach:**

#### 1. **Clean the JSON before committing:**

```bash
# Remove credential data before committing
# Create a script: clean-workflow.sh
#!/bin/bash
cat pdbot1.json | \
  jq 'del(.nodes[].credentials)' | \
  jq 'del(.meta.instanceId)' | \
  jq 'del(.versionId)' > pdbot1-clean.json
```

#### 2. **Use `.gitignore`:**

```gitignore
# .gitignore for n8n workflows
*.env
credentials/
.n8n/
*-with-creds.json
instanceId
```

#### 3. **Version control structure:**

```
pdbot1/
├── .gitignore
├── README.md
├── IMPORT_SETUP.md
├── TROUBLESHOOTING.md
├── pdbot1.json              # Main workflow (creds removed)
├── pdbot1-config.example.md # Config template
└── scripts/
    ├── export.sh            # Export from n8n
    └── clean.sh             # Remove sensitive data
```

**When to use:** Small projects, single developer, occasional updates

---

### 🔧 **Option 4: n8n-nodes-base Export (ADVANCED)**

**Use n8n's programmatic API**

```javascript
// export-workflow.js
const n8n = require('n8n-core');

async function exportWorkflow() {
  const workflow = await n8n.workflows.get('workflow-id');
  
  // Remove credentials
  workflow.nodes.forEach(node => {
    delete node.credentials;
  });
  
  // Save to file
  fs.writeFileSync('workflow.json', JSON.stringify(workflow, null, 2));
}
```

**When to use:** Automated CI/CD pipelines, multiple environments

---

## Recommended Solution for You

Based on your setup, I recommend **Option 2: n8n CLI + Git**

### Implementation Steps:

#### 1. **Install n8n CLI:**
```bash
npm install -g n8n
```

#### 2. **Create a proper repository structure:**
```bash
mkdir -p ~/n8n-workflows/{workflows,docs,scripts}
cd ~/n8n-workflows
git init
```

#### 3. **Create export script:**

**`scripts/export-workflows.sh`:**
```bash
#!/bin/bash

# Export all workflows
n8n export:workflow --all --output=./workflows/ --pretty

# Clean sensitive data
for file in workflows/*.json; do
  # Remove instance-specific data
  jq 'del(.meta.instanceId) | del(.versionId)' "$file" > "${file}.tmp"
  mv "${file}.tmp" "$file"
done

echo "✅ Workflows exported and cleaned"
```

#### 4. **Create `.gitignore`:**
```gitignore
# Credentials
credentials/
*.env
.env.*

# n8n runtime
.n8n/
node_modules/

# Sensitive data
*-with-credentials.json
instanceId

# System
.DS_Store
Thumbs.db
```

#### 5. **Set up Git hooks (optional):**

**`.git/hooks/pre-commit`:**
```bash
#!/bin/bash
# Check for credential leaks before commit

if grep -r "\"id\":.*\"name\":.*httpBearerAuth" workflows/; then
  echo "⚠️  Warning: Credentials detected in workflow files"
  echo "Run: scripts/clean.sh before committing"
  exit 1
fi
```

#### 6. **Document your workflow:**

Create a `workflows/README.md`:
```markdown
# n8n Workflows

## Workflows
- **pdbot1** - Main Slack bot workflow
- **pdbotsub1** - Vector search sub-workflow

## Setup
1. Import workflows via n8n UI
2. Configure credentials (see IMPORT_SETUP.md)
3. Update configuration nodes

## Version Control
- Export: `npm run export`
- Commit: `git add . && git commit -m "Update workflows"`
```

---

## Security Best Practices

### ⚠️ **Never commit:**
- API keys
- OAuth tokens
- Bearer tokens
- Database passwords
- Credential IDs (if possible)

### ✅ **Always commit:**
- Workflow logic
- Node configurations (without credentials)
- Documentation
- Example configurations

### 🔒 **Use environment variables:**

Instead of hardcoding in workflows, reference env vars:
```javascript
// In Set node
{
  "api_key": "={{ $env.FUELIX_API_KEY }}"
}
```

---

## Comparison Table

| Feature | Manual Export | n8n CLI | n8n Git Integration |
|---------|---------------|---------|---------------------|
| Ease of setup | ⭐⭐⭐ | ⭐⭐ | ⭐ |
| Automation | ❌ | ✅ | ✅✅ |
| Credential safety | ⚠️ | ✅ | ✅✅ |
| Team collaboration | ⚠️ | ✅ | ✅✅ |
| Audit trail | ❌ | ✅ | ✅✅ |
| Rollback | Manual | ✅ | ✅✅ |
| Cost | Free | Free | Cloud only |

---

## Your Next Steps

1. **Short term (immediate):**
   - ✅ Keep using JSON exports (you're doing it right!)
   - ✅ Add `.gitignore` to exclude credentials
   - ✅ Clean credential IDs from pdbot1.json before commits

2. **Medium term (next week):**
   - 📦 Set up n8n CLI
   - 🔧 Create export automation script
   - 📝 Document your workflows better

3. **Long term (if scaling):**
   - 🚀 Consider n8n Git integration
   - 🔄 Set up CI/CD for workflow deployment
   - 👥 Implement team workflow review process

---

## Conclusion

Your current approach is **fine for getting started**, but for production:
- **Use n8n CLI + Git** for better automation
- **Remove credentials** before committing
- **Document thoroughly** (which you're already doing! ✅)

Would you like me to set up the CLI export script for you?
