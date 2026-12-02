# Rabbit Roller

Jump and roll your way through the world as a cute rabbit in this endless runner game.

Rabbits hop toward you on a five-lane road. Steer left and right to dodge them: a rabbit that
reaches your lane is a **miss**, one that passes in another lane is a **point**. Three misses end
the round, and the rabbits come faster as the score grows.

Written in Go on [Ebitengine](https://ebitengine.org); built and published by WarpEngine.

## Controls

| Input | Action |
|-------|--------|
| Left / Right | change lane |
| Z, Space or Enter | start, confirm |

## Building

| Command | What it does |
|---------|--------------|
| `make` | builds the desktop binary into `bin/` |
| `make run` | builds and runs it |
| `make check` | `go vet ./...` |
| `make web` | the WebAssembly build into `dist/` |

Every push to the default branch builds it in the pipeline (`.woodpecker.yaml`, platform
`ebitengine`); a version tag releases it.

The pictures are drawn in `assets_src/*.aseprite` and exported with WarpEngine Paint into
`assets/` (`we.paint.json` holds the export settings).

## License

MIT, see [LICENSE](LICENSE).
