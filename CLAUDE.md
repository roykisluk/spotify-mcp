# spotify-mcp (Roybox/Tools)

Third-party clone of https://github.com/marcelmarais/spotify-mcp-server, **never push to `upstream`** (that remote). `origin` is Roy's **public** fork `roykisluk/spotify-mcp`: nothing private goes in it.
Registered as a user-scope stdio MCP server: `node ~/Downloads/Roybox/Tools/spotify-mcp/build/index.js`.
Credentials live in `spotify-config.json` (gitignored, mode 600). Rebuild after any pull: `npm install && npm run build`.

## Lesson log

### 2026-09-06 — Spotify's official remote MCP cannot be used from Claude Code
- **Symptom:** `claude mcp add --transport http spotify https://mcp-gateway-external-pilot.spotify.net/mcp`
  adds fine, then `/mcp` → Authenticate fails with
  `Incompatible auth server: does not support dynamic client registration`.
- **Root cause:** two independent blockers.
  1. `accounts.spotify.com` does not implement RFC 7591 dynamic client registration, so Claude Code
     cannot self-register an OAuth client. `claude mcp add --client-id ...` works around this one.
  2. Claude Code's MCP OAuth callback listener builds its redirect as
     `http://localhost:<port>/callback` (confirmed in the 2.1.263 binary). Spotify's dashboard
     **rejects `localhost`** and requires an explicit loopback IP (`127.0.0.1` / `::1`). Nothing on
     the Claude Code side lets you change the host, only `--callback-port` changes the port.
     Blocker 2 has no workaround.
- **Fix:** use the local stdio server instead. It runs its own OAuth (`npm run auth`) against
  `http://127.0.0.1:8888/callback`, bypassing Claude Code's OAuth entirely.
- **Worth knowing:** the remote endpoint's `/.well-known/oauth-protected-resource` does advertise
  `playlist-modify-private` (but *not* `playlist-modify-public`), so it is a write-capable server —
  it is only the auth handshake that is unusable. Re-test if Claude Code ever switches its MCP
  redirect host to `127.0.0.1`.
- **Also:** the upstream README says Spotify Premium is required. That is true only for the playback
  tools; playlist create/add works on a free account.
- **2026-11-19 — removed from Claude Code (user scope, Mac)** after 0 calls in 30 days (usage.roykisluk.com audit);
  its tool names were loaded into every session for nothing. Entry saved in `claude-mcp-entry.json`. Restore:
  `claude mcp add-json spotify -s user "$(cat claude-mcp-entry.json)"`, then restart Claude Code.
- **2026-12-19 — restoring on Ubuntu.** Merged 16 upstream commits (`git merge upstream/main`) and built here.
  `git sync` cannot push a merge of upstream: its rebase replays the upstream commits and hits a conflict on
  `c598a9e`. The fork had not moved, so a plain `git push` was used (Roy approved, this once).
  `spotify-config.json` exists only on the Mac; a one-off systemd timer (`spotify-creds.timer`, 2026-12-20 10:00)
  copies it over, registers the server and reports on Matrix. Delete that timer/service and
  `~/.local/state/spotify-mcp-fetch/` once it has run.
- **2026-12-20 — Ubuntu setup "FAILED: test call got no answer" was a false alarm.** Symptom: the one-off
  `spotify-creds` timer on Ubuntu copied the credentials and registered the server, then reported failure.
  Cause: its smoke test piped three JSON-RPC lines with `printf | node build/index.js`; stdin closed at once, so
  the server exited while `getMyPlaylists` was still refreshing the token, and no `id:2` reply came back.
  Fix: keep stdin open (`{ printf …; sleep 15; } | node …`) — the call then answers fine (129 playlists).
  The one-off units and `~/.local/state/spotify-mcp-fetch` were removed after.
- **2026-12-20 — claude.ai Spotify connector removed from the account** (Roy's choice) so it no longer duplicates
  the local server's tools. Account-wide: the Mac has no Spotify tools until the local server is re-added there.
