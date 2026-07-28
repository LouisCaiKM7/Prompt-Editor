# Install

Prompt-Editor installs at the **user level** so it applies to every Claude Code project.

## Windows

1. **Copy the skill:**

   ```powershell
   $dst = "$env:USERPROFILE\.claude\skills\prompt-optimizer"
   New-Item -ItemType Directory -Force $dst | Out-Null
   Copy-Item skills\prompt-optimizer\SKILL.md $dst
   ```

2. **Copy the hook directive:**

   ```powershell
   $hooks = "$env:USERPROFILE\.claude\hooks"
   New-Item -ItemType Directory -Force $hooks | Out-Null
   Copy-Item hooks\optimize-prompt.txt $hooks
   ```

3. **Register the hook** in `%USERPROFILE%\.claude\settings.json`. Merge the `hooks` block
   from [`settings.snippet.json`](settings.snippet.json) into your existing settings (don't
   overwrite the whole file). If you have no `hooks` key yet, paste it as-is:

   ```json
   "hooks": {
     "UserPromptSubmit": [
       {
         "hooks": [
           {
             "type": "command",
             "command": "powershell -NoProfile -Command \"Get-Content -Raw -LiteralPath 'C:\\Users\\YOURNAME\\.claude\\hooks\\optimize-prompt.txt'\"",
             "timeout": 15
           }
         ]
       }
     ]
   }
   ```

   Replace `YOURNAME` with your Windows username (or use `$env:USERPROFILE`-style path your
   shell resolves). The command only **reads** a text file — nothing is executed, so no
   PowerShell execution-policy change is needed.

4. **Restart Claude Code.** Hooks load at session start.

## macOS / Linux

1. Copy files:

   ```bash
   mkdir -p ~/.claude/skills/prompt-optimizer ~/.claude/hooks
   cp skills/prompt-optimizer/SKILL.md ~/.claude/skills/prompt-optimizer/
   cp hooks/optimize-prompt.txt ~/.claude/hooks/
   ```

2. Register the hook in `~/.claude/settings.json` — same `hooks` block, but use a `cat`
   command instead of PowerShell:

   ```json
   "hooks": {
     "UserPromptSubmit": [
       {
         "hooks": [
           { "type": "command", "command": "cat ~/.claude/hooks/optimize-prompt.txt" }
         ]
       }
     ]
   }
   ```

3. Restart Claude Code.

## Verify

- Type a vague prompt (e.g. `fix the login bug`). Claude should reply with a
  **📝 Optimized prompt** block before acting.
- Run `/prompt-optimizer` to load the skill's full method on demand.

## Uninstall

Delete the `hooks` block from `settings.json` and (optionally) remove the two copied files.
