# MUTHR_CODE — Security & Containment

```
╔══════════════════════════════════════════════════════════════════════════╗
║  CONTAINMENT GUARD · PATH ACLs · AUTONOMY GATING · HASHLINE             ║
╚══════════════════════════════════════════════════════════════════════════╝
```

MUTHR_CODE ships a **Containment Guard** that enforces security at the tool execution layer. Every file operation and shell command passes through the Guard before execution. The Guard is always active — it cannot be disabled, only configured.

---

## Autonomy Levels

Three levels control how aggressively the Guard intercepts actions:

```
AUTONOMY LEVELS
─────────────────────────────────────────────────────────────────────
  supervised    Default. Agent asks before file writes and shell
                commands. Recommended for production codebases.

  trusted       Agent proceeds automatically but logs all actions to
                SQLite. Good for development workflows where you
                trust the agent's judgment.

  autonomous    Full autonomy. Minimal confirmation. Agent proceeds
                on all operations without prompting. Use only in
                isolated environments.
─────────────────────────────────────────────────────────────────────
```

Set in config:
```toml
autonomy = "supervised"   # supervised | trusted | autonomous
```

---

## File Operation Guards

| Check | Supervised | Trusted | Autonomous |
|-------|-----------|---------|------------|
| File read (project dir) | ✅ Auto | ✅ Auto | ✅ Auto |
| File read (outside project) | ⚠️ Confirm | ✅ Log | ✅ Auto |
| File write (project dir) | ⚠️ Confirm | ✅ Log | ✅ Auto |
| File write (forbidden pattern) | ❌ Block | ❌ Block | ❌ Block |
| File delete | ⚠️ Confirm | ⚠️ Confirm | ✅ Log |

---

## Shell Command Guards

| Check | Supervised | Trusted | Autonomous |
|-------|-----------|---------|------------|
| Safe commands | ✅ Auto | ✅ Auto | ✅ Auto |
| Network commands | ⚠️ Confirm | ✅ Log | ✅ Auto |
| Dangerous patterns | ❌ Block | ❌ Block | ❌ Block |

**Always-blocked patterns** (regardless of autonomy level):
- `rm -rf /` and variants
- Commands targeting `/etc/passwd`, `/etc/shadow`
- Commands that would overwrite system binaries
- Any command matching `forbidden` glob patterns

---

## Path ACLs

Configure forbidden file path patterns in `config.toml`:

```toml
[containment]
forbidden = [
    "**/.env",              # Secret files
    "**/.ssh/**",           # SSH keys
    "**/secrets/**",        # Secret directories
    "**/credentials/**",    # Credential stores
    "/etc/passwd",          # System files
    "/etc/shadow",
    "**/*.pem",             # Certificates
    "**/*.key",             # Private keys
]
```

Any read or write targeting a path matching a forbidden glob is **blocked** at all autonomy levels. No exceptions.

---

## Project Boundary

In `supervised` mode, all file operations must remain within the current working directory (project root). Attempts to access files outside the project root trigger a confirmation prompt.

In `trusted` and `autonomous` modes, outside-project access is logged but permitted.

---

## Hashline (Integrity Verification)

Every file written by the agent is SHA256-hashed. The hash is recorded in metadata for integrity verification. This allows you to:
- Verify that files haven't been modified outside of the agent session
- Audit which files were touched during a session
- Roll back to known-good states using checkpoint tags

---

## Security Logging

All security events are logged to SQLite:

| Event | Logged | Fields |
|-------|--------|--------|
| File read | trusted/autonomous | path, agent, timestamp |
| File write | all levels | path, agent, hash, timestamp |
| Shell command | all levels | command, outcome, timestamp |
| Forbidden path attempt | always | path, agent, reason |
| Autonomy gate trigger | always | intent, decision, timestamp |

---

## Best Practices

1. **Start with `supervised`** — confirm the agent's behavior on your codebase before switching to `trusted`
2. **Extend forbidden patterns** — add any project-specific sensitive paths to `[containment].forbidden`
3. **Review audit log** — query the `shield_audit` table (or use `/health`) to review what the agent touched
4. **Use checkpoints** — `git tag` before autonomous runs so you can revert if needed
5. **Never `autonomous` on prod** — use `trusted` at most when working near production systems

---

*Built by [Obsidian Quantitative](https://obsidianquantitative.com) · [alex@obsidianquantitative.com](mailto:alex@obsidianquantitative.com)*
