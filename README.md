# MyGS components

The store parts [MyGS](https://github.com/my-game-station/mygs) downloads when you sign in to a store or play a game that needs them.
You do not need to download anything here yourself.

| Part | Store | Licence | Source |
| --- | --- | --- | --- |
| `steam-helper` | Steam | MIT, with the notices of its parts inside | [mygs](https://github.com/my-game-station/mygs) `stores/steam/helper` |
| `steam-core` | Steam | MIT, with the notices of its parts inside | [mygs](https://github.com/my-game-station/mygs) `stores/steam/runtime` |
| `legendary` | Epic Games | GPL-3.0 | [legendary](https://github.com/legendary-gl/legendary), also in its release |
| `gogdl` | GOG | GPL-3.0 | [heroic-gogdl](https://github.com/Heroic-Games-Launcher/heroic-gogdl), also in its release |
| `nile` | Amazon Games | GPL-3.0 | [nile](https://github.com/imLinguin/nile), also in its release |

Every part is a [release](https://github.com/my-game-station/components/releases) of its own. A published part is never replaced or
removed: each MyGS version names the exact parts it was tested with and their SHA-256 in `stores/components.json`, and refuses any
other file. The licence of this repository's own text is MIT.
