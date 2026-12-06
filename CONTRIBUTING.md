# Contributing

Thanks for wanting to help. This repository holds client mods for [Horizon](https://github.com/horizon-rust/horizon)
(Minecraft: Java Edition 26.3 in Rust), written as WebAssembly mods on Horizon's mod SDK. New mods, fixes, tests,
translations and better READMEs are all welcome, and so are first-time contributors.

If you are unsure where to start, open an issue and say what you would like to work on.

## Ways to help

- **Fix a bug or limit** in a mod in `mods/`. Each mod's README has a **Limits** section: those are good starting points.
- **Port a mod** that was frozen when Horizon's earlier mod system ended (the registry's `archive/native-v1/`), or
  write an original one.
- **Add tests.** `cargo test` in a mod folder covers the logic that doesn't need the game (text, formats, maths).
- **Improve docs**: a README, a screenshot, a clearer explanation of a setting.
- **Translate**: each mod's strings are in `assets/<id>/lang/en_us.json`.

## Getting set up

You need Rust (via [rustup](https://rustup.rs)) and `cargo-horizon-mod` from the Horizon commit the mod pins.
Each mod's `Cargo.toml` names that commit under `[package.metadata.horizon] sdk`:

```sh
pin=$(sed -nE 's/^sdk = "([0-9a-f]{40})"$/\1/p' mods/<id>/Cargo.toml)
git clone https://github.com/horizon-rust/horizon /tmp/horizon
git -C /tmp/horizon checkout "$pin"
cargo install --locked --path /tmp/horizon/crates/cargo-horizon-mod
```

Then, inside a mod folder:

```sh
cargo test                                         # logic tests
cargo horizon-mod build --wasm                     # target/horizon-mod/<id>.hmod
cargo horizon-mod check target/horizon-mod/<id>.hmod
```

To try it in the game, install the `.hmod` in the Horizon launcher (**Mods**, then **Horizon**).

You don't have to build locally: every pull request is built, checked and tested by GitHub Actions
(`.github/workflows/build.yml`), and the built packages are attached to the run as the `packages` artifact.

## Adding a new mod

1. Make `mods/<id>/` with the same files as the others: `horizon-mod.toml`, `Cargo.toml` (pinned SDK),
   `src/lib.rs`, `assets/<id>/lang/en_us.json`, `icon.png`, `LICENSE` and `README.md`. Copying a small mod such as
   `mods/death_coords/` and renaming it is the quickest start: `python tools/rename_mod.py OLD_ID NEW_ID "New Name"`
   does the renaming (read the `src/` diff afterwards, it replaces the id as plain text).
2. Draw the icon: add an entry for your id to `ICONS` in `tools/icons.py`, then run `python tools/icons.py` from the
   repository root. Or ship your own 128 x 128 PNG.
3. Write the README like the others: what it does, commands and settings, limits, where it keeps data, build, licence.
4. Open a pull request. CI must pass, including the registry's own checker.

## Rules for mods

- **Client-side and fair.** Mods here don't give an advantage on servers. Something that would (like x-ray) must be
  limited to single-player, as `xray_single_player` is.
- **Credit and licence.** A port credits the mod it follows and keeps that mod's licence in its folder. Code written
  here is MIT unless the folder says otherwise.
- **Ids.** An archived registry id belongs to its original owner: give a port a new id and name.
- **Not needed?** If Horizon already does what a mod does, it goes in `parked/` with a line saying why, not in `mods/`.

## Pull requests

- Keep one mod or one change per pull request.
- Say what you changed and how you tested it (tests, and in the game if you could).
- Bump `version` in both `horizon-mod.toml` and `Cargo.toml` when a released mod's behaviour changes.

## Releases (maintainers)

A release must build to the `[wasm]` table committed in its `horizon-mod.toml`. CI warns when a build writes a new
one: commit the `out/<id>.horizon-mod.toml` from the run's `packages` artifact, then push a tag `<id>-v<version>`.
The workflow publishes `<id>-<version>.hmod` as a GitHub release, the file the registry entry names.

## Questions

Open an issue, or reach Abuzar on [LinkedIn](https://linkedin.com/in/abuzar310) or [X](https://x.com/AbuzarFiroz01).
