# The project's plugin signing key

`kontofux-plugins.pub` here is the public half of the key the release
workflow signs every plugin with (`.github/workflows/release.yml`). It is
the key Kontofux has built in (`PROJECT_PUBLIC_KEY`): Kontofux trusts
plugins signed with it without asking. The workflow checks each signature
with this file before it packs a bundle.

Its fingerprint, the SHA-256 of the key's 42 bytes as Kontofux shows it
under Preferences → Plugins:

    sed -n 2p keys/kontofux-plugins.pub | base64 -d | sha256sum

The secret key is never in this repository: it lives only as the secret
`PLUGIN_SIGNING_KEY` (with `PLUGIN_SIGNING_PASSWORD`) of the environment
`plugin-signing`, and offline with the maintainer (Kontofux's
docs/releasing.md, "The plugin signing key").
