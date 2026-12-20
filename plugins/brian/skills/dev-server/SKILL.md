---
name: dev-server
description: "Use when starting a long-running process inside a Rex terminal: a development server, a file watcher, or a long build."
---

# Dev server

`dev-server` keeps a long-running process out of Brian's way and puts the page it serves in front of him, so the two of you look at the same page.

It applies inside a Rex terminal, where `REX_BLOCK` names your pane. `REX_SESSION` is usually unset, and every `rex` command accepts `-s "$REX_BLOCK"` in its place, resolving the session that holds your pane. A long-running process is anything that keeps running while you work.

## Done

- **Process.** Each long-running process runs in its own floating layer of your window, and the layer is minimized. Minimized, the process stays out of Brian's way, and he can open the layer whenever he wants to watch it. The calls below work as written, so run them without reading their schemas first. `command` is an argv array, so wrap anything that needs shell syntax as `["sh", "-c", "…"]`. `window_id` is required in practice: left out, the layer opens in whichever window is active, which can be another tab's. `rex api call` fills in `session_id` from `-s`.

  ```sh
  rex whoami --json | jq -r .window_id    # your pane's window
  rex api call -s "$REX_BLOCK" session.new_layer '{"window_id": "<window>", "bounds": [0.1, 0.1, 0.8, 0.6],
    "layout": {"block": {"flavor": "com.superlogical.terminal.shell", "label": "astro dev",
      "options": {"cwd": "/path/to/project", "command": ["bun", "run", "dev"]}}}}'
  # → {"layer_id": "layer:…", "block_ids": ["block:…"], …}
  rex api call -s "$REX_BLOCK" session.set_layer_state '{"layer_id": "<layer>", "state": "minimized"}'
  rex focus -s "$REX_BLOCK" "$REX_BLOCK"
  ```

  `session.close_layer` with the same `layer_id` stops the process and removes the layer.
- **Browser.** The page's weight picks its browser, settled from the project's dependencies and source before the page opens. A graphically heavy page opens in a Chrome window, because `terminal-browser` streams every frame into the terminal as an image and such a page would stutter there. Heavy means the page keeps redrawing a large area: WebGL or WebGPU scenes (three.js, Babylon.js, PixiJS), canvas games, full-screen shaders, map renderers, video, or continuous large animation. Ordinary apps, including ones with static charts and short transitions, open in `terminal-browser`. If a page turns out heavy after it opened there, close that tab and move the page to Chrome.
- **Light page.** One `terminal-browser` tab shows that page in a split to the right of your pane for the whole session. Brian then watches the page change while you work, and what you check is what he sees. The `terminal-browser` skill has the commands. Every check, yours or a subagent's, goes through that tab: `terminal-browser ls` gives its id (add `--all` when it lists nothing), and `terminal-browser action --tab <id>` reads, navigates, and reloads it. Each `open` or `new-tab` adds a tab that Brian has to close by hand.
- **Heavy page.** One `agent-browser` window, opened with `--headed` under a named `--session`, shows the page for the whole session, and every check goes through that session. The `agent-browser` skill has the commands. A WebGPU page also needs `--webgpu`.
- **Subagents.** A subagent does not load this skill, and left to its defaults it opens the page again on every check. When a subagent will look at the page, its dispatch prompt names the browser, gives it the tab id or session name, and says that every check goes through that one.
- **Focus.** Your pane has focus. A new split takes it, and until `rex focus -s "$REX_BLOCK" "$REX_BLOCK"` returns it, Brian's typing lands in the page.
- **Tailnet.** When Brian is talking to you from his Windows PC, the page is also reachable over Tailscale and he has its tailnet URL.

## Reading

Read the process's output with `rex capture -s "$REX_BLOCK" -b <block> --trim`, where `<block>` is the layer's block id; the block is a flag, not a positional argument.

Read a heavy page with `agent-browser --session <name>`. Read a light page with `terminal-browser action` (`snapshot`, `eval`, `screenshot`), and look for runtime errors in its `console` output, because its `errors` command comes back empty for them. `rex capture` returns nothing for the browser pane, which holds pixels and no text.
