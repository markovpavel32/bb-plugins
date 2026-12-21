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

## Plugins

- **[Todo Inline Plan](https://github.com/markovpavel32/bb-plugin-todo-inline-plan)** — shows a thread's active to-do plan as a collapsible card at the end of the timeline, and removes it once every task is done.

## Marketplace manifest

The catalog lives in [`marketplace.json`](./marketplace.json) and follows the [BB marketplace schema](https://getbb.app/schemas/marketplace.schema.json). Each entry points at a plugin's GitHub repository and a semver range over its `vX.Y.Z` release tags.
