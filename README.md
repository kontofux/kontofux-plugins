# Kontofux plugins

The plugins the [Kontofux](https://github.com/kontofux/kontofux) project
publishes, signed with its key. Kontofux trusts plugins signed with it
without asking (Preferences → Plugins); its fingerprint, as Kontofux shows
it:

    72ec 3bb7 2b80 e81d 4db4 ed4e 4693 ce38 6eb3 624e 2e47 0d1f 0cc2 c988 4016 39d0

| Plugin | Kind | What |
|---|---|---|
| [open-banking.io](open-banking-io/README.md) (`open-banking-io`) | account service | balances and transactions of the banks you connected at [open-banking.io](https://open-banking.io), with your own account there |

Plugins are optional add-ons: Kontofux builds and runs without any, and runs
a plugin only after you allowed plugins and approved what it may do. Each
runs in a sandboxed process of its own, reaches only the hosts its manifest
declares, and only reads balances and transactions. How Kontofux runs them
and what they can and can't reach: Kontofux's
[docs/plugins.md](https://github.com/kontofux/kontofux/blob/main/docs/plugins.md)
and [threat model](https://github.com/kontofux/kontofux/blob/main/docs/threat-model.md).

## Installing

Download the `.kfxplugin` file of a plugin's newest
[release](https://github.com/kontofux/kontofux-plugins/releases), then in
Kontofux: Preferences → Plugins → **Allow Plugins**, **Install from File…**,
and approve it. Check the download first if you like:

```sh
sha256sum --check --ignore-missing SHA256SUMS
gh attestation verify open-banking-io-0.1.0.kfxplugin --repo kontofux/kontofux-plugins
```

Each plugin needs the Kontofux version its manifest names
(`about.min_kontofux`); an older Kontofux lists it as needing a newer one.

## Developing

A cargo workspace (MIT OR Apache-2.0), built with Kontofux's plugin kit, a
git dependency on a tagged Kontofux release (`Cargo.toml`). You need Rust
1.95 or newer and `rustup target add wasm32-wasip2`.

```sh
cargo fmt --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo clippy --workspace --target wasm32-wasip2 --locked -- -D warnings
cargo test --workspace --locked
cargo build --workspace --release --target wasm32-wasip2 --locked
cargo deny check
reuse lint
```

CI runs exactly these (`.github/workflows/ci.yml`). The tests never reach a
real service: they replay made-up answers through the test kit's fake host.
To try a plugin against the live service with your own account, use
Kontofux's runner, `kontofux-plugin-dev run … --live`, with a throwaway
state directory (each plugin's README); never test against a live service
with the app.

A plugin change needs a new version in its `manifest.toml` (and
`Cargo.toml`). A new permission (host, link, account type, secret) makes
users approve the update again; keep them to what the plugin needs.

## Releasing a plugin

1. Raise the plugin's version in its `manifest.toml` and `Cargo.toml`, and
   merge the change into `main` through a pull request.
2. Tag the commit on `main`, signed: `git tag -s open-banking-io-v0.1.1 -m
   "open-banking.io 0.1.1"`, and push the tag.
3. The release workflow (`.github/workflows/release.yml`) checks the tag
   against the manifest and that the tagged commit is on `main`, runs CI,
   builds the component without any secret (its summary shows the SHA-256
   of `manifest.toml` and `plugin.wasm`) and waits for the environment
   `plugin-signing`: Actions → the run → "Review deployments" → approve.
   The signing job prints the same checksums before it signs. Its signing job signs the manifest with
   the project's key (trusted comment `kontofux-plugin <id> <version>`) and
   checks the signature with `keys/kontofux-plugins.pub`; the last jobs pack
   and check the bundle, write `SHA256SUMS`, attest the build provenance
   and create a draft release.
4. Check the draft (the bundle, `SHA256SUMS`, the notes), then publish it.

The signing key, the environment and their setup: Kontofux's
[docs/releasing.md](https://github.com/kontofux/kontofux/blob/main/docs/releasing.md#once-setting-up),
"The plugin signing key".

## Licence

The plugins are MIT OR Apache-2.0 (`LICENSES/`); files copied from others
keep their licence (`REUSE.toml`). This repository follows
[REUSE](https://reuse.software).
