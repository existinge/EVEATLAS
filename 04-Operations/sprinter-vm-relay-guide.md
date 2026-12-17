# Sprinter VM Relay Guide — shared workspace for Eve's agents

*Drafted December 17, 2026. Source of truth for the VM setup: [existinge/sprinter-handoff-pilot](https://github.com/existinge/sprinter-handoff-pilot) (private), branch `sprinter-p0-local`, especially `vm/README.md`, `vm/bootstrap.sh`, `vm/inspect.sh`, and `STATUS-CONNECTOR.md`.*

This guide explains how **Eve Bot**, **Antigravity**, and **ChatGPT (GPT / Codex)** can share Eve's Contabo VM as a "sprinter": a small, separate relay point where work and files pass from one agent to the next.

> 🟡 **Read this first:** The VM is an early pilot. It is **not** an always-on service, and **no agent touches it without Eve's explicit go-ahead.** By default every agent is read-only.

---

## 1. 🖥️ What the Sprinter VM is for

The Sprinter is a Contabo Debian/Ubuntu VPS that gives Eve's agents one shared, isolated place to leave work for each other. It is separate from:

- 💻 **Eve's personal PC**, so agent work never runs on her own machine, and
- 📦 **Eve Bot's own box**, so the shared relay has its own clean space.

Its job is simple: one agent does a bounded piece of work, leaves an exact, checkable record of it, and the next agent picks it up and verifies it independently.

### ✅ What is recorded as working today (Dec 17, 2026)

| Item | Status |
|---|---|
| 👤 Non-sudo `sprinter` account with `/home/sprinter/work` and `/home/sprinter/private` | Defined by `vm/bootstrap.sh`. The committed `vm/README.md` still says the bundle is "not applied" and no host had been inspected, so confirm the account and folders actually exist on the VM before relying on them. |
| 🧰 `git` and `python3` installed, nothing else | What `bootstrap.sh` installs. It does not change SSH settings, the firewall, or the original login. |
| 🧪 Detached test trial | Branch `pilot/check-result`, commit `9f0d1b891a7b17f59f9b084b5381f2444279b92b`. The VM ran `python3 -m unittest -v`: 3 tests passed, exit 0, and the job finished after the launching SSH session closed. Recorded in [Issue #1](https://github.com/existinge/sprinter-handoff-pilot/issues/1) as a **builder report, not independent verification**. |
| 👀 Read-only ATLAS status check over SSH | Codex connected over SSH and read a queued fixture run from a **private synthetic** ATLAS SQLite database with `tools/atlas_status_readonly.py`. This proves transport and read-only parsing only. |

### 🚧 What is not live yet

- ❌ No persistent, supervised runner or service on the VM.
- ❌ No live coding adapter (no agent is wired to pick up and run real coding jobs there automatically).
- ❌ No backups or restore tests for private databases, logs, or state.
- ❌ No public HTTP listener or status endpoint, and none should be added.
- ❌ Authenticated receipts (the HMAC work in `RECEIPTS.md`) are not wired into the ATLAS runtime.
- ❌ The independent Codex final review gate is still pending and stays **fail-closed**.
- ❌ No per-agent identity or access control on the VM. A shared SSH account cannot tell agents apart.

---

## 2. 🤖 What each agent can do on it

### 🧭 Eve Bot — coordinator
- Keeps track of Eve's priorities and which handoffs are open, waiting, or done.
- Reads status and checkpoints, and prepares briefs for the other agents.
- Reviews what came back and explains it to Eve in plain language.
- **Checks with Eve before any command or write happens on the VM.** Eve Bot does not act on the VM on its own.

### 🛠️ Antigravity — builder
- Runs bounded coding or workspace tasks, or prepares files, **only when Eve explicitly greenlights that task.**
- Works in an isolated checkout under `/home/sprinter/work`.
- Pushes the result as an exact commit to an approved private Git repo.
- Leaves a clean handoff note (see section 3) so the next agent can check the work itself.

### 🔍 ChatGPT (GPT / Codex) — independent reviewer
- Acts as the independent reviewer and read-only status inspector.
- Can read status over SSH with `tools/atlas_status_readonly.py`, or fetch and inspect an exact hosted commit SHA.
- **Does not build the work it reviews.** Keeping the builder and reviewer separate keeps the final review gate honest.
- Until authenticated reviewer receipts are wired, review stays **fail-closed**: nothing counts as approved just because a reviewer name or summary was recorded.

---

## 3. 🔁 How agents hand off work and files

**The handoff artifact is a hosted Git commit, not local state.** A branch name or a file sitting on the VM can change; a full commit SHA cannot.

1. 📌 **Use exact commits.** Push to an approved private repo and name the full **40-character commit SHA**. Local-only state (including local HEAD in the offline fixture) is not a hosted handoff.
2. 🗂️ **Keep things in the right place.**
   - `/home/sprinter/work` — active checkouts and working files.
   - `/home/sprinter/private` — private databases, logs, and state. Never commit these to Git.
3. 📝 **Leave a short handoff checkpoint** with:
   - Task name
   - Branch
   - Exact commit SHA
   - Exact command that was run
   - Observed exit code and output
   - What is still pending
4. 🔎 **The next agent verifies, it doesn't trust.** The receiving agent fetches the exact SHA, looks at the diff, and reruns the check if it can, instead of relying on the builder's summary.

**Example checkpoint (from Issue #1):**

```
Task: sprinter-manual-pilot-01 — report an interrupted check distinctly from pass/fail
Branch: pilot/check-result
Commit: 9f0d1b891a7b17f59f9b084b5381f2444279b92b
Command: python3 -m unittest -v
Result: 3 tests passed, exit 0 (builder report, not independent verification)
Pending: independent review of this exact SHA; ATLAS final Codex gate
```

---

## 4. 🔐 SSH access pattern

- 👤 **Use the `sprinter` account.** Routine agent work connects as the dedicated non-sudo `sprinter` account created by `vm/bootstrap.sh`, never as `root`.
- 🔏 **Verify the host key first.** Before trusting the first SSH connection, check the server's SSH host-key fingerprint through the Contabo console/VNC.
- 🗝️ **Use dedicated key-based SSH.** Create the key locally in a private directory, keep the private key there, and install only the public key on the VM.
- 🚫 **No shared unrestricted keys.** Don't give every agent the same unrestricted SSH key, and don't expose the VM or the status script on a public HTTP port.
- 👀 **Read-only status checks** run over an authenticated channel, for an authorized reader only:

```
python3 tools/atlas_status_readonly.py --db /path/to/atlas.sqlite3
python3 tools/atlas_status_readonly.py --db /path/to/atlas.sqlite3 --run run-example
```

  The script opens the database read-only and cannot change tasks, but its output can include private objectives and errors, so treat the output as private.

---

## 5. 🛑 Hard safety rules

| Rule | What it means |
|---|---|
| 🔒 **Read-only by default** | Agents may inspect status or read approved files only. No writes, installs, or changes by default. |
| ✋ **Eve's explicit go-ahead first** | No agent runs commands, changes files, installs packages, or launches jobs on the VM without Eve's explicit approval first. |
| 🚫 **No sudo for `sprinter`** | Keep `sprinter` unprivileged. Never change the SSH config, firewall, or root login unless Eve has first verified a separate working SSH session. |
| 🙊 **No secrets in Git or chat** | Never paste passwords, API keys, tokens, private keys, or VNC credentials into chat, and never commit them to any repo. EVEATLAS is public, so keep VM addresses and login details out of it too. |
| 🧱 **Fail-closed review and spend limits** | Independent review stays fail-closed until authenticated reviewer receipts are wired. No paid API calls without explicit spend limits and Eve's approval. |

---

## 6. 📍 Quick reference

- **Setup scripts:** `vm/README.md`, `vm/inspect.sh` (read-only check), `vm/bootstrap.sh` in [sprinter-handoff-pilot @ `sprinter-p0-local`](https://github.com/existinge/sprinter-handoff-pilot/tree/sprinter-p0-local/vm)
- **Status prototype:** `STATUS-CONNECTOR.md` and `tools/atlas_status_readonly.py`
- **Open checkpoint:** [Issue #1](https://github.com/existinge/sprinter-handoff-pilot/issues/1)
- **Related EVEATLAS policy:** [[04-Operations/Review Gate]]
