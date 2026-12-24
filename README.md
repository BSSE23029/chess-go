<h1><picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/banner-dark.svg">
  <img src=".github/banner-light.svg" alt="chess-go: chess for your terminal, written from scratch in Go" width="100%">
</picture></h1>

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25599302.svg)](https://doi.org/10.5281/zenodo.25599302)

**Chess for your terminal, written from scratch in Go.** Play a friend, a bot or someone across the network, or use the rules engine in your own program.

![The chess-go launcher](docs/images/terminal-launcher.png)

## Play in a minute

Download a build from [Releases](https://github.com/BSSE23029/chess-go/releases), or build it with Go 1.26 or newer:

```sh
git clone https://github.com/BSSE23029/chess-go && cd chess-go
go install ./cmd/chess
chess
```

| I want to | Run |
|---|---|
| Open the menu | `chess` |
| Play the bot | `chess play bot --level Club --color black` |
| Play a friend at this keyboard | `chess play local --clock 10m --increment 3s` |
| Host a game | `chess host --addr 127.0.0.1:8080 --insecure` |
| Join it | `chess play remote http://127.0.0.1:8080 --create --match demo --player alice --color white` |

`--insecure` is for your own machine. To play over a network, give `chess host` a certificate with `--cert` and `--key`.

## What's inside

- **Complete rules.** Castling, en passant, promotion, draws, and FEN, SAN and PGN. Move generation is checked against known perft counts, such as 197,281 positions at depth 4.
- **A bot with a proper search.** Alpha-beta with iterative deepening, a transposition table, null-move pruning and quiescence search.
- **Online play that can't be cheated by the client.** The server checks every move, keeps the clocks, and lets players reconnect and others watch.
- **Very little borrowed code.** Two direct dependencies. The WebSocket framing and local network discovery are written by hand.
- **Repeatable builds.** CI builds the program twice and compares the two byte for byte.

## Use it as a library

```go
game, _ := chess.FromSAN([]string{"e4", "e5", "Nf3"})
move, _ := engine.New(3).ChooseMove(context.Background(), game.Position())
fmt.Println(move.UCI())
```

There are 55 more in [`examples/`](examples), each one runnable.

## How it fits together

```mermaid
flowchart LR
  UI[Terminal app] --> R[Rules]
  UI --> E[Bot] --> R
  UI <-->|HTTPS| S[Match server] --> R
  S --> DB[(Saved games)]
  T[Tournament runner] --> E
  T --> U[Any UCI engine]
```

## Test it

```sh
go test ./...
go run ./cmd/perft --depth 4   # prints 197281
```

## Learn more

[Commands](docs/cli.md) · [API](docs/api.md) · [Architecture](docs/architecture.md) · [How the search works](docs/algos.md) · [Performance](docs/performance.md) · [Security](docs/security.md) · [Troubleshooting](docs/troubleshooting.md) · [Contributing](docs/contributing.md)

[Play chess-go in your browser](https://razadev.pages.dev/chess/), or see more of my work at [razadev.pages.dev](https://razadev.pages.dev/work/).

## License

[MIT](LICENSE)
