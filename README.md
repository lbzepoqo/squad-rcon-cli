# squad-rcon-cli

Interactive RCON console for **QA-testing Squad RCON updates**.

Connect to a test server, type any RCON command, see the raw reply. It never
hard-codes the command set, so new or changed commands work without a code
change. That is the point when you QA a stream of RCON updates.

Standalone: Python 3.11+ stdlib only. No venv, nothing to install.

## Usage

```bash
# Interactive session (REPL)
python3 squad_rcon_cli.py --host <host> --port <port> --password <pw>

# One-shot: run a single command and exit (good for checklists / capturing output)
python3 squad_rcon_cli.py --host <host> --port <port> --password <pw> --command "ListPlayers"
```

- In the REPL, type a command and press Enter.
- `quit`, `exit`, or Ctrl-D to leave.
- Server push messages (chat, admin camera, kick notices) print as they
  arrive, tagged `[push]`.

## Logging

For QA evidence you usually want a record of what was sent and what came back.

- **`--log FILE`** appends a timestamped NDJSON transcript.
  - One `{"ts", "dir", "data"}` per line.
  - `dir` is `sent`, `recv`, `push` or `error` (one-shot and login failures
    are printed to stderr rather than written as `error` records).
  - Good for attaching to a bug report or diffing across runs (scrub first:
    transcripts can include player names, account IDs, chat, and moderation
    reasons).

  ```bash
  python3 squad_rcon_cli.py --host <h> --port <p> --password <pw> --log run.ndjson
  ```

- **`--debug-bytes`** hex-dumps the raw wire traffic to stderr
  (`[bytes ->]` / `[bytes <-]`).
  - Only needed when an update touches the protocol framing itself (packet
    types, multi-packet behavior).
  - The dump includes the auth packet, which contains your password.

  ```bash
  python3 squad_rcon_cli.py ... --debug-bytes 2> wire.log
  ```

To capture the decoded session without flags, run the REPL inside
`script -q session.log`. It records stdout and stderr.

## Command reference

The server is the authoritative source, so nothing is bundled here.

- **`ListCommands 1`** lists every command with its description.
  - Plain `ListCommands` lists names and arguments only.
  - Its header says to use `ListCommands false` for details. That is wrong
    (10.6): `ListCommands 1` is the form that works.
- **`ListPermittedCommands`** needs a connected in-game player, so it returns
  nothing useful over a bare RCON login.

Quoting is a common mistake. Follow the quoting `ListCommands 1` shows; this
tool passes your command text through unchanged (the REPL trims outer
whitespace and reserves `quit` and `exit`):

- `AdminKick "<NameOrSteamId>" <KickReason>` (quoted EOS IDs also work in
  practice despite the help label)
- `AdminBan "<NameOrEOSId>" "<BanLength>" <BanReason>`
- `AdminWarn "<NameOrEOSId>" <WarnReason>`
- `AdminBroadcast <Message>` (no quotes)

## How to QA properly

1. **Point it at a non-prod test server.** Never QA against a live server.
   An extra connection over `MaxConnectionsFromSameHost` evicts the oldest
   session from your host, which can be the production admin tool (see
   [Connection / session behavior](#connection--session-behavior)).
2. **For each update**, run the command and compare the raw reply against the
   expected output. Cover edge cases: bad args, missing player, empty result,
   unicode names.
3. **For connection-limit / multi-client behavior**, use a dedicated
   multi-connection tester. This tool holds a single connection.
4. **For regression**, save known-good replies for the stable commands (acks,
   errors, "not defined") and re-check them. `ListPlayers` and `ListSquads`
   change every run, so check their structure instead of exact text.

## RCON gotchas (learned from real Squad servers)

This tool shows raw server output and does not parse it, so the parsing traps
below do not affect it. A QA tester still needs them to tell a real regression
from Squad's normal behavior.

Facts marked **(10.6)** were checked on Squad v10.6.0–10.6.2 (most wire
captures on 10.6.0, plus live server recordings through November 2026) on a
server with up to 100 players.

### Changed in Squad 10.6

| Area | Before 10.6 | Now (10.6) |
|---|---|---|
| `ShowServerInfo` player and queue counts | Reported as cached server-browser data (20–30 s old) | Current: closely tracks `ListPlayers` (within 0–2 players) |
| `ShowServerInfo` `TeamOne_s` / `TeamTwo_s` | Map-prefixed names | Faction setup names (`USA_LO_CombinedArms`); empty, then missing, during a map change |
| `ShowServerInfo` `NextLayer_s` | Used by SquadJS core until 2026-10 | Not reliable; use `ShowNextMap` |
| `ListPlayers` lines | No party or vehicle fields | `Party ID` after `Team ID`, `Vehicle` after `Role` |
| `ListSquads` team lines | `Team ID: N (<name>)` | Ends in ` - Tickets: N` |
| Player display names | No leading spaces | Can start with 1-3 spaces (game bug) |

Details for each row are in the sections below.

### Wire protocol

The tool handles all of this internally. It is listed so you know what is
normal.

- **Squad RCON uses Valve Source RCON packet framing and type codes, with
  Squad-specific differences** that break stock Source RCON clients:
  - Server push messages use packet type `0x01` (at most 231 bytes across
    5,511 recorded pushes).
  - Replies to your commands use type `0x00`.
  - A successful login returns an empty `RESPONSE_VALUE` (type `0x00`)
    followed by `AUTH_RESPONSE` (type `0x02`), both with the auth id and no
    trailing bytes.
- **Multi-packet replies.** A command reply can span several packets.
  - The client marks the end by sending an empty sentinel command. This tool
    sends the command and its sentinel with the same id; separate-id probes
    confirm the server echoes whichever ids are sent.
  - The reply is complete when the empty sentinel reply comes back.
- **The sentinel's reply is two empty type-0 packets; the second is followed
  by a 7-byte blob, `00 01 00 00 00 00 00`.**
  - Identify the blob by its exact bytes, never by size alone. Short push
    messages exist.
  - The blob can arrive in a later TCP read than the packet before it. An
    empty packet cannot be classified until the next 7 bytes are buffered.
  - If a client consumes the empty packet too early, the blob stays at the
    head of the buffer and reads as a garbage size field. Framing is then
    wrong for the rest of the connection: the session stops receiving replies
    while writes still succeed (seen live).
  - This tool waits for those 7 bytes before it consumes an empty packet.
- **Join multi-packet bodies with no separator, then split into lines.**
  - A client that joins packet bodies with a separator (SquadJS used `,`
    until 2026-10) corrupts fields at packet boundaries.
  - No multibyte UTF-8 character was split across data packets in 360
    checked packets.
- **Request ids are echoed exactly.**
  - Data packets carry the id of the command.
  - The two empty packets carry the id of the empty sentinel command.
  - Verified with plain 32-bit ids. Route replies by id; do not compute the
    owner of a reply from an offset.
- **Large replies span multiple TCP reads.** Buffer until a full packet
  decodes (8 KB read chunks).
- **The 14..4096 packet-size limit applies only to packets the server
  receives.** (This CLI does not enforce an outbound size cap.)
  - The server splits its own reply chunks at about 4096 *characters*. With
    multibyte UTF-8 player names the packet grows larger in bytes (4,127
    bytes total / 4,123-byte size field observed live).
  - A client that caps inbound packets at 4096 drops large `ListPlayers`
    replies.
  - By calculation, 4096 UTF-8 characters stay under 16 KiB. A garbage size
    field from misframed text reads as hundreds of millions. This CLI uses a
    64 KiB receive cap to separate the two.

### Connection / session behavior

- **`MaxConnectionsFromSameHost` (RCON.cfg) is a per-host sliding window
  (FIFO).**
  - A new connection over the limit evicts the *oldest* session from that
    host, one at a time until it fits. The new connection succeeds.
  - It does not drop all sessions, and it does not reject the new one.
  - Example with limit 2: conn 1 ok, conn 2 ok, conn 3 ok + drops conn 1,
    conn 4 ok + drops conn 2.
  - Clients that reconnect automatically (SquadJS) turn this into a reconnect
    loop: the evicted session reconnects and evicts the next oldest. This is
    the real reason to run a single shared RCON session.
- **A wrong password gets no reply (10.6).**
  - The server sends no packet and closes the connection about 250 ms after
    the auth packet.
  - It does not send an `AUTH_RESPONSE` with id `-1` (Valve Source RCON
    does).
  - Nothing is written to `LogRCONServer`, and a correct login right after
    works (no lockout).
  - This tool reports the close during login as `Auth failed`.
- **Concurrent commands were answered in send order in measured runs (10.6).**
  - The server did not interleave packets of two replies in live bursts (40
    commands in one write, with multi-packet `ListPlayers` replies, all
    answered in order).
  - This tool matches replies by id, so it does not depend on send order.
- **Reply times were short in measured runs, so a 10 s timeout is safe.**
  - Across 134,461 recorded replies (~100 players): p99.9 under 234 ms,
    maximum 2,632 ms (`AdminWarn`), none over 3 s.
  - Without a timeout, one missing reply leaves the command waiting forever.
    A client that pairs replies by order then gives every later reply to the
    wrong command.
- **RCON refuses connections while the game server restarts.**
  - Expect `ECONNREFUSED` briefly during restarts (for example scheduled
    daily restarts).
  - A reconnecting client must treat a failed attempt as "try again later",
    not as a fatal error.

### `ShowServerInfo`

- **Counts are current (10.6).**
  - `PlayerCount_I` closely tracks `ListPlayers` (within 0–2 players across
    normal poll skew; in a 1 s poll, `PublicQueue_I` went 0, 1, 0 within
    9 s).
  - An earlier note (before 10.6) reported a cached server-browser blob
    20–30 s old; that no longer matches on 10.6.
  - Confirm a kick or team change with `ListPlayers`, which shows each
    player's current team (`ListSquads` lists squads and creators).
- **Map change sequence (10.6).**
  1. `MapName_s` switches when loading starts.
  2. `TeamOne_s` / `TeamTwo_s` become `""`.
  3. About 18 s later, they disappear from the reply.
  4. About 13 s after that, they return with the new faction setup names
     (`USA_LO_CombinedArms`).
- **`NextLayer_s` is not reliable (10.6).**
  - It is a display name (`Al Basrah Seed v1`), not a layer id.
  - It can keep the old next layer while `ShowNextMap` says
    `Next map is not defined`.
  - Some layers omit it. Use `ShowNextMap`.
- **Field types are mixed.**
  - `_I` keys are quoted strings: `"PlayerCount_I": "42"`.
  - `MaxPlayers` and `MatchTimeout_d` are numbers.
  - `_b` keys are booleans.
- **Queue fields can be omitted (10.6).**
  - Over 111 hours of recordings, `PublicQueue_I` / `ReservedQueue_I` were
    missing in 13 of 17,205 responses. Treat missing queue keys as unknown,
    not zero.
- **`PlayerReserveCount_I` is configured capacity, not free seats (10.6).**
  - It stayed at the configured reserve limit (`2`) in every recorded
    response, including at 98–99 players with an active queue. It does not
    report how many reserve seats are currently free or occupied.

### `ShowNextMap` / `ShowCurrentMap`

- **No next map:** `Next map is not defined`, not an empty reply.
- **Next map set:** `Next level is <map>, layer is <layer>, factions <f1> <f2>`.
- **`ShowCurrentMap`** has the same shape: `Current level is ...`.
- **Faction tokens** like `RGF+Support` are single space-delimited tokens.
  The unit part is optional (`factions PLANMC ADF`).

### `ListPlayers` / `ListSquads` / `ListParties`

- **10.6 added fields to `ListPlayers`.**
  - `| Party ID: ...` after the team.
  - `| Vehicle: <name> (<seat>)` or `| Vehicle: N/A` after the role, for
    example `Vehicle: BAF_LPPV (Driver)`.
  - Parsers written for older versions match none of these lines, because
    `Party ID` sits between `Team ID` and `Squad ID`.
- **10.6 `ListSquads` team lines end in ` - Tickets: N`**, for example
  `Team ID: 1 (3rd Division Battle Group) - Tickets: 119`.
- **`ListParties` party numbers are per team (10.6).**
  - `Party #5` can exist on both Team 1 and Team 2, so key a party by
    `(teamID, partyID)`.
- **`ListPlayers` has two sections:** active players, followed by a
  "Recently Disconnected Players" section (capped at 15). Count only the
  active section.
- **IDs and reuse:** numeric player IDs are reusable; squad numbers are
  team-scoped and reusable (gaps are real, not a bug). Epic-only players
  can appear with `epic:` (or without `steam:`) in `Online IDs`, so key
  player identity on the EOS id.
- **`N/A`** shows up for squad or team when a player is unassigned.
- **No trailing comma on the wire.**
  - Older notes say role fields can end in `,`.
  - In raw captures, lines do not end in a comma; the comma came from
    SquadJS joining packets with `,` (see [Wire protocol](#wire-protocol)).

### Player names

- **Names are freeform UTF-8.** They can contain pipes (`|`) and other
  characters used as delimiters. Do not assume a name is ASCII or pipe-free.
- **Names can contain spaces anywhere** (for example `A B C`), so "take the
  token after `Player`" is wrong.
- **Display names can start with spaces (10.6, game bug).**
  - The game joins the clan tag and the name with a space, also when the tag
    is empty. Untagged players get a leading space; some names get two or
    three (`Remote admin has warned player   <name>.`).
  - Seen in `ListPlayers`, `ListParties` and warn replies.
  - `ListSquads` creator names do not have it.
  - Do not trim names in one place only. Lookups that compare names across
    commands then stop matching.

### Push messages and player IDs

Squad uses four different wrappers for player IDs, with inconsistent case:

| Message | ID wrapper |
|---|---|
| Chat (`[ChatAll]`, `[ChatTeam]`, ...) | `[Online IDs:EOS: ... steam: ...]` |
| Admin camera, possessed | `[Online Ids:EOS: ... steam: ...]` (lowercase `ds`) |
| Admin camera, unpossessed | `[Online IDs:EOS: ... steam: ...]` |
| Kick (`Kicked player N.`) | `[Online IDs= EOS: ... steam: ...]` |
| Squad created | `(Online IDs: EOS: ... steam: ...)` |

If a new or changed message flips the case or the delimiter, parsers break.

**Messages with names only, no IDs:**

- `Remote admin has warned player <name>. Message was "..."`
- `Remote admin disbanded squad N on team N, named "..."`
- `[ChatAdmin] ASQKillDeathRuleset : Player <attacker> Team Killed Player <victim>`

They confirm that an action happened. They are not a source of stable
identity: names are not unique and can change.

**Push routing, duplication, and audit sources (10.6):**

- **Duplicate reply + push on the calling session:** when a session sends
  `AdminWarn` or `AdminKick`, the server sends the notice both in the
  command reply and as a push. Count each action once.
- **Incomplete cross-session visibility:**
  - A session's warn push stream does not cover every warn in `SquadGame.log`
    (in one recorded week, one session saw 3,986 warn pushes against 20,740
    warn lines in `SquadGame.log`).
  - For `AdminKick`, the calling session receives `<name> was kicked: <reason>`
    (and `Kicked player N. [Online IDs= ...] <name>`), and `Kicked player N.`
    is pushed to connected sessions (caller included).
  - Squad creation triggered on the same tick as another tool's
    `AdminForceTeamChange` was observed reaching only that session.
- **Where to audit:** `SquadGame.log` records `ADMIN COMMAND:` entries (with
  IDs for kicks, name-only for warns) and squad creations, while chat and
  admin camera were push-only in recordings.

**Team kills: RCON push vs log.**

- The RCON push is simpler to detect than the log path, which reads
  `Wound()` and `Die()` `LogSquadTrace` lines. Both `Wound()` and `Die()`
  can carry attacker EOS IDs (and either can omit an attacker; instant
  deaths can log `Die()` with no preceding `Wound()`).
- The RCON TK push carries names only, no EOS or Steam IDs.
- Known TK push gaps and attribution mismatches (10.6):
  - Some team kills from a pilot crashing a helicopter send no RCON TK push
    (of 910 team kills in 111 hours, 7 had no push, and 5 of those were
    pilot crash kills).
  - 16 TK pushes in 111 hours had no matching team kill: the log named the
    victim as their own attacker (cause unconfirmed).
  - A player bailing from a teammate's burning vehicle is logged as their own
    attacker in `SquadGame.log`, while the RCON TK push blames the pilot.
- For QA: RCON shows that a TK happened. Confirm identity-dependent behavior
  another way.

### Ack / error strings (assertion targets)

**Admin command replies (10.6).** These commands answer with a confirmation,
not `Success`:

| Command | Reply |
|---|---|
| `AdminWarn` | `Remote admin has warned player <name>. Message was "<text>"` |
| `AdminKick` | `<name> was kicked: <reason>` and `Kicked player N. [Online IDs= ...] <name>` (both lines observed in all 61 recorded replies; `Kicked player` also arrives as a push across sessions) |
| `AdminBroadcast` | `Message broadcasted <` + text + `>` (literal angle brackets) |
| `AdminDisbandSquad` | `Remote admin disbanded squad N on team N, named "..."` (can repeat the line; occasional empty reply right after a duplicate call) |
| `AdminForceTeamChange` | `Forced team change for player N. [Online IDs= EOS: ... steam: ...] <name>` |
| `AdminRemovePlayerFromSquad` | `Player <name> was removed from squad` |
| `AdminReloadServerConfig` | `Reloading server config...` |

**Command and reload behavior (10.6):**

- **`AdminReloadServerConfig`:**
  - Refused after a match ends with
    `Server config cannot be reloaded during post-match state.`
  - Re-fetches remote admin list URLs the server already knows, but does
    **not** re-read `RemoteAdminListHosts.cfg` (a server start reads it; a
    map load is untested).
  - Does **not** reload ban lists (443 mid-map reloads refreshed admin lists
    and never refreshed ban lists; ban lists load at map load).
  - Does **not** re-evaluate players already in the join queue (reserved vs.
    public is decided when the join request arrives; queue admissions were
    observed on a ~10 s tick).
- **`AdminWarn` / `AdminBroadcast` display limits** *(operator-reported, not
  measured)*: an `AdminWarn` shows ~50 characters on screen for ~5 s (long
  messages may need splitting); `AdminBroadcast` stays ~10 s.
- **`AdminForceTeamChange`** *(reported by plugin authors)*: asynchronous —
  immediate `ListPlayers` reads right after can still show the player on
  their previous team.
- **Ban lists and expiry:** remote ban lists only load at map load; in live
  logs, a slow list host loaded 0 bans in 29 of 52 map loads while still
  logging `Received` (likely a fetch timeout) without keeping the previous
  list. In an observed mid-match case, a timed ban whose end time passed
  kept refusing the player (`PreLogin failure: Unable to join, banned from
  server.`) until the next map load.
- **Disconnect hold:** in an observed case, when a client dropped abruptly,
  the server held the dead slot for ~120 s before timing it out.

**Other known replies:**

- `Success`: generic admin-command ack (not seen for the commands above on
  10.6)
- `Server config cannot be reloaded during post-match state.` (`AdminReloadServerConfig`)
- `ERROR: Invalid player id`
- `ERROR: Unable to find player with name or id (<id>)` (`AdminKick`, `AdminForceTeamChange`)
- `Could not find player <id>` (`AdminWarn`)
- `Player Id is incorrect` / `Player <name> is not in a squad` (`AdminRemovePlayerFromSquad`)
- `Error: Indexed Squad not found`
- `Next map is not defined`: `ShowNextMap` when unset (also seen when map
  voting is enabled)

### Client pitfalls seen in real clients

Each of these was found in a client used in production (SquadJS, or an RCON
module used in place of its own). A new client should test for them:

- A wrong password resolved as a successful login, so the client never
  reconnected.
- One temporary `error` listener added to the socket per pending command
  (even though removed on reply), triggering `MaxListenersExceededWarning`
  under burst load.
- Commands sent without awaiting the result. Any connection drop became an
  unhandled rejection and ended the process.
- A failed reconnect attempt that was not caught, which also ended the
  process.
- Reply routing by `id - 2`. On Squad 10.6 this gives each reply to the
  command sent two earlier.

## Self-test

```bash
python3 test_squad_rcon_cli.py
```

Checks the packet codec without a server: round-trip, unicode, follow-response
blob, partial and multi-packet buffering, oversized reply chunks, garbage size
fields.

## License

MIT, see [LICENSE](LICENSE).
