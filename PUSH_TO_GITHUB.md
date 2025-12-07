# Quick Guide: Push to GitHub

## 🚀 Quick Commands (Copy & Paste)

### Step 1: Navigate to Project Directory
```bash
cd Docker/docker-slms5
```

### Step 2: Initialize Git Repository
```bash
git init
```

### Step 3: Add All Files
```bash
git add .
```

### Step 4: Create Initial Commit
```bash
git commit -m "Initial commit: Docker Moodle SLMS5 stack with monitoring"
```

### Step 5: Add GitHub Remote
**Replace `YOUR_USERNAME` with your GitHub username**

**Option A - HTTPS:**
```bash
git remote add origin https://github.com/YOUR_USERNAME/docker-slms5.git
```

**Option B - SSH (Recommended):**
```bash
git remote add origin git@github.com:YOUR_USERNAME/docker-slms5.git
```

### Step 6: Rename Branch to Main
```bash
git branch -M main
```

### Step 7: Push to GitHub
```bash
git push -u origin main
```

---

## 📋 Complete Command Sequence

Copy and paste this entire block (replace `YOUR_USERNAME`):

```bash
cd Docker/docker-slms5
git init
git add .
git commit -m "Initial commit: Docker Moodle SLMS5 stack with monitoring"
git remote add origin https://github.com/YOUR_USERNAME/docker-slms5.git
git branch -M main
git push -u origin main
```

---

## ⚠️ Before Pushing: Create GitHub Repository

1. Go to https://github.com/new
2. Repository name: `docker-slms5`
3. Description: "Docker Compose stack for Moodle SLMS5 with monitoring"
4. Choose Public or Private
5. **DO NOT** check "Initialize with README"
6. Click "Create repository"

---

## 🔐 Authentication

### If Using HTTPS:
- Username: Your GitHub username
- Password: Use a **Personal Access Token** (not your password)
  - Create token: https://github.com/settings/tokens
  - Select `repo` scope

### If Using SSH:
- Make sure you have SSH key added to GitHub
- Check: `ssh -T git@github.com`

---

## ✅ Verify Upload

After pushing, visit:
```
https://github.com/YOUR_USERNAME/docker-slms5
```

You should see:
- ✅ README.md
- ✅ .gitignore
- ✅ moodle-manual-setup/ directory
- ✅ Configuration files

---

## 📝 What Gets Pushed?

**Included:**
- ✅ Dockerfile
- ✅ docker-compose.yml
- ✅ Configuration files (apache-config.conf, php-moodle.ini, etc.)
- ✅ README.md
- ✅ Documentation files

**Excluded (via .gitignore):**
- ❌ moodle-source/ (should be cloned separately)
- ❌ moodledata/ (user data)
- ❌ config.php (sensitive)
- ❌ SSL certificates
- ❌ Backup files
- ❌ node_modules/ and vendor/

---

## 🆘 Troubleshooting

### "Permission denied"
- **HTTPS**: Use Personal Access Token instead of password
- **SSH**: Add SSH key to GitHub account

### "Repository not found"
- Check repository name matches
- Verify you have access to the repository

### "Large files detected"
- Ensure .gitignore is working: `git status` should not show moodle-source/
- If needed: `git rm --cached -r moodle-source/`

---

## 📚 More Details

See `GITHUB_SETUP.md` for detailed instructions and explanations.

