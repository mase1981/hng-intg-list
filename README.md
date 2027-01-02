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
| [Eversolo](https://github.com/mase1981/hng-intg-eversolo) | Eversolo streamers over their local HTTP API: power on and off, transport, volume keys, mute, inputs, screen and navigation keys, live state and the song | [hng-intg-eversolo](https://github.com/mase1981/hng-intg-eversolo) |
| [Weather](https://github.com/mase1981/hng-intg-weather) | The weather of a town from Open-Meteo for the Weather app on the touchscreen remotes: now, the next 6 hours and 5 days | [hng-intg-weather](https://github.com/mase1981/hng-intg-weather) |
| [Player for LMS](https://github.com/mase1981/hng-intg-lmserver) | A player of Lyrion Music Server: transport, seek, shuffle, repeat, and the song, on the Hub | [hng-intg-lmserver](https://github.com/mase1981/hng-intg-lmserver) |
| [Player for Roon](https://github.com/mase1981/hng-intg-roon) | A Roon zone: transport, seek, shuffle, repeat, Roon Radio, and the song, on the Hub | [hng-intg-roon](https://github.com/mase1981/hng-intg-roon) |
| [KEF Wireless Speakers](https://github.com/mase1981/hng-intg-kef) | KEF LS50 Wireless and LSX (first generation): power, volume, inputs, playback and speaker settings, with live state. Not tested on a real device. | [hng-intg-kef](https://github.com/mase1981/hng-intg-kef) |
| [Cambridge Audio StreamMagic](https://github.com/mase1981/hng-intg-cambridge-audio) | Cambridge Audio StreamMagic units: power, volume, sources, playback, now playing and unit settings. Not tested on a real device. | [hng-intg-cambridge-audio](https://github.com/mase1981/hng-intg-cambridge-audio) |
| [JBL MA AV Receivers](https://github.com/mase1981/hng-intg-jblav) | JBL MA510, MA710, MA7100HP and MA9100HP: power, volume, inputs, surround modes, menu keys and settings. Not tested on a real device. | [hng-intg-jblav](https://github.com/mase1981/hng-intg-jblav) |
| [Monoprice HTP-1](https://github.com/mase1981/hng-intg-monoprice-htp1) | Monoprice Monolith HTP-1: power, volume, inputs, sound modes, remote keys, Dirac slots and trims. Not tested on a real device. | [hng-intg-monoprice-htp1](https://github.com/mase1981/hng-intg-monoprice-htp1) |
| [Arcam AV Receivers](https://github.com/mase1981/hng-intg-arcam) | Arcam receivers, processors and amplifiers: power, volume, mute, inputs, sound modes and menu keys. Not tested on a real device. | [hng-intg-arcam](https://github.com/mase1981/hng-intg-arcam) |
| [Anthem AV Receiver](https://github.com/mase1981/hng-intg-anthem) | Anthem MRX receivers and AVM processors: power, volume, inputs, listening modes, speaker levels and menu keys per zone. Not tested on a real device. | [hng-intg-anthem](https://github.com/mase1981/hng-intg-anthem) |
| [madVR Envy](https://github.com/mase1981/hng-intg-madvr) | madVR Envy: power and Wake-on-LAN, menus, navigation, aspect ratio and picture toggles. Not tested on a real device. | [hng-intg-madvr](https://github.com/mase1981/hng-intg-madvr) |
| [HEOS Player](https://github.com/mase1981/hng-intg-heos) | Denon and Marantz HEOS players: playback, volume, inputs, favourites and grouping with live state. Not tested on a real device. | [hng-intg-heos](https://github.com/mase1981/hng-intg-heos) |

## Files

- `repository.json` is the catalog the Hub reads: one entry per release with its download address and SHA-256.
- `registry.json` is the index of plugins, categories and developers.

## Credits

The idea of one community list for integrations comes from [uc-intg-list](https://github.com/JackJPowell/uc-intg-list) by [Jack Powell](https://github.com/JackJPowell) (@JackJPowell), which does this for the Unfolded Circle Remote. Thank you, Jack.

## License

MIT License, see the LICENSE file.

## Disclaimer

This is an independent community project. It is not affiliated with, endorsed, sponsored or approved by the vendors of the devices a plugin controls, Logitech, the Harmony-NG project or any other company or person named here.

The author does not own, and claims no rights in, the products, software, firmware, protocols or APIs of the vendors of the devices a plugin controls that plugins talk to. All product names, logos and trademarks, and all rights in the products and their interfaces, belong to their respective owners and are reserved to them. Names are used only to identify the devices the plugin works with.

The plugin is written from publicly available documentation and from the author's own integrations. Where it was tested on a real device, the README says which device and what was sent. It contains no vendor code, firmware, assets or confidential information, and it ships no credentials, keys or tokens: users bring their own.

The software is provided "as is", without warranty of any kind, express or implied, including fitness for a particular purpose and non-infringement. Use it at your own risk. The author accepts no responsibility or liability for any damage, data loss, malfunction, loss of warranty or service, or any other consequence of using it, including damage to your devices or network. Controlling a device this way may be outside what its manufacturer supports or warrants; you are responsible for following the manufacturer's terms.

If you hold rights in something used here and want it changed or removed, open an issue and it will be handled promptly.

## Support & Community

- **GitHub Issues**: [Report bugs and request features](https://github.com/mase1981/hng-intg-list/issues)
- **Developer**: [Meir Miyara](https://www.linkedin.com/in/meirmiyara)
