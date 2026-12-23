# Flatpak extensions

Kontofux's Flatpak has the extension point
`io.github.kontofux.Kontofux.Plugin` at `/app/plugins`: each extension is
mounted at `/app/plugins/<Name>/`, and Kontofux reads the signed bundles
directly in it, checked like any other (Kontofux's docs/plugins.md,
"Flatpak extensions"). An extension compiles nothing: it installs a
published bundle, checked by its SHA-256.

`io.github.kontofux.Kontofux.Plugin.OpenBankingIo.json` installs the
open-banking.io plugin's release asset. Before building it, enter the
release's URL and the SHA-256 from its `SHA256SUMS` (and check the
attestation: `gh attestation verify <bundle> --repo kontofux/kontofux-plugins`).
Build it into the repository users get Kontofux from, with the app's
branch:

    flatpak-builder --default-branch=stable --repo=<repo> <build-dir> \
        flatpak/io.github.kontofux.Kontofux.Plugin.OpenBankingIo.json

Publishing extensions is not automated yet: Kontofux's Flatpak repository
(kontofux/kontofux.github.io) signs only the app so far. Until it does,
users install the bundle from the release with Install from File.
