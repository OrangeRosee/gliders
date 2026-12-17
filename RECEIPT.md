# Package receipt: Gliders 0.1.3

| field | value |
|---|---|
| version | `0.1.3` |
| file | `gliders-0.1.3.hmod` |
| bytes | 287,353 |
| sha256 | `d4bc8fa86e568522d1a34f01d008ebb30fee2fc295e1d6ac543e9fb418fe5bcb` |
| source | tag `v0.1.3`: the tree there is the source that produced the archive |
| game | 26.3 |
| horizon | `8c402229c92778294e2a729623355f8427372a3c` |
| horizon-mixins | `e59da9094f0c2fdda6c627fe9eff22dec6a906f0` |

## Verification

- Built with `cargo horizon-mod build` against the SDK of the pinned Horizon build, on Windows 11, 2026-12-17.
- `cargo horizon-mod check` on this file passes: native-mod, native-1, portable.
- The unit tests of the game-independent modules `flight`, `anim` and `armor` pass (51 tests).
- The source also type-checks against the prebuilt API of the 7ec3f5b Nightly.
- In game: built in the Horizon Launcher on the 7ec3f5b Nightly and tried in singleplayer by the author.
