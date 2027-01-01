# hng-intg-list

Community plugins for [Harmony-NG](https://github.com/Harmony-NG/harmony-ng) by Meir Miyara: the plugin catalog your Hub installs from, and an index of everything published.

## Add the catalog to your Hub

1. In the Hub web app open **Settings -> Plugins -> Repositories**.
2. Paste `https://raw.githubusercontent.com/mase1981/hng-intg-list/main/repository.json` and add the repository.
3. Open the **Marketplace** tab and install a plugin from the list. Entries from a community catalog show as unverified, so add only repositories you trust.

## Plugins

| Plugin | Controls | Repository |
|--------|----------|------------|
| [Epson Projector](https://github.com/mase1981/hng-intg-epson) | Epson projectors over PJLink, ESC/VP.net and Web Control: power, inputs, AV mute, Wake-on-LAN, live state | [hng-intg-epson](https://github.com/mase1981/hng-intg-epson) |
| [HDFury VRRooM](https://github.com/mase1981/hng-intg-hdfury) | HDFury VRRooM over its network port: inputs, EDID, HDCP, eARC, CEC, HDR and display settings, live input, signal and audio mode | [hng-intg-hdfury](https://github.com/mase1981/hng-intg-hdfury) |

## Files

- `repository.json` is the catalog the Hub reads: one entry per release with its download address and SHA-256.
- `registry.json` is the index of plugins, categories and developers.

## License

MIT License, see the LICENSE file.

## Disclaimer

This is an independent community project. It is not affiliated with, endorsed or sponsored by the Harmony-NG project, Logitech, Epson, HDFury or any other vendor. Product names and trademarks belong to their owners and are used only to identify the devices a plugin works with. Each plugin is built from public documentation and contains no vendor code or logos.
