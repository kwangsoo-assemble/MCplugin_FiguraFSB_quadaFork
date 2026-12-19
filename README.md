# MCplugin_FiguraFSB_quadaFork

A Figura Server Backend (FSB) plugin for Paper and Purpur servers.
The server you are connected to relays Figura avatar uploads, downloads and pings instead of the official cloud.
It is an unofficial fork of the FSB server code from the official [Figura](https://github.com/FiguraMC/Figura) repository, and it is not affiliated with FiguraMC.
Made with AI tools.

## At a glance

| | 26.4.1 (`main`) | 1.21.8 ([`1.21.8`](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork/tree/1.21.8) branch) |
|---|---|---|
| Version | `0.1.6.2+26.4.1` | `0.1.6.2` |
| Server | Paper / Purpur 26.4.1 | Paper / Purpur 1.21.8 |
| Java | 25 | 21 |
| Companion client | [MCmod_Figura_quadaFork](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork) `main` | [MCmod_Figura_quadaFork](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork) `1.21.8` branch |
| Plugin | name `FiguraFSB`, command `/fsb`, folder `plugins/FiguraFSB/` | the same |

The protocol changed, so the plugin does not work with the official Figura client.
Players need the companion client fork.
Downloads are on the [Releases](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork/releases) page.
Put the release jar on the server, not the `*-unshaded.jar`.

## What it does

- Runs FSB as a standalone server plugin.
- Lets avatars other than the host's exchange packets with the server.
- Reloads its settings with `/fsb reload`.
- Really blocks pings over the rate limit.
- Gives other plugins a public API (`FiguraFSBApi`, `FSBPingEvent`).
- Keeps online players connected when the plugin is reloaded.
- Saves user data every 5 minutes, with atomic writes.
- Removes unused avatars and player records with `/fsb cleanup`.

[MCplugin_FiguraController](https://github.com/kwangsoo-assemble/MCplugin_FiguraController) builds on this plugin for server-owned states and signals.

## More

The [wiki](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork/wiki) has the details.

- [Changes from upstream](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork/wiki/Changes-from-upstream)
- [Commands](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork/wiki/Commands): `/fsb reload` and `/fsb cleanup`
- [Saving user data](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork/wiki/Saving-user-data)
- [Plugin API](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork/wiki/Plugin-API): the API and the companion plugin
- [Settings](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork/wiki/Settings): `config.json`
- [Builds](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork/wiki/Builds): the two builds and how to build them
- [History](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork/wiki/History): version numbers and releases

## License

PolyForm Noncommercial 1.0.0, the same as the upstream Figura repository (`LICENSE.md`).
You may use it only for noncommercial purposes.
