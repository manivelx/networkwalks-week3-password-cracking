# Optional 1 — AI-Assisted Cracking (Claude + HexStrike MCP + JTR)

**Task:** Repeat the password-recovery workflow, but delegate the tool calls
to Claude Desktop through the [HexStrike AI](https://github.com/0x4m4/hexstrike-ai)
MCP server, which exposes John the Ripper as a callable tool on the Kali VM.

## Setup (summary)

- Cloned `hexstrike-ai`, created and activated a Python venv (`source
  hexstrike-env/bin/activate`), and installed dependencies.
- Confirmed John the Ripper was already installed on the VM (`/usr/sbin/john`,
  version `1.9.0-jumbo-1+bleeding`).
- Started the HexStrike API server (`hexstrike_server.py`, port `8888`) and
  the HexStrike MCP client (`hexstrike_mcp.py --server http://localhost:8888`),
  confirming a healthy connection (server v6.0.0).
- Pointed Claude Desktop's `claude_desktop_config.json` at the HexStrike MCP
  so Claude could call its tools directly, including a `john_crack` function
  wired to the server's `/api/tools/john` endpoint.

## Challenges & troubleshooting

Getting the MCP stack running was most of the actual work — the crack itself
took under a second once everything was wired up.

| Issue | Cause | Fix |
|---|---|---|
| `zsh: permission denied: hexstrike-env/bin/activate` (and `sudo hexstrike-env/bin/activate` also failed) | Tried to execute the venv's `activate` script directly instead of sourcing it | Run `source hexstrike-env/bin/activate` — venvs are activated with `source`, not executed |
| `pip install -r requirements.txt` failed with `OSError: [Errno 28] No space left on device` while building `angr` / `pyvex` / `claripy` | Looked like a full disk, but `df -h` showed 58G free and `df -i` showed only 10% inode usage — pip's caches (`~/.cache/pip`, `/var/cache/apt`) were only ~100–150MB combined | Cleared temporary build files first rather than deleting packages or the project; treated it as a transient build-space issue, not an actually full disk |
| Wasn't sure John the Ripper was reachable from HexStrike | `john --version` isn't supported by this JTR build | Ran `john` with no args instead — confirmed `John the Ripper 1.9.0-jumbo-1+bleeding` at `/usr/sbin/john`, then grepped `hexstrike_mcp.py` / `hexstrike_server.py` for `john_crack` and `api/tools/john` to confirm the MCP actually calls it |
| `curl http://localhost:8888/` returned `404 Not Found` | The root `/` route just isn't defined on the HexStrike API server | Not a real failure — confirmed health via the MCP client's own connection log (`Server health status: healthy`, `Server version: 6.0.0`) instead of curling `/` |
| `IncompleteFieldDefinitionWarning` and `Tool already exists: httpx_probe` warnings on MCP startup | A Pydantic field warning plus a duplicate tool registration inside HexStrike | Both non-fatal — the MCP still reported "Ready to serve AI agents", so left as warnings, not blockers |
| `claude-desktop`, `claude`, and `gtk-launch com.anthropic.Claude` all returned "command not found" | Wrong executable/desktop-file name assumed | Searched `~/.local/share/applications` and `/usr/share/applications` for `*claude*.desktop` — the real launcher is `claude-desktop-unofficial.desktop` (package `claude-desktop-unofficial`) |

Once the venv, JTR, HexStrike server/MCP, and Claude Desktop were all
confirmed working end-to-end, `claude_desktop_config.json` was pointed at the
HexStrike MCP and the crack below ran cleanly.

## Steps

1. Asked Claude to confirm John the Ripper was available through the
   HexStrike MCP and report its version.

   ![Claude checks JTR is installed via HexStrike](01-claude-hexstrike-checks-jtr-install.png)

2. Asked Claude to compute the hash of `My Locked PDF1.pdf`. It first
   returned SHA-256/MD5 checksums of the file and correctly pointed out
   these are just file checksums, not a crackable password hash — and
   offered to run `pdf2john` to get the real crackable format instead.

   ![Claude computes the hash and explains pdf2john](02-claude-computes-pdf-hash-explains-pdf2john.png)

3. Asked Claude to use the JTR tool in the HexStrike MCP server to crack the
   password, using the `rockyou.txt` wordlist.
4. Claude extracted the crackable hash via `pdf2john` and ran John against
   `rockyou.txt` through the MCP tool.

   ![Claude runs JTR via HexStrike and cracks the password](03-claude-runs-jtr-via-hexstrike-cracks-password1.png)

## Result

Claude cracked the password **instantly (under a second)** — the first pass
against `rockyou.txt` found it near the top of the list:

**Password:** `password1`

Claude also noted this was a low-entropy password sitting near the top of a
common wordlist, and flagged that it would be worth swapping for something
stronger if the PDF protected anything sensitive.

## Takeaway

Wiring John the Ripper up as an MCP tool lets an AI agent (Claude, in this
case) drive the same crack an analyst would run manually — extract hash,
choose wordlist, run the tool, report the result — end to end from a chat
prompt. It's the same technique as the manual JTR walkthrough, just
orchestrated by Claude instead of typed by hand into Johnny.
