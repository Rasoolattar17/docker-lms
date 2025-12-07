# GitHub Setup Guide

This guide will walk you through pushing your Docker Moodle SLMS5 project to GitHub.

## Prerequisites

- GitHub account
- Git installed on your system
- SSH key set up with GitHub (recommended) or use HTTPS with personal access token

## Step-by-Step Instructions

### Step 1: Check Current Git Status

First, check if this directory is already a git repository:

```bash
cd Docker/docker-slms5
git status
```

If you see "not a git repository", proceed to Step 2. If it's already a git repo, skip to Step 4.

### Step 2: Initialize Git Repository

```bash
# Navigate to project directory
cd Docker/docker-slms5

# Initialize git repository
git init

# Check status
git status
```

### Step 3: Create GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the **"+"** icon in the top right corner
3. Select **"New repository"**
4. Fill in the details:
   - **Repository name**: `docker-slms5` (or your preferred name)
   - **Description**: "Docker Compose stack for Moodle SLMS5 with monitoring"
   - **Visibility**: Choose Public or Private
   - **DO NOT** initialize with README, .gitignore, or license (we already have these)
5. Click **"Create repository"**

### Step 4: Add Remote Repository

After creating the repository on GitHub, copy the repository URL. Then run:

**For HTTPS:**
```bash
git remote add origin https://github.com/YOUR_USERNAME/docker-slms5.git
```

**For SSH (recommended):**
```bash
git remote add origin git@github.com:YOUR_USERNAME/docker-slms5.git
```

Replace `YOUR_USERNAME` with your actual GitHub username.

### Step 5: Stage Files

```bash
# Check what will be committed
git status

# Add all files (respects .gitignore)
git add .

# Verify what's staged
git status
```

**Important**: The `.gitignore` file will automatically exclude:
- `moodle-source/` directory
- `moodledata/` directory
- `config.php` files
- SSL certificates
- Backup files
- Node modules and vendor directories

### Step 6: Commit Files

```bash
# Create initial commit
git commit -m "Initial commit: Docker Moodle SLMS5 stack with monitoring

- Docker Compose configuration for Moodle, MySQL, and monitoring stack
- PHP 8.2 with Apache configuration
- cAdvisor, Node Exporter, and Grafana Agent integration
- Complete documentation and setup guides
- Backup and restore scripts
- SSL support ready"
```

### Step 7: Push to GitHub

```bash
# Push to main branch (or master if that's your default)
git branch -M main
git push -u origin main
```

If you're using HTTPS and haven't set up credentials, you'll be prompted for:
- **Username**: Your GitHub username
- **Password**: Use a Personal Access Token (not your GitHub password)

### Step 8: Verify Upload

1. Go to your GitHub repository page
2. Refresh the page
3. You should see all your files including:
   - `README.md`
   - `.gitignore`
   - `moodle-manual-setup/` directory with configuration files
   - Documentation files

## Common Commands Reference

### Daily Workflow

```bash
# Check status
git status

# Add specific files
git add filename.txt

# Add all changes
git add .

# Commit changes
git commit -m "Description of changes"

# Push to GitHub
git push

# Pull latest changes
git pull
```

### Viewing Changes

```bash
# See what files changed
git status

# See detailed changes
git diff

# See commit history
git log --oneline
```

### Updating Remote URL

If you need to change the remote URL:

```bash
# View current remote
git remote -v

# Update remote URL
git remote set-url origin NEW_URL
```

## Troubleshooting

### Authentication Issues

**Problem**: "Permission denied" or authentication errors

**Solution for HTTPS:**
1. Create a Personal Access Token:
   - Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
   - Generate new token with `repo` scope
   - Use this token as password when pushing

**Solution for SSH:**
1. Generate SSH key: `ssh-keygen -t ed25519 -C "your_email@example.com"`
2. Add to SSH agent: `eval "$(ssh-agent -s)"` then `ssh-add ~/.ssh/id_ed25519`
3. Copy public key: `cat ~/.ssh/id_ed25519.pub`
4. Add to GitHub: Settings → SSH and GPG keys → New SSH key

### Large Files Warning

**Problem**: Git warns about large files

**Solution**: 
- Ensure `.gitignore` is properly excluding `moodle-source/` and `moodledata/`
- If accidentally committed, remove from git: `git rm --cached -r moodle-source/`

### Merge Conflicts

**Problem**: "Your branch and 'origin/main' have diverged"

**Solution**:
```bash
# Pull and merge
git pull origin main

# Or rebase
git pull --rebase origin main
```

## Next Steps

After pushing to GitHub:

1. **Add Repository Description**: Go to repository settings and add a description
2. **Add Topics**: Add topics like `docker`, `moodle`, `docker-compose`, `monitoring`
3. **Create Releases**: Tag important versions: `git tag v1.0.0 && git push origin v1.0.0`
4. **Set Up GitHub Actions**: Consider adding CI/CD workflows
5. **Add License**: If needed, add a LICENSE file

## Security Checklist

Before pushing, ensure:

- ✅ No passwords in `docker-compose.yml` (use environment variables)
- ✅ No SSL certificates committed
- ✅ No `config.php` with database credentials
- ✅ `.gitignore` properly configured
- ✅ Sensitive data excluded

## Quick Reference

```bash
# Complete setup from scratch
cd Docker/docker-slms5
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/docker-slms5.git
git push -u origin main
```

---

**Need Help?** Check GitHub's official documentation: https://docs.github.com/en/get-started

