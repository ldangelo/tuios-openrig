# tuios-openrig plugin

A **tuios** plugin that integrates OpenRig seats into the tuios terminal UI.

## What it does
- Lists OpenRig worktrees/sessions inside a tuios pane.
- Allows attaching a pane to an existing OpenRig session (`openrig attach <sid>`).
- Launches a new OpenRig‑managed agent in its own pane (`openrig launch <agent> [--args …]`).
- Provides status, logs and quick‑kill commands for OpenRig sessions.
- Emits `pi-intercom` messages so that other Pi sessions can track OpenRig activity.

## Design – using OpenRig *factory* spec
OpenRig defines a **factory** JSON schema (`factory.json`) that describes how a plugin
creates, registers and validates actions. The plugin follows that schema:
```json
{
  "$schema": "https://openrig.dev/schemas/factory.json",
  "id": "tuios-openrig",
  "name": "tuios‑OpenRig bridge",
  "version": "0.1.0",
  "description": "Bridge OpenRig seat management into tuios",
  "actions": [
    {"id":"list","command":"openrig ws list","key":"Ctrl+Space>o"},
    {"id":"attach","command":"openrig ws attach %sid%","key":"Ctrl+Space>o a"},
    {"id":"launch","command":"openrig agent launch %agent% %args%","key":"Ctrl+Space>o l"},
    {"id":"kill","command":"openrig ws kill %sid%","key":"Ctrl+Space>o k"},
    {"id":"status","command":"openrig ws status %sid%","key":"Ctrl+Space>o s"},
    {"id":"logs","command":"openrig ws logs %sid%","key":"Ctrl+Space>o n"}
  ]
}
```
The Lua plugin reads this file at load time, registers the actions with tuios via
`require('tuios').register_actions(plugin.actions)` and sets up a small helper module
`tuios_openrig.lua` that expands the `%sid%` and `%args%` placeholders.

## Repository layout
```
├─ .git/                # git metadata
├─ .gitignore           # standard ignores
├─ README.md            # this file
├─ factory.json         # OpenRig factory spec used by the plugin
├─ plugin.lua           # tuios plugin entry point (Lua)
└─ src/
   └─ tuios_openrig.lua # helper functions
```

## Installation
```bash
# install the plugin into tuios
# from the plugin directory:
#   (ensure you are in ~/Development/tuios-openrig)
# run:
#   tuios plugins install .
```

After installing, the plugin appears under **OpenRig Bridge** in the tuios command palette. Use the leader key (`Ctrl+Space`) then `o` followed by the action name (`list`, `attach`, `launch`, `kill`, `status`, `logs`).
```bash
# clone the repo (or add as a submodule to your dotfiles)
git clone https://github.com/<your‑user>/tuios-openrig.git ~/Development/tuios-openrig
# install into tuios
tuios plugins install ~/Development/tuios-openrig/plugin.lua
# enable backend mode (required for OpenRig integration)
# add to your tuios config: `backend = true`
```

## Development
- Run `luacheck` on `src/` to lint the Lua code.
- CI is provided via GitHub Actions (`.github/workflows/ci.yml`).

## License
MIT – see LICENSE file.
\n## Demo
