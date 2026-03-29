# Installing Superpowers Optimized for Qwen Code

## Option A — Extension install (recommended)

Qwen Code natively supports Claude Code Marketplace plugins:

```bash
qwen extensions install jojo1992341/superpowers-optimized
```

Restart Qwen Code. Done.

---

## Option B — Manual install

### Prerequisites

- Node.js ≥ 20
- Git

### 1. Clone

```bash
git clone https://github.com/jojo1992341/superpowers-optimized.git ~/.qwen/superpowers-optimized
```

### 2. Create the skills symlink

```bash
mkdir -p ~/.qwen/skills
rm -rf ~/.qwen/skills/superpowers
ln -s ~/.qwen/superpowers-optimized/skills ~/.qwen/skills/superpowers
```

**Windows (PowerShell):**

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.qwen\skills"
Remove-Item -Recurse -Force "$env:USERPROFILE\.qwen\skills\superpowers" -ErrorAction SilentlyContinue
New-Item -ItemType Junction `
    -Path "$env:USERPROFILE\.qwen\skills\superpowers" `
    -Target "$env:USERPROFILE\.qwen\superpowers-optimized\skills"
```

### 3. Enable skills and hooks in `~/.qwen/settings.json`

Create or edit `~/.qwen/settings.json` and merge:

```json
{
  "experimental": {
    "skills": true
  }
}
```

For the full hooks configuration (safety guards, session routing, stop reminders),
copy the contents of `qwen-settings-hooks.json` (at the repo root) into your
`~/.qwen/settings.json`.

### 4. Restart Qwen Code

```bash
qwen --experimental-hooks
```

To avoid passing the flag every session:

```bash
echo "alias qwen='qwen --experimental-hooks'" >> ~/.bashrc   # or ~/.zshrc
source ~/.bashrc
```

### 5. Verify

```bash
ls -la ~/.qwen/skills/superpowers
```

Ask Qwen Code: "do you have superpowers?"

---

## Update

```bash
cd ~/.qwen/superpowers-optimized && git pull
```

## Uninstall

```bash
rm -rf ~/.qwen/skills/superpowers
rm -rf ~/.qwen/superpowers-optimized
# Remove "experimental.skills" and "hooks" entries from ~/.qwen/settings.json
```
