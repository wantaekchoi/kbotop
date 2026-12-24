<div align="center">

# kbotop

KBO baseball in your terminal, with scores, text play-by-play and strike-zone pitch tracking.

[![crates.io](https://img.shields.io/crates/v/kbotop?style=flat-square)](https://crates.io/crates/kbotop)
[![Release](https://img.shields.io/github/v/release/wantaekchoi/kbotop?style=flat-square)](https://github.com/wantaekchoi/kbotop/releases)
[![CI](https://img.shields.io/github/actions/workflow/status/wantaekchoi/kbotop/ci.yml?style=flat-square&label=CI)](https://github.com/wantaekchoi/kbotop/actions/workflows/ci.yml)
[![License: Unlicense](https://img.shields.io/badge/license-Unlicense-blue?style=flat-square)](LICENSE)
[![codecov](https://codecov.io/gh/wantaekchoi/kbotop/branch/main/graph/badge.svg)](https://codecov.io/gh/wantaekchoi/kbotop)

![demo](docs/demo.en.gif)

[한국어](README.md)

</div>

Leave it open and it keeps itself up to date. It's a single binary and doesn't need an API key.

## What you get

The game list shows each game's status and score, the starting pitchers, the ballpark and the broadcaster. Before first pitch it shows how many hours and minutes are left.

Open a game and you get the score, inning, count, outs and runners, with the play-by-play underneath. Every pitch is plotted in the strike zone and in a side view with its location and speed. The linescore is on the same screen, and so is the current matchup: the batter's day so far, the pitcher's pitch count, and their career head-to-head. Press `[` to go back through earlier at-bats. If you go back past the start of an inning, it loads the one before.

The standings have wins, losses, win rate and games behind, plus the last five games and the current streak. `Enter` opens a team's season batting and pitching stats.

There are also headlines from press RSS feeds (`n` for the list and an excerpt) and links to each club's official site and shop (`o`).

Refresh intervals: 5 seconds for the live view (configurable), 60 for the game list, 90 for the standings. Finished games are checked once every 5 minutes.

## Install

**Homebrew** (macOS · Linux)

```sh
brew install wantaekchoi/tap/kbotop
```

**Prebuilt binary** (macOS arm64/x64 · Linux)

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/wantaekchoi/kbotop/releases/latest/download/kbotop-installer.sh | sh
```

**Windows**

Download `kbotop-x86_64-pc-windows-msvc.zip` from [Releases](https://github.com/wantaekchoi/kbotop/releases/latest), unzip it, and run `kbotop.exe`. (The script above also works from Git Bash or MSYS.)

**cargo**

```sh
cargo install kbotop
```

## Usage

```sh
kbotop                    # today's games
kbotop --team lg          # straight into your team's live game
kbotop --date yesterday   # also: YYYY-MM-DD, YYYYMMDD, today, tomorrow, +N, -N
kbotop --lang en          # ko / en / ja (default: auto by locale)
kbotop --tz +09:00        # display time zone (default: detected from the system)
kbotop --license          # notices for the statically linked open source
```

| Keys | |
|---|---|
| `j` `k` · `gg` `G` | move |
| `Enter` | open a game (live view) or a team (season stats) |
| `Tab` | games ↔ standings |
| `←` `→` | one pitch at a time (live view) |
| `[` `]` | step through past at-bats; going back past the start of an inning loads the one before |
| `F2` `F9` | date · settings |
| `o` `n` | team links · news |
| `Esc` `q` | back · quit |

Press `?` in the app for the full list.

You can also use the mouse if you turn it on in `F9`: click to select, click again to open, scroll with the wheel. It's off by default because your terminal loses drag-to-select while it's on (hold Shift while dragging to copy).

## Configuration

Changes made in `F9` save right away. The file lives at `$XDG_CONFIG_HOME/kbotop/config.toml` on Linux (falling back to `~/.config/kbotop/`), `~/Library/Application Support/kbotop/` on macOS, `%APPDATA%\kbotop\config\` on Windows.

A theme is a preset (`default` · `high-contrast` · `mono`) plus an accent color.

```toml
favorite_team = "lg"     # team alias, same values as --team
poll_secs = 5            # live refresh interval, in seconds
lang = "ko"              # ko · en · ja
timezone = "auto"        # auto · kst · an offset like +09:00
mouse = false            # click and wheel (while on, the terminal loses drag-to-select)

[theme]
preset = "default"       # default · high-contrast · mono
accent = "#ff6600"       # team · none · cyan/green/yellow/magenta/blue/red · #rrggbb
```

Missing keys fall back to their defaults, so a file written by an older version still opens.

`mono` uses no color at all, so it stays readable on monochrome terminals.

## Disclaimer

This is an unofficial, fan-made tool. Data comes from Naver Sports' public (unofficial) endpoints, and the rights to it belong to the KBO and Naver. Please keep it to personal, non-commercial use. If a rights holder asks for something, I'll act on it promptly.

News comes from each publisher's RSS feed: the headline and a short excerpt only. Follow the link for the full article.

When running in Korean, kbotop fetches a list of tips for the bottom ticker from this repository once at startup. If that fails, it uses the built-in list. Other languages don't make the request.

## Versioning

From 1.0 on, the CLI flags (`--team`, `--date`, `--lang`, `--tz`, `--license`) and the `config.toml` keys listed under Configuration are stable: none will be removed or renamed before 2.0. The keys in the table above and in the in-app help (`?`) will keep doing what they do now, though new ones may be added.

That doesn't cover screen layout, colors, wording or the data source. Naver Sports is the only source and there is no fallback, so if it gets cut off, kbotop stops getting new data.

## License

[The Unlicense](LICENSE) (public domain). Dependency license notices are in [THIRD-PARTY.md](THIRD-PARTY.md).
