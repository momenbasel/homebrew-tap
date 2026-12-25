# Homebrew packages for macOS

Use the full package names below to select this tap. PureMac's desktop app and command-line tool have independent release versions.

```bash
brew tap momenbasel/tap
```

| Package | What it installs | Install command |
| --- | --- | --- |
| [PureMac](Casks/puremac.rb) | Desktop cleaner for macOS 13 or later | `brew install --cask momenbasel/tap/puremac` |
| [PureMac CLI](Formula/puremac-cli.rb) | The `puremac` command for macOS 11 or later | `brew install --formula momenbasel/tap/puremac-cli` |
| [ConsoleMini](Casks/consolemini.rb) | Console launcher for macOS 11 or later, with separate Apple Silicon and Intel ZIPs | `brew install --cask momenbasel/tap/consolemini` |
| [malware-check](Formula/malware-check.rb) | The `malware-check` command with Python 3.12 and YARA dependencies | `brew install --formula momenbasel/tap/malware-check` |

If Homebrew requests [trust](https://docs.brew.sh/Manpage), review the linked definition first. You can approve just one package with `brew trust --cask momenbasel/tap/puremac` or `brew trust --formula momenbasel/tap/puremac-cli`. Substitute your chosen package name.

## Inspect and verify

Use `info` to inspect the definition and `fetch` to download the package and print its SHA-256 without installing it.

```bash
brew info --cask momenbasel/tap/consolemini
brew fetch --cask momenbasel/tap/consolemini
brew info --formula momenbasel/tap/puremac-cli
brew fetch --formula momenbasel/tap/puremac-cli
```

Match the exact filename and version before comparing checksums.

- [ConsoleMini](https://github.com/momenbasel/ConsoleMini/releases) uses `-arm64-mac.zip` for Apple Silicon and `-mac.zip` for Intel.
- [PureMac](https://github.com/momenbasel/PureMac/releases) uses the ZIP attached to a `v…` tag. The CLI uses the tarball attached to a `cli-v…` tag.
- [malware-check](https://github.com/momenbasel/malware-check/releases) uses the GitHub source archive for the tag. Its separately uploaded Python source distribution has a different checksum.

## Check for updates

```bash
brew update
brew livecheck --cask momenbasel/tap/puremac
brew livecheck --formula momenbasel/tap/puremac-cli
```

To apply an available upgrade, use `brew upgrade --cask momenbasel/tap/puremac` or `brew upgrade --formula momenbasel/tap/puremac-cli`. Replace the package name for ConsoleMini or malware-check.
