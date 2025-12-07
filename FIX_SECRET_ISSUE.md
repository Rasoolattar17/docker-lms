# Fix GitHub Secret Detection Issue

GitHub detected a secret (Grafana Cloud API Token) in your commit. Here's how to fix it:

## ✅ What I've Done

1. ✅ Removed the secret token from `grafana-agent-config.yml`
2. ✅ Added `grafana-agent-config.yml` to `.gitignore`
3. ✅ Created `grafana-agent-config.yml.example` as a template

## 🔧 Steps to Fix and Push

### Step 1: Remove the Secret from Git History

Since the secret was already committed, we need to remove it from git history:

```bash
cd Docker/docker-slms5

# Remove the file from git tracking (but keep local copy)
git rm --cached moodle-manual-setup/grafana-agent-config.yml

# Add the updated .gitignore
git add .gitignore

# Add the example file
git add moodle-manual-setup/grafana-agent-config.yml.example

# Amend the previous commit to remove the secret
git commit --amend --no-edit

# Force push (since we're rewriting history)
git push -u origin main --force
```

### Step 2: Restore Your Local Config File

After pushing, restore your local config file with your actual credentials:

```bash
# Copy the example and edit with your credentials
cp moodle-manual-setup/grafana-agent-config.yml.example moodle-manual-setup/grafana-agent-config.yml

# Edit the file and add your actual Grafana credentials
# Use your preferred editor (nano, vim, code, etc.)
```

**Important**: The `grafana-agent-config.yml` file is now in `.gitignore`, so it won't be committed to git.

### Step 3: Verify

```bash
# Check that grafana-agent-config.yml is ignored
git status

# You should NOT see grafana-agent-config.yml in the output
```

## 🔄 Alternative: Create New Commit

If you prefer not to rewrite history:

```bash
cd Docker/docker-slms5

# Remove from git tracking
git rm --cached moodle-manual-setup/grafana-agent-config.yml

# Add updated files
git add .gitignore
git add moodle-manual-setup/grafana-agent-config.yml.example

# Create new commit
git commit -m "Remove Grafana API token and add example config

- Remove grafana-agent-config.yml from git (contains secrets)
- Add grafana-agent-config.yml.example as template
- Update .gitignore to exclude grafana-agent-config.yml"

# Push
git push -u origin main
```

## ⚠️ Important Notes

1. **The secret was exposed**: If this is a production token, consider:
   - Rotating the Grafana Cloud API token
   - Checking Grafana Cloud logs for unauthorized access
   - Creating a new token if needed

2. **Local file is safe**: Your local `grafana-agent-config.yml` file still has your credentials and will continue to work.

3. **Future commits**: The file is now in `.gitignore`, so it won't be accidentally committed again.

## 🔐 Rotate Grafana Token (If Needed)

If you want to rotate your Grafana Cloud API token:

1. Go to Grafana Cloud dashboard
2. Navigate to API Keys section
3. Revoke the old token
4. Create a new token
5. Update your local `grafana-agent-config.yml` with the new token

---

**After completing these steps, your push should succeed!**

