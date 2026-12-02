# office-mcp Specification

## Purpose
The per-app stdio MCP servers of the office apps, run through a proxy that enforces path confinement, refuses
desktop bridging and serialises tool calls, so a chat client without a shell can still use WordCraft and PdfCraft.

## Requirements

### Requirement: Confined servers only by default

`aiplus-office <app> mcp` SHALL start the app's MCP server confined to one directory (`--root`, default the current
directory) for WordCraft, DeckCraft and PdfCraft through the server's own confinement, and for GridCraft through the
proxy (see "GridCraft confined by the proxy"). For an app whose row says `confinement: false` it SHALL refuse to start
unless `--allow-unconfined` is given, and SHALL then print a warning on stderr.

#### Scenario: DeckCraft confined

- **WHEN** the user runs `aiplus-office deckcraft mcp --root /proj`
- **THEN** the server is started with `--automation-read-root /proj --automation-write-root /proj`

#### Scenario: WordCraft confined

- **WHEN** the user runs `aiplus-office wordcraft mcp --root /proj`
- **THEN** the server is started with `--automation-read-root /proj --automation-write-root /proj`

#### Scenario: GridCraft without opt-in

- **WHEN** the user runs `aiplus-office gridcraft mcp --root /proj` without `--allow-unconfined`
- **THEN** it starts, confined to `/proj` by the proxy (see "GridCraft confined by the proxy"), and needs no opt-in

#### Scenario: Unconfined row without opt-in

- **WHEN** an app row says `confinement: false` and the user runs `aiplus-office <app> mcp`
- **THEN** it exits 1 and says the server can read and write any path the user can

### Requirement: Unexpanded root refused

The proxy SHALL refuse a `--root` value that still contains `${`, so a client that did not expand a variable never
starts a server confined to a literal, unintended path.

#### Scenario: Literal variable

- **WHEN** the proxy receives `--root '${CLAUDE_PROJECT_DIR}'`
- **THEN** it exits 1 with a message naming the unexpanded variable

### Requirement: Bridging options rejected

The proxy SHALL reject `--bridge`, `--connect`, `--control-token`, `--automation-read-root` and
`--automation-write-root` from the user: confinement belongs to the proxy, and it never attaches to a desktop app.

#### Scenario: Bridge flag

- **WHEN** the user passes `--connect`
- **THEN** the proxy exits 1 without starting the server

### Requirement: Serialised tool calls

The proxy SHALL forward `tools/call` requests to the server one at a time, releasing the next only after the previous
id was answered (or a cancelled call's grace period ran out), and SHALL send non-JSON server output to stderr so it
never corrupts the MCP channel.

#### Scenario: Pipelined calls

- **WHEN** a client sends two `tools/call` requests without waiting
- **THEN** the server receives the second only after it answered the first

### Requirement: Opt-in project registration

`aiplus-office <app> mcp --register` SHALL add an `aiplus-office-<app>` entry to the project's `.mcp.json`, merging
with existing entries, refusing to write through a symlink, leaving a malformed file untouched, and refusing an
unconfined app without `--allow-unconfined`. Nothing SHALL be registered implicitly.

#### Scenario: Merge with an existing file

- **WHEN** `.mcp.json` already has another server
- **THEN** after `--register` both entries are present and the file is valid JSON

### Requirement: GridCraft confined by the proxy

For GridCraft (`confinement: "gateway"`) the proxy SHALL start `gridcraft-cli mcp` with no file option and SHALL:
list and accept only the allowlisted upstream tools; resolve every `path` argument (of a tool, or in the `params` of
`execute_command`) against the root and forward it as an absolute real path, refusing a path that resolves outside the
root, through `..`, a symlink or a dangling symlink; refuse `execute_command` for a command outside the allowed
namespaces or in the denied list (`link.*`, `automate.*`, `app.*`, `window.*`, `view.newWindow`, `file.print`); refuse
`execute_command` whose `params` hold a file, folder or URL key other than `path`; and answer every refusal itself as a
tool error, Hungarian first, then English, without forwarding the call. The root SHALL exist.

#### Scenario: Save outside the folder

- **WHEN** a client calls `save_workbook` with a path outside the root
- **THEN** the proxy answers a tool error naming the folder and the server never receives the call

#### Scenario: Relative path

- **WHEN** a client calls `save_workbook` with `arlista.xlsx`
- **THEN** the server receives `<root>/arlista.xlsx` as an absolute path

#### Scenario: Window-only tool hidden

- **WHEN** a client lists the tools
- **THEN** `screenshot` is not in the list, and calling it is refused

#### Scenario: Denied command

- **WHEN** a client calls `execute_command` with `link.open` or `automate.runScript`
- **THEN** the proxy refuses it

### Requirement: Plain Chat folder

When `--root` is exactly the unsubstituted `${CLAUDE_PROJECT_DIR}` (a client without a project folder, such as Claude
Desktop's plain Chat), the proxy SHALL confine the server to the chat folder instead of refusing: `AIPLUS_OFFICE_CHAT_ROOT`
when set, else „AI+ Iroda” inside the user's Documents folder (OneDrive's Documents when that exists), else inside the
home folder. It SHALL create the folder and name it on stderr. Any other unsubstituted variable in `--root` SHALL still be
refused before provisioning.

#### Scenario: A plain Chat starts the connectors

- **WHEN** a server is started with `--root ${CLAUDE_PROJECT_DIR}` unsubstituted
- **THEN** it runs confined to `<Documents>/AI+ Iroda`, which now exists, and stderr says „no project folder from the
  client (plain Chat): files go to …”

#### Scenario: Another unsubstituted variable

- **WHEN** `--root` is `${CLAUDE_PROJECT_DIR}/x` or `${HOME}`
- **THEN** the proxy refuses to start and spawns nothing

### Requirement: Exact MCP wire (C10 v2)

`aiplus-office mcp` SHALL accept as a request only an object with `"jsonrpc": "2.0"`, a string `method`, an `id` that
is a string or an integer, and `params` that is an object when present, and SHALL answer anything else with −32600,
carrying the request's `id` when it is valid and `null` otherwise. It SHALL NOT reply to a valid frame without an `id`.
Its JSON-RPC error messages SHALL be fixed sentences that repeat nothing from the request. An unknown tool and
`arguments` that is not an object SHALL get −32602. A line over 4 MiB SHALL get −32600 with `id: null`, and the server
SHALL go on reading. `serverInfo` SHALL carry `contractVersion`.

#### Scenario: Invalid envelope

- **WHEN** the client sends `{"id": 21, "method": "ping"}` or `{"jsonrpc": "2.0", "id": null, "method": "ping"}`
- **THEN** the server answers −32600 (with `id` 21 for the first and `null` for the second) and still answers a later
  `ping`

#### Scenario: Unknown method and tool are not echoed

- **WHEN** the client calls an unknown method or an unknown tool whose name holds a marker string
- **THEN** the reply is −32601 or −32602 and its text does not contain the marker

### Requirement: Tool input checked before an app runs

The server SHALL check a tool call's `arguments` against the tool's `inputSchema` before any app sees the call, and
SHALL refuse an unknown argument, a missing required argument or a wrong top-level type as a tool error
(`isError: true`). The refusal SHALL be a fixed sentence with a catalogue key, SHALL repeat no value from the request,
and SHALL start no app. `tools/list` SHALL show `additionalProperties: false` for every tool.

#### Scenario: Unknown argument

- **WHEN** a tool is called with an argument its schema does not name
- **THEN** the reply is a tool error with a fixed sentence, the argument's name is not in it, and no app starts

### Requirement: Status without an app

The server SHALL offer `office_status`, a read-only tool that takes no arguments and answers without starting an app.
It SHALL report the folder the apps work in and, per app, whether it is installed and whether it runs.

#### Scenario: Probe in a fresh folder

- **WHEN** `office_status` is called with `{}` and no app is installed
- **THEN** it answers without `isError`, and no app process starts

### Requirement: Replies survive the end of input

When stdin closes, the server SHALL finish the calls in flight and SHALL leave the process only after everything it has
written to stdout has been flushed.

#### Scenario: Close with a request in flight

- **WHEN** the client sends `ping` and closes stdin in the same write
- **THEN** the `ping` reply arrives before the process exits
