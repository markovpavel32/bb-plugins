# Pavel's BB Plugins

Custom [BB](https://getbb.app) plugin marketplace by Pavel Markov.

## Add this marketplace

```sh
bb marketplace add git:github.com/markovpavel32/bb-plugins@main
```

Then search and install entries:

```sh
bb plugin search todo
bb plugin install todo-inline-plan@pavel-plugins
```

## Clay collection

Install the theme, sidebar and chat together with `bb plugin install ryadom-clay-suite@pavel-plugins`. Suite keeps existing installations. Disable Space Scope, Compact Prompt Form and Unread Threads Highlight before switching to the combined plugins.

- **[Clay Sidebar](https://github.com/markovpavel32/bb-plugin-clay-sidebar)** — Group threads by project, spot unread replies and see your selection immediately while messages load.
- **[Clay Chat](https://github.com/markovpavel32/bb-plugin-clay-chat)** — Fold the composer while reading and see a loading placeholder when switching between conversations.
- **[Ryadom Clay Suite](https://github.com/markovpavel32/bb-plugin-ryadom-clay-suite)** — Install Ryadom Clay, Clay Sidebar and Clay Chat together, then choose the theme and thread list in one place.

## Plugins

- **[Ryadom Clay](https://github.com/markovpavel32/bb-plugin-ryadom-clay)** — warm light and dark theme with clay accents, a compact sidebar and styled conversation cards.

- **[Todo Inline Plan](https://github.com/markovpavel32/bb-plugin-todo-inline-plan)** — shows a thread's active to-do plan as a collapsible card at the end of the timeline, and removes it once every task is done.
- **[Compact Prompt Form](https://github.com/markovpavel32/bb-plugin-prompt-form-compact)** — single-line desktop composer that folds as you scroll up and expands when you return to the bottom.
- **[Recall](https://github.com/markovpavel32/bb-plugin-recall)** — search past visible threads in the current project and open exact source messages.
- **[Spill](https://github.com/markovpavel32/bb-plugin-spill)** — keeps build/test logs on disk, gives the agent a bounded tail, and opens the full log in BB.
- **[Unread Threads Highlight](https://github.com/markovpavel32/bb-plugin-unread-threads-highlight)** — marks unread threads in the sidebar and accents project headers with unread threads.

## Marketplace manifest

The catalog lives in [`marketplace.json`](./marketplace.json) and follows the [BB marketplace schema](https://getbb.app/schemas/marketplace.schema.json). Each entry points at a plugin's GitHub repository and a semver range over its `vX.Y.Z` release tags.
