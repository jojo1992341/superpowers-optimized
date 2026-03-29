# Superpowers for Qwen Code

Complete guide for using Superpowers with [Qwen Code](https://github.com/QwenLM/qwen-code).

## Quick Install

Qwen Code natively supports Claude Code Marketplace plugins, so the fastest path is:

```bash
qwen extensions install REPOZY/superpowers-optimized
```

Qwen Code converts `plugin.json` to its own extension format automatically and
installs skills and agents. Restart Qwen Code and verify by asking:
"do you have superpowers?"

---

## Manual Installation

Use this path if you want a local clone for customisation, offline use, or contributing.

### Prerequisites

- [Qwen Code](https://github.com/QwenLM/qwen-code) installed — `qwen --version` should
  work (requires Node.js ≥ 20)
- Git installed

### macOS / Linux

**1. Clone the repository**

```bash
git clone https://github.com/REPOZY/superpowers-optimized.git ~/.qwen/superpowers-optimized
```

**2. Create the skills symlink**

```bash
mkdir -p ~/.qwen/skills
rm -rf ~/.qwen/skills/superpowers
ln -s ~/.qwen/superpowers-optimized/skills ~/.qwen/skills/superpowers
```

**3. Enable experimental skills in `~/.qwen/settings.json`**

Create or edit `~/.qwen/settings.json` and merge:

```json
{
  "experimental": {
    "skills": true
  }
}
```

**4. (Recommended) Add hooks to `~/.qwen/settings.json`**

Merge the `"hooks"` block from `qwen-settings-hooks.json` (at the root of this repo)
into your `~/.qwen/settings.json`. Quick reference:

```json
{
  "experimental": {
    "skills": true
  },
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "name": "superpowers-session-start",
            "command": "if [ -f \"$HOME/.qwen/superpowers-optimized/hooks/session-start\" ]; then \"$HOME/.qwen/superpowers-optimized/hooks/session-start\"; fi"
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "bash",
        "hooks": [
          {
            "type": "command",
            "name": "superpowers-block-dangerous",
            "command": "node \"$HOME/.qwen/superpowers-optimized/hooks/safety/block-dangerous-commands.js\""
          }
        ]
      },
      {
        "matcher": "read_file|edit|write_file|bash",
        "hooks": [
          {
            "type": "command",
            "name": "superpowers-protect-secrets",
            "command": "node \"$HOME/.qwen/superpowers-optimized/hooks/safety/protect-secrets.js\""
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "name": "superpowers-stop-reminders",
            "command": "node \"$HOME/.qwen/superpowers-optimized/hooks/stop-reminders.js\""
          }
        ]
      }
    ]
  }
}
```

> **Note:** Hooks are an experimental feature in Qwen Code. You must launch with
> `qwen --experimental-hooks` for them to fire. Without the flag, skills still work
> normally — you just lose the proactive hook layer.

**5. Restart Qwen Code**

```bash
qwen --experimental-hooks
```

**6. Verify**

```bash
ls -la ~/.qwen/skills/superpowers
# Should show a symlink → ~/.qwen/superpowers-optimized/skills
```

Then ask Qwen Code: "do you have superpowers?"

---

### Windows

#### Prerequisites

Either **Developer Mode** enabled (Settings → System → For developers) or
**Administrator privileges** for symlink creation.

#### PowerShell

```powershell
# 1. Clone
git clone https://github.com/REPOZY/superpowers-optimized.git `
    "$env:USERPROFILE\.qwen\superpowers-optimized"

# 2. Skills junction
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.qwen\skills"
Remove-Item -Recurse -Force "$env:USERPROFILE\.qwen\skills\superpowers" -ErrorAction SilentlyContinue
New-Item -ItemType Junction `
    -Path "$env:USERPROFILE\.qwen\skills\superpowers" `
    -Target "$env:USERPROFILE\.qwen\superpowers-optimized\skills"
```

Then edit `%USERPROFILE%\.qwen\settings.json` as described in the macOS/Linux steps above,
adapting all paths to use `%USERPROFILE%` or `$env:USERPROFILE`.

#### Verify (PowerShell)

```powershell
Get-Item "$env:USERPROFILE\.qwen\skills\superpowers"
```

---

## Usage

### Skills

Skills are discovered automatically from `~/.qwen/skills/superpowers/`.

```
/skills               — list all available skills
/skill superpowers/brainstorming   — load a specific skill by name
```

Or describe your task in natural language — Qwen Code activates the relevant skill
based on the `description` field in each `SKILL.md`, just like Claude Code.

### Context file

Qwen Code uses `QWEN.md` at the project root (equivalent of `CLAUDE.md`).
The `claude-md-creator` skill can generate a lean, high-signal one for you.

### Personal skills

```bash
mkdir -p ~/.qwen/skills/my-skill
# Create ~/.qwen/skills/my-skill/SKILL.md with YAML frontmatter
```

### Project skills

Create `.qwen/skills/` inside your project directory. Skill priority:
**Project > Personal > Superpowers**

---

## Making `--experimental-hooks` permanent

To avoid passing the flag every time, add an alias to your shell profile:

```bash
# ~/.bashrc or ~/.zshrc
alias qwen='qwen --experimental-hooks'
```

---

## Updating

```bash
cd ~/.qwen/superpowers-optimized && git pull
```

Skills update instantly through the symlink. Restart Qwen Code for hooks to pick
up the new session-start script.

---

## Uninstalling

```bash
rm -rf ~/.qwen/skills/superpowers
rm -rf ~/.qwen/superpowers-optimized        # optional: keep if you contributed changes
# Also remove the "hooks" and "experimental.skills" entries from ~/.qwen/settings.json
```

**Windows (PowerShell):**

```powershell
cmd /c rmdir "$env:USERPROFILE\.qwen\skills\superpowers"
Remove-Item -Recurse -Force "$env:USERPROFILE\.qwen\superpowers-optimized"
```

---

## Troubleshooting

**Skills not showing up**
1. Confirm `experimental.skills: true` is in `~/.qwen/settings.json`
2. Verify the symlink: `ls -la ~/.qwen/skills/superpowers`
3. Restart Qwen Code and run `/skills`

**Hooks not firing**
1. Launch with `qwen --experimental-hooks`
2. Confirm the `hooks` block is valid JSON in `~/.qwen/settings.json`
3. Test the session-start script directly:
   `~/.qwen/superpowers-optimized/hooks/session-start`

**Extensions install fails**
Fall back to the manual installation path above.

**Windows junction error**
Run PowerShell as Administrator, or enable Developer Mode in Windows Settings.

---

## Getting Help

- Issues: https://github.com/REPOZY/superpowers-optimized/issues
- Main docs: https://github.com/REPOZY/superpowers-optimized
- Qwen Code docs: https://qwenlm.github.io/qwen-code-docs/
