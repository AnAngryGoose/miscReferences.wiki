# **Git Reference**

https://git-scm.com/book/en/v2 
Cheat Sheet: Common Commands
| Action | Command |
|---|---|
| Check changes | ``git status`` |
| View diff | `git diff ` or `git diff --unstaged` |
| Stage changes | `git add . (all current dir)` , `git add <filename> <filename2>` or `git add -A (deletions)` | 
| Commit Changes| `git commit -m "change message"` | 
| Push Changes | `git push -u origin main` |
| Undo local edits | ``git restore filename (Reverts file to last commit)`` |
| Undo Changes | `git add forgotten_file` --> `git commit --amend` |
| Unstage file | ``git restore --staged filename`` |
| Pull updates | ``git pull (If you edited on another machine)`` |

# **Overview**
 * Infrastructure as Code (IaC): Your server is replaceable; your configuration is the gold.
 * Secrets stay Local: Passwords and API keys never leave the server (ignored via .gitignore).
 * Commit Often: Every working change gets saved. If it breaks, we revert.
# **2. Phase 1: Initialization (One-Time Setup)**
Run this only once when setting up a new server or repo.
### Step A: Repo Creation
 * Navigate to Root: `cd ~/homelab/docker/`
 * Initialize: `git init`
 * Configure User:
 ```
git config user.name "Your Name"
git config user.email "you@example.com"
```

### Step B: The Ignore Rules (Crucial)
Create .gitignore in the root folder (~/homelab/docker/.gitignore) with this exact content:
```
# Secrets (NEVER COMMIT THESE) 
**/.env
**/.env.*
**/secrets/

# System Junk
.DS_Store
Thumbs.db
**/.git/   # Ignore nested git repos (submodules)

# Large Data (If mapped inside docker folder)
**/data/
**/mysql/
**/influxdb/ 
```

### Step C: First Push
 * Create Repo on GitHub: Create an empty repo (no README).
 * Link Remote:
```
git remote add origin https://github.com/YourUser/homelab-backup.git
git branch -M main
```
 * Push:
```
git add .
git commit -m "Initial backup"
git push -u origin main
```

# **3. Phase 2: The Daily Workflow (Routine Backup)**
Run this whenever you change a compose.yaml, or any other file.
### Step A: Check Status
See what files changed before you save them.
```
cd ~/homelab/docker
git status
```

 * **Green:** Staged for commit.
 * **Red:** Modified but not staged.
 * **Check:** Ensure no .env files are listed!

### Step B: Stage & Commit
#### 1. Stage ALL changes (respects .gitignore)
`git add .`

#### 2. Commit with a message (Be descriptive!)
`git commit -m "Added Glances widgets to Homepage"`

### Step C: Push to Cloud
`git push`

# **Phase 3: Disaster Recovery (Restoring from Backup)**
Use this if your M920q drive dies and you need to rebuild on a fresh Ubuntu install.
### Step A: Clone Repo
#### 1. Install Git
`sudo apt update && sudo apt install git -y`

#### 2. Clone your config
`git clone https://github.com/YourUser/homelab-backup.git ~/homelab/docker`

### Step B: Restore Secrets (The Manual Part)

Since .env files were ignored, you must recreate them.
 * Navigate: `cd ~/homelab/docker/core`
 * Create: `micro .env`
 * Fill: Paste your API keys and passwords (hopefully you saved these in a password manager like Bitwarden!).
### Step C: Spin Up
```
cd ~/homelab/docker/core
docker compose up -d
```

# **5. Phase 4: Troubleshooting Git Issues**
## **Issue**: "Submodule" Error (Nested .git folders)
 * Symptom: GitHub shows a gray folder icon that you can't click.
 * Fix:
#### 1. Remove the nested git folder
` rm -rf path/to/subfolder/.git`
#### 2. Remove from Git's index (don't delete file)
`git rm --cached path/to/subfolder`

#### 3. Re-add as normal files
```
git add .
git commit -m "Fixed submodule"
```

## **Issue**: "Secret Committed by Accident"
 * Symptom: You pushed a .env file to GitHub.
 * Fix:
#### 1. Remove file from Git (keep local copy)
`git rm --cached core/.env`

#### 2. Update .gitignore to ensure it stays ignored
`echo "core/.env" >> .gitignore`

#### 3. Commit removal
```
git commit -m "Removed accidental secret"
git push
```

   * **Important**: Rotate that key/password immediately. Once it hits GitHub history, consider it compromised.

