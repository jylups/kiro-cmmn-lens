# CMMN Lens (Kiro Crew app)

App id: `cmmn-lens`. A Kiro Crew version of the cmmn-lens plugin by
[jylups](https://github.com/jylups/cmmn-lens) (MIT). The viewer is the plugin's
MCP server, `@jylups/cmmn-lens-server`, started with `npx`. It needs Node 22 or newer.

## What it does

The `cmmn-viewer` skill tells the agent to open a viewer whenever it works on a
local `.cmmn`, `.bpmn`, `.bpmn20.xml`, `.dmn` or `.form` file, validate after each
edit, and highlight what it changed. Tools: `open_view`, `validate`, `highlight`,
`get_selection`, `get_changes`.

## Difference from the plugin

The plugin's prompt hook adds your selection and saved changes to each prompt.
Kiro Crew apps take no hooks, so the agent calls `get_selection` and `get_changes`
itself when you point at the diagram or say you edited it.

## Develop

```bash
kirocrew app install /Users/jcarvallo/Development/Node/kiro-cmmn-lens
kirocrew app update cmmn-lens   # after each edit; copies the folder again
```
