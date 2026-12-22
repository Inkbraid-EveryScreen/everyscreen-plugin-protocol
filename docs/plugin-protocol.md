# EveryScreen plugin protocol, version 1

A protocol plugin adds a connection type that EveryScreen doesn't support
itself. The plugin is a separate program. EveryScreen starts it for each
connection and tells it where to connect. The plugin sends screen contents,
cursor and clipboard text; EveryScreen sends keyboard and mouse input.

Connection list, saved passwords, tabs, full screen, screenshots, recording
and pop-out windows are implemented in EveryScreen.

Plugins and EveryScreen are separate programs that communicate only through
this protocol. A plugin can use any licence, and EveryScreen works the same
without any plugins installed.

[`examples/mock-plugin/`](../examples/mock-plugin/) is a complete plugin in
Python. It's used by EveryScreen's tests and is a good starting point.

## Installation

A plugin is a folder containing a manifest (`plugin.json`), an icon and
whatever the plugin needs to run:

```
%LOCALAPPDATA%\EveryScreen\plugins\
    rustdesk\
        plugin.json
        icon.png
        everyscreen-rustdesk.exe
```

The environment variable `EVERYSCREEN_PLUGINS` can point to a different
plugins folder, for tests and portable setups. EveryScreen reads the manifests
at startup, and a plugin's when it installs it.

A release is a zip file holding that folder (or its contents, with
`plugin.json` at the root). EveryScreen's Plugins window installs one from a
release on GitHub (see [Publishing a plugin](#publishing-a-plugin)), from a
zip at hand (**Install from a zip file…**), or when the zip is opened with
EveryScreen: it checks the manifest, shows what the plugin is, and unpacks it
into the plugins folder under the plugin's `id`, replacing an installed
plugin with the same `id` once nothing uses it (changed connection types
and fields show after EveryScreen restarts).

## Publishing a plugin

EveryScreen's Plugins window lists the plugins of feeds: GitHub organizations
and accounts, Inkbraid-EveryScreen first, more as the user adds them. A plugin
it can find, install and keep up to date is:

- **A repository whose name starts with `everyscreen-plugin`**, such as
  `everyscreen-plugin-rustdesk`, owned by the feed's organization or account,
  public and not archived.
- **Its latest release**, not a draft or a pre-release. Its tag is the
  plugin's version, such as `v0.2.0`; EveryScreen compares tags as versions
  (`v0.10.0` is newer than `v0.9.2`, `1.0.0` newer than `1.0.0-rc1`) to tell
  whether an installed plugin is out of date.
- **A zip for Windows attached to that release**, named
  `everyscreen-<id>-<tag>-windows-x64.zip`, for example
  `everyscreen-rustdesk-v0.3.0-windows-x64.zip`, which EveryScreen takes first.
  Otherwise it takes a zip ending in `-windows-x64.zip`, then one whose name
  says Windows and x64 (`win64`, `windows-amd64`, `win32-x64`, …), and
  failing that the only zip whose name says no other system or processor.
  Zips of source code, symbols or debug files are passed over, judged by the
  words after the tag. EveryScreen checks the download against the SHA-256
  that GitHub lists for it. The name also tells EveryScreen the version of a
  zip that is installed by hand.
- **`plugin.json` at the top of the repository**, as it is in the zip.
  EveryScreen reads it at the release's tag, or on the default branch before
  the first release, to show the plugin's name, description and connection
  types before anything is downloaded. A repository with neither this file
  nor a zip for Windows isn't listed: it is taken for something else, such
  as the protocol's own repository.

A workflow that builds on pushed `v*` tags and attaches the zip to the
release does all of this; the plugins in Inkbraid-EveryScreen each have one
(`.github/workflows/release.yml`). EveryScreen keeps what it installed in a
file of its own in the plugin's folder, `.everyscreen-release.json`; a plugin
shouldn't ship one.

## Manifest

```json
{
  "format": "everyscreen-plugin",
  "version": 1,
  "id": "rustdesk",
  "name": "RustDesk",
  "description": "RustDesk through a self-hosted ID and relay server",
  "icon": "icon.png",
  "program": "everyscreen-rustdesk.exe",
  "args": [],
  "homepage": "https://github.com/Inkbraid-EveryScreen/everyscreen-plugin-rustdesk",
  "capabilities": ["password", "clipboard", "cursor"],
  "connections": [
    {
      "scheme": "rustdesk",
      "name": "RustDesk (self-hosted)",
      "fields": [
        { "name": "peer", "label": "Peer ID", "part": "host", "type": "text", "required": true, "placeholder": "123456789" },
        { "name": "server", "label": "ID server", "part": "query", "type": "text", "required": true, "placeholder": "hbbs.example.com:21116" },
        { "name": "key", "label": "Server key", "part": "query", "type": "text", "required": true },
        { "name": "relay", "label": "Relay server", "part": "query", "type": "text", "placeholder": "hbbr.example.com:21117" }
      ]
    }
  ]
}
```

| Member | Required | Description |
|---|---|---|
| `format` | yes | Always `everyscreen-plugin`. |
| `version` | yes | Manifest version, `1`. |
| `id` | yes | Letters, digits and `-`. Unique among installed plugins. |
| `name` | yes | Shown in EveryScreen's plugin list. |
| `description` | no | One line, shown in the plugin list. |
| `icon` | no | PNG file in the plugin folder. See [Icon](#icon). |
| `program` | yes | The program to start: a path relative to the plugin folder, or a program on `PATH` (for example `python`). It runs with the plugin folder as its working directory. |
| `args` | no | Arguments, passed before anything EveryScreen adds. |
| `homepage` | no | Where users find updates. |
| `capabilities` | no | What the plugin supports. See [Capabilities](#capabilities). |
| `connections` | yes | The connection types the plugin provides. See [Connection types](#connection-types). |

### Icon

A square PNG with a transparent background, at least 64×64 pixels (256×256
recommended). EveryScreen shows it in the connection list, on tabs and in the
New connection dialog, scaled to the display. Without an icon EveryScreen uses
a generic plugin icon.

### Capabilities

| Capability | Meaning |
|---|---|
| `password` | Connections may need a password. EveryScreen shows the password field and can save the password, optionally protected by Windows Hello. |
| `clipboard` | Clipboard text in both directions. EveryScreen shows its clipboard settings for the connection. |
| `cursor` | The plugin sends the remote cursor (`cursor`, `cursor_pos`). Without it, EveryScreen shows an arrow and the screen contents include the remote cursor. |
| `resize` | The remote screen can follow the window size (`resize`). |
| `audio` | The plugin plays sound itself and handles `mute`. |

The manifest lists the capabilities so EveryScreen can show the right settings
before the plugin runs. The plugin confirms them in its `hello` message;
EveryScreen uses only capabilities listed in both.

### Connection types

Each entry in `connections` is one connection type:

| Member | Required | Description |
|---|---|---|
| `scheme` | yes | The address scheme, for example `rustdesk` for `rustdesk://…` addresses. Lower case. EveryScreen's own schemes can't be used: `spice`, `spice+tls`, `spice+ws`, `spice+wss`, `vnc`, `vnc+ws`, `vnc+wss`, `rdp`, `ssh`, `telnet`, `serial`, `shell`, `rfc2217`, `tcp`, `nanokvm`, `glkvm`, `tinypilot`, `libvirt`, `proxmox`, `truenas`, `xo`, `guacamole`, `http`, `https`. |
| `name` | yes | Shown in the New connection dialog. |
| `icon` | no | A PNG for this connection type, if it differs from the plugin's icon. |
| `fields` | yes | The values that make up an address, in the order the dialog shows them. |

EveryScreen builds its connection dialog from the fields, assembles the
address from what the user enters, and splits an existing address back into
the fields for editing. Users can also type an address directly.

Each field:

| Member | Required | Description |
|---|---|---|
| `name` | yes | Letters, digits and `_`. For `query` fields this is the parameter name. |
| `label` | yes | Shown next to the field. |
| `part` | yes | Where the value goes in the address: `user`, `host`, `port`, `path` or `query`. |
| `type` | no | `text` (default), `number`, `choice` or `flag`. |
| `required` | no | `true` if the address isn't valid without it. Default `false`. |
| `default` | no | The initial value. |
| `placeholder` | no | Example text shown in an empty field. |
| `choices` | no | For `choice`: a list of `{ "value": "…", "label": "…" }`. |

An address is put together as:

```
<scheme>://[<user>@]<host>[:<port>][/<path>][?<query>]
```

- At most one field each may use `user`, `host`, `port` and `path`.
  Exactly one field must use `host`.
- `query` fields appear as `name=value`, in the order they are listed,
  joined by `&`. Empty optional fields are left out. A `flag` field appears
  as `name` when on and is left out when off.
- Values are percent-encoded (RFC 3986). IPv6 addresses in `host` go in
  square brackets.

Passwords never go in an address. A plugin that needs one declares the
`password` capability and receives it in `connect`.

## Process and streams

EveryScreen starts the program once per connection, with standard input,
output and error redirected:

- **stdin**: messages from EveryScreen.
- **stdout**: messages to EveryScreen. Nothing else may be written there.
- **stderr**: free text. EveryScreen writes each line to its log, prefixed
  with the plugin's `id`.

The process is part of a Windows job object, so it ends when EveryScreen ends.
When the user disconnects, EveryScreen sends `disconnect`, closes stdin and
ends the process if it is still running two seconds later.

### Framing

Each message is a 4-byte little-endian length followed by that many bytes of
UTF-8 JSON: one object with a `type` member. Messages are at most 16 MiB.
Both sides ignore unknown message types and unknown members.

## Messages

### Start

1. EveryScreen → `{"type": "hello", "protocol": 1, "app": "EveryScreen 0.7.5"}`
2. Plugin → `{"type": "hello", "protocol": 1, "name": "RustDesk", "version":
   "0.1.0", "capabilities": ["password", "clipboard", "cursor"]}`, within 10
   seconds. If the plugin doesn't support the version EveryScreen sent, it
   answers with the highest version it supports, and EveryScreen reports that
   the plugin or EveryScreen needs an update.
3. EveryScreen → `connect`:

```json
{
  "type": "connect",
  "address": "rustdesk://123456789?server=hbbs.example.com&key=…",
  "username": "",
  "password": "",
  "title": "Office PC"
}
```

`username` is the address's `user` part, if any. `password` is set when
EveryScreen has one, either saved or just entered after an `auth_failed`. The
plugin must not store it.

### State (plugin → EveryScreen)

`{"type": "state", "state": "connected" | "auth_failed" | "failed" | "closed", "text": "…"}`

- `connected`: logged in. EveryScreen shows the screen when the first `frame`
  arrives.
- `auth_failed`: the password is missing or wrong. EveryScreen asks the user
  for it (offering to save it) and starts a new plugin process. This
  process should exit.
- `failed`: the connection couldn't be made. `text` explains why, in a
  sentence for the user.
- `closed`: the remote side closed a working connection.

If the plugin exits without sending `failed` or `closed`, EveryScreen reports
the connection as failed, with the exit code.

### Screen contents

Screen contents are passed through shared memory. EveryScreen creates a
Windows file mapping (a surface) and gives it to the plugin.

1. Plugin → `{"type": "surface_request", "width": 1920, "height": 1080}`
   when the remote screen size is known or changes.
2. EveryScreen → `{"type": "surface", "id": 3, "handle": 1234, "width": 1920,
   "height": 1080, "stride": 7680, "size": 8294400}`. `handle` is valid in the
   plugin's process (EveryScreen duplicates it there) and is opened with
   `MapViewOfFile` and `FILE_MAP_ALL_ACCESS`. Pixels are 32-bit BGRX, top row
   first, `stride` bytes per row. A new surface replaces the previous one; the
   plugin closes the old handle.
3. Plugin → `{"type": "frame", "surface": 3, "rects": [[x, y, w, h], …]}`
   after drawing. `rects` lists the changed areas; an empty list means the
   whole surface.
4. EveryScreen → `{"type": "frame_ack", "surface": 3}` after copying the
   changes. The plugin must not write to the surface until then. It can
   decode the next frame elsewhere in the meantime. Only one frame is in
   flight at a time.

### Cursor (plugin → EveryScreen, with `cursor`)

- `{"type": "cursor", "width": 32, "height": 32, "hot_x": 0, "hot_y": 0, "rgba": "<base64>"}`:
  the cursor image, 8-bit RGBA, straight alpha, top row first.
  `{"type": "cursor", "default": true}` means the standard arrow.
- `{"type": "cursor_pos", "x": 100, "y": 200, "visible": true}`: the
  remote cursor position, in surface pixels.

### Input (EveryScreen → plugin)

- `{"type": "key", "scancode": 30, "down": true}`: PC set-1 scancodes.
  E0-prefixed keys have `0x100` added (right Ctrl is `0x11D`, the arrows
  `0x148` and so on). Pause is sent as `0x21D` followed by `0x45`. Key
  combinations such as Ctrl+Alt+Del arrive as separate key events.
- `{"type": "pointer", "x": 100, "y": 200, "buttons": 1}`: absolute
  position in surface pixels. `buttons` is a mask: 1 left, 2 middle,
  4 right.
- `{"type": "wheel", "delta": 1}`: wheel notches, positive away from the
  user.
- `{"type": "resize", "width": 1600, "height": 900}`: with `resize`.
- `{"type": "mute", "muted": true}`: with `audio`.

### Clipboard (both directions, with `clipboard`)

`{"type": "clipboard", "text": "…"}`: the clipboard text on the sending side
changed. EveryScreen only sends and accepts clipboard text as the
connection's clipboard setting allows.

### End

- EveryScreen → `{"type": "disconnect"}`: close the connection and exit.

## Version history

1. First version.
