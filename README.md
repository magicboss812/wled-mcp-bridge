<p align="center">
  <img src="assets/banner.gif" width="680" alt="Pixel art of a suspension bridge between a computer terminal and an ESP32 board. Its deck is an LED strip, and three large LEDs on it spell MCP.">
</p>

<p align="center">
  <a href="https://github.com/magicboss812/wled-mcp-bridge/actions/workflows/test.yml"><img src="https://img.shields.io/github/actions/workflow/status/magicboss812/wled-mcp-bridge/test.yml?branch=main&label=tests&style=flat-square" alt="Test status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-EUPL--1.2-blue?style=flat-square" alt="Licence: EUPL 1.2"></a>
  <img src="https://img.shields.io/badge/node-22%2B-blue?style=flat-square" alt="Node.js 22 or later">
</p>

# wled-mcp-bridge

This server lets AI agents control LED lights that run [WLED](https://github.com/wled/WLED). It works with any
agent that supports the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP), such as Claude Code, Codex
or LM Studio. The controller keeps its normal WLED firmware.

<p align="center">
  <img src="assets/demo.gif" width="612" alt="Pixel art animation of a room with a lit shelf and desk. Typed requests make the desk blue, put a fire effect on the shelf, dim the lights and turn them off.">
</p>

## What you can ask for

- "Make the desk blue and put a fire on the shelf."
- "Which effects react to music?"
- "Dim the lights to a third over ten seconds."
- "Turn everything off in half an hour."
- "Switch to my reading preset."
- "Make a palette from dark blue to turquoise and use it on the desk."
- "Save this look as movie night."

The desk and the shelf are [segments](https://kno.wled.ge/features/segments/), which you name in the WLED web
interface. Effects, palettes and presets also go by name. When a name fits several entries, the agent gets the list
and has to choose.

WLED confirms a request even when it ignored a value. The bridge compares the result with the request and tells the
agent what is different. It also explains why a change may be invisible, for example because the light is off or the
palette hides the colour.

## Setup

You need [Node.js](https://nodejs.org/) 22 or later, [Git](https://git-scm.com/downloads), and the address of your
controller. If the WLED web interface opens at `http://192.0.2.10`, the address is `192.0.2.10`.

### Claude Code

```bash
claude mcp add --env WLED_HOST=192.0.2.10 --transport stdio wled -- npx -y --allow-git=root github:magicboss812/wled-mcp-bridge
```

### Codex

```bash
codex mcp add wled --env WLED_HOST=192.0.2.10 -- npx -y --allow-git=root github:magicboss812/wled-mcp-bridge
```

### Claude Desktop, LM Studio and others

Most other agents read this JSON:

```json
{
  "mcpServers": {
    "wled": {
      "command": "npx",
      "args": ["-y", "--allow-git=root", "github:magicboss812/wled-mcp-bridge"],
      "env": { "WLED_HOST": "192.0.2.10" }
    }
  }
}
```

| Agent | Where it goes |
|---|---|
| Claude Desktop on Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| Claude Desktop on macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| LM Studio | "Program" tab, "Install", "Edit mcp.json" |
| Claude Code, for one project | `.mcp.json` in the project folder |

The first start downloads and builds the bridge, which can take a minute.

### From a local copy

```bash
git clone https://github.com/magicboss812/wled-mcp-bridge.git
cd wled-mcp-bridge
npm ci
```

Then use `node` as the command and the full path of `dist/index.js` as its argument.

## One bridge for several agents

<p align="center">
  <img src="assets/overview.png" width="756" alt="Pixel art diagram. Three AI agents reach the bridge through MCP, the bridge reaches the WLED controller through HTTP, and the controller drives an LED strip.">
</p>

Agents on other computers can share one bridge over HTTP. Start it on a computer that stays on, here with the
address `192.0.2.5`:

```bash
export WLED_HOST=192.0.2.10
export WLED_MCP_TRANSPORT=http
export WLED_MCP_BIND=192.0.2.5
export WLED_MCP_ALLOWED_HOSTS=192.0.2.5
export WLED_MCP_TOKEN=<your-token>
npm start
```

In PowerShell, write `$env:WLED_HOST = '192.0.2.10'` and so on.

This command prints a new token:

```bash
node -e "console.log(crypto.randomBytes(32).toString('hex'))"
```

The agents connect to `http://192.0.2.5:8787/mcp` with the header `Authorization: Bearer <your-token>`. In Claude Code
this is one command:

```bash
claude mcp add --transport http wled http://192.0.2.5:8787/mcp --header "Authorization: Bearer <your-token>"
```

On a network address, the bridge refuses to start without a token and a list of allowed hosts. The connection is not
encrypted, so anyone who can record the traffic in your network can read the token. In a network that you do not
trust, put a VPN or a reverse proxy with TLS in front. Never forward a port from the internet to the bridge or to the
controller.

## Tools

| Tool | What it does |
|---|---|
| `wled_get_status` | Power, brightness, active preset, and the effect, palette and colours of every segment |
| `wled_list_effects` | Searches the effects on this controller and marks flashing and sound-reactive ones |
| `wled_describe_effect` | Explains the sliders and switches of one effect, with defaults |
| `wled_list_palettes` | Searches the colour palettes |
| `wled_list_presets` | Lists saved presets and playlists |
| `wled_set_light` | Power and master brightness, with an optional fade of up to 60 seconds |
| `wled_set_segment` | Colours, effect, palette, sliders, brightness and power of one or all segments |
| `wled_apply_preset` | Activates a preset or playlist by name or number |
| `wled_set_nightlight` | Timer of 1 to 255 minutes that dims the lights or turns them off |
| `wled_save_preset` | Stores the current look as a new preset |
| `wled_save_palette` | Adds a palette of 2 to 16 colours, which WLED shows as "Custom 0", "Custom 1" and so on |
| `wled_delete_preset` | Deletes a preset. Needs `WLED_MCP_ALLOW_PRESET_WRITES=true` |

Both save tools only add something new. With `WLED_MCP_ALLOW_PRESET_WRITES=true`, they can also replace presets and
custom palettes, and the agent can delete presets. Custom palettes are deleted in the palette editor of WLED.

There are no tools for Wi-Fi, LED outputs, pins, segment layout, firmware or restarts.

## Settings

| Variable | Default | Meaning |
|---|---|---|
| `WLED_HOST` | required | Address of the controller, with `:port` if it is not 80. Without `http://` |
| `WLED_MCP_TIMEOUT_MS` | `5000` | Time limit for one request to the controller, 100 to 60000 |
| `WLED_MCP_TRANSPORT` | `stdio` | `stdio` when the agent starts the bridge, `http` for a shared one |
| `WLED_MCP_BIND` | `127.0.0.1` | Address that the HTTP server listens on |
| `WLED_MCP_PORT` | `8787` | Port of the HTTP server |
| `WLED_MCP_TOKEN` | none | At least 32 characters. Required on a network address |
| `WLED_MCP_ALLOWED_HOSTS` | this computer | Addresses that agents use to reach the bridge, separated by commas, without port |
| `WLED_MCP_ALLOW_PRESET_WRITES` | `false` | `true` allows replacing presets and custom palettes, and deleting presets |
| `WLED_MCP_LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error`. Logs go to stderr |

One bridge controls one controller. For two controllers, add the server twice under different names.

## Problems

| Message | Cause |
|---|---|
| `Cannot connect to the controller` | It has no power, or the router gave it a new address |
| `No answer from the controller within 5 s` | It is busy, or its Wi-Fi signal is weak |
| `The answer does not look like WLED` | `WLED_HOST` belongs to another device |
| `WLED is locked with a settings PIN` | Saving a palette needs the settings to be unlocked in the WLED web interface |
| `Invalid Host`, HTTP status 403 | The address that the agent uses is missing in `WLED_MCP_ALLOWED_HOSTS` |
| HTTP status 401 | The token is missing or wrong |
| The agent cannot start `npx` on Windows | Use `cmd` as the command, with `/c` and `npx` as the first arguments |

## Tested with

The author used the bridge with one controller, an ESP32 with WLED 16.0.1 and 121 RGB LEDs. Brightness, colours,
effects, applying presets, the nightlight and adding a palette work there. Saving and deleting presets, replacing
palettes, LEDs with a white channel, 2D matrices and the shared bridge on a second computer have only run in the automated
tests, against a simulated controller.

## Development

```bash
npm ci
npm test
node assets/draw.mjs   # draws the pictures of this page
```

The tests start a simulated controller and never contact a real one. `npm run test:live` is the exception. It changes
the lights of a real controller for a few seconds and restores them, and runs only with `WLED_HOST` and
`WLED_MCP_LIVE_TEST=1`.

Comments in the code name files such as `wled00/json.cpp`. Those belong to the
[WLED firmware](https://github.com/wled/WLED) and show where a behaviour comes from.

Claude Code wrote the code, the tests, this page and the script that draws the pictures. The author chose the
approach and tested the bridge on real lights.

## Photosensitivity

Some WLED effects flash strongly. The bridge marks strobe, blink, flash and lightning effects for the agent by their
names, so others may flash without a mark. If flashing light is dangerous for you, do not let an agent choose effects
on its own.

## Licence

[EUPL 1.2](LICENSE), the same licence as WLED. This is an independent project and is not part of WLED.
