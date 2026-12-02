# Tracks plugins

Plugins for [Tracks](https://github.com/bluegardenproject/tracks): agents and track types that tracks can use beside the built-in ones. They're neutral: nothing in them belongs to one company, team or service, so anyone can use them; what differs between users goes into each plugin's settings.

## Installing one

Clone this repo and add a plugin from its folder (Tracks reads its files at every start, so edits apply without a restart):

```sh
git clone https://github.com/bluegardenproject/tracks-plugins
tracks plugin add ./tracks-plugins/<plugin>
```

Installing straight from a git URL, pinned to a commit, needs Tracks to take a plugin from a subfolder of a repo; until it does, use a local checkout.

You can do the same in the Tracks window's Plugins tab. Nothing runs until you approve what the plugin asks for; an update that changes its permissions or code asks again.

## Layout

One folder per plugin:

```
<plugin>/
  plugin.yaml      the manifest: components, permissions, settings, MCP servers it needs
  briefs/          the system prompts of its trains and track types
```

What a manifest may say, and how Tracks runs it, is in Tracks' [docs/design/protocol.md](https://github.com/bluegardenproject/tracks/blob/main/docs/design/protocol.md). Plugins here need a Tracks that speaks the protocol version their manifest names.

## License

MIT, see [LICENSE](LICENSE).
