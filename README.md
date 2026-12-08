# ludusavi-recomp-manifest

An extra [Ludusavi](https://github.com/mtkennerly/ludusavi) manifest that tells Ludusavi where PC recompilations and ports of console games keep their saves. Ludusavi's main manifest doesn't know about these.

## Setup

1. In Ludusavi, open the **Other** screen and add this URL under **Manifest**:

   ```
   https://raw.githubusercontent.com/Axhyy/ludusavi-recomp-manifest/main/manifest.yml
   ```

2. On the **Other** screen, add the folder that holds your recomps (for example `C:\Games`) as a root with the store set to **Other**.

These recomps keep their saves next to the game, so Ludusavi finds each one by its folder name directly under that root. The folder names it recognizes are listed under `installDir` in `manifest.yml`. If yours is named differently, rename it or open a PR to add the name.

## Supported games

| Entry | Saves (inside the game folder) |
|---|---|
| inFAMOUS Second Son (Recomp) | `user/savedata` |
| Lost Odyssey (Recomp) | `save`, `profile`, `settings.ini` |
| Sly Cooper and the Thievius Raccoonus (Recomp) | `Saves` |
| Super Mario Galaxy (Nebula) | `data/saves`, `data/config.ini` |
| The Legend of Zelda: Ocarina of Time (Hookshot) | `user/save`, `hookshot_options.ini` |
| The Legend of Zelda: Tears of the Kingdom (Recomp) | `profile/save`, `totk.ini` |
| Xenoblade Chronicles 2 (Recomp) | `profile/save`, `xc2.ini` |

All entries are Windows-only for now. OpenGOAL (Jak 1-3) isn't here because Ludusavi's main manifest already covers it.

## Known issues

- Ludusavi uses only one matching folder per root. If two folders under the same root match one game (for example a spare `Hookshot` folder next to `The Legend of Zelda Ocarina of Time`), it may pick the one without saves. Keep one copy per root.
