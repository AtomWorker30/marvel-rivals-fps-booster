# Contributing to FPS Booster for Marvel Rivals

Thanks for helping. The most useful contributions are measured: a setting, how you tested it, and the numbers.

## Ways to contribute

| You are… | You can… |
|---|---|
| A player | Report bugs, share benchmark results, vote in [Discussions](https://github.com/AtomWorker30/marvel-rivals-fps-booster/discussions) |
| A tinkerer | Research a setting in `GameUserSettings.ini` and post before/after captures |
| A translator | Add a locale in `locales/` and translate `README.<lang>.md` |
| A developer | Fix a [`good first issue`](https://github.com/AtomWorker30/marvel-rivals-fps-booster/labels/good%20first%20issue) |

## Ground rules for settings

Every change the app makes must be something a player could do by hand:

- the game's own `GameUserSettings.ini`, launch options, or Windows / driver options;
- recorded in the backup before it is applied, and undone by **Restore**;
- shown in the list of changes before the user applies it.

Pull requests that inject into the game, read or write game memory, modify game files other than the settings file, or attach to the game process will not be merged.

## Development setup

```bash
git clone https://github.com/AtomWorker30/marvel-rivals-fps-booster.git
cd marvel-rivals-fps-booster
# toolchain: .NET 8 SDK, Windows App SDK (WinUI 3), Visual Studio 2022 or Rider
dotnet build
dotnet test
```

## Pull request checklist

- [ ] One logical change per PR, linked to an issue (`Closes #123`)
- [ ] `dotnet build` and `dotnet test` pass
- [ ] Performance changes include a before/after benchmark (hardware, resolution, refresh rate)
- [ ] User-facing changes are added to `CHANGELOG.md` under **Unreleased**

## Code of conduct

Be kind and constructive. No harassment, no cheating tools, no requests to bypass anti-cheat.
