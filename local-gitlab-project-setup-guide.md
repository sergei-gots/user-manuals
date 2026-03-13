# Local Environment Quick Start — actual-project
> Setup local repo and SSH access for GitLab in a few commands

## 1. Clone Repository
- Repo: `actual-project` (GitLab: `https://git.my-company.com/group/actual-project.git`)
- Local folder: `/idea-project/gitproject`
- Command:

<code>
  git clone https://git.my-company.com/group/actual-project.git /idea-projects/gitproject
</code>


## 2. SSH Setup
Check existing keys:

<code>
    ls ~/.ssh
</code>

Generate key if needed:

<code>
    ssh-keygen -t ed25519 -C "your_email@example.com"
</code>

Add public key to GitLab (<b>Profile → SSH Keys → Add new key</b>)

## 3. Test connection:

<code>
    ssh -T git@git.my-company.com
</code>

Switch repo remote to SSH:

<code>
    cd /idea-projects/gitproject
    git remote set-url origin git@git.my-company.com:group/actual-project.git
    git remote -v
</code>

Say 'yes' to confirm using your new key.

### 4. Git Verification

<code>
    git pull 
    git update
</code>

Both should work successfully.