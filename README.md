# Asterpane plugins

Signed official plugin packages for [Asterpane](https://github.com/sandololab), published so the application can download them without credentials.

Each release `v<version>` holds, for that Asterpane version:

- `asterpane-<version>-plugins.json`, the signed catalog;
- `asterpane-<version>-plugin-<id>.asterplugin`, one signed package per plugin.

## Plugins

Since 0.6.5: Archives, Checksum, Comparison, CSV, EPUB, **Markdown and source code** (Mermaid diagrams, LaTeX formulas, images, links, coloured code), MOBI, Duplicates and similarities, RAW, Remote connections. The full edition of Asterpane already includes them; the core edition installs them from here.

## Installing

In Asterpane, open **F9 → Plugin**:

- **Show official catalog** downloads the catalog of the running version from this repository's release, lists the plugins and installs those you select (Up/Down to move, Space to select, Enter to install).
- **Install from file…** installs a `.asterplugin` downloaded from a release page.

Downloads happen only when you ask. The application accepts HTTPS from GitHub only, checks each package against the size and SHA-256 in the catalog, and verifies the Ed25519 signatures with the public keys built into Asterpane (key id `e9799e4a357e1b71`). A package of another series (for example 0.5 on 0.6) is refused.

The packages are built and signed from the Asterpane sources; this repository contains no source code.
