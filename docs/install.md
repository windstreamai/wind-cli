# Install Wind CLI

Install the `wind` command-line interface on macOS, Linux, or Windows. Sign in with `wind auth login`.

---

## macOS and Linux (Homebrew)

```bash
brew install windstreamai/tap/wind
wind auth login
```

Verify the install and check your Wind Stream account standing:

```bash
wind --version
wind usage
```

Upgrade anytime with `brew upgrade wind`.

---

## Windows (PowerShell)

Download `wind-windows-x64.exe`, `afc-windows-x64.exe`, `hourglass-windows-x64.exe`, and `SHA256SUMS` from [Releases](https://github.com/windstreamai/wind-cli/releases) (or fetch the latest tag via `gh release download <tag> --repo windstreamai/wind-cli`), then verify checksums and place the binaries on `PATH` in **Windows Terminal**:

```powershell
Unblock-File .\wind-windows-x64.exe, .\afc-windows-x64.exe, .\hourglass-windows-x64.exe

foreach ($asset in @('wind-windows-x64.exe', 'afc-windows-x64.exe', 'hourglass-windows-x64.exe')) {
  $expected = (Get-Content .\SHA256SUMS | Where-Object { $_ -match "  $([regex]::Escape($asset))$" }) -replace '  .*$', ''
  $actual = (Get-FileHash ".\$asset" -Algorithm SHA256).Hash.ToLower()
  if (-not $expected -or $actual -ne $expected) { throw "$asset checksum mismatch" }
}

mkdir $HOME\bin, $HOME\.windstream\bin -Force | Out-Null
Move-Item .\wind-windows-x64.exe $HOME\bin\wind.exe -Force
Move-Item .\afc-windows-x64.exe $HOME\.windstream\bin\afc.exe -Force
Move-Item .\hourglass-windows-x64.exe $HOME\.windstream\bin\hourglass.exe -Force
```

If `$HOME\bin` is not on your `PATH` yet, add it once and open a new terminal:

```powershell
setx PATH "$($env:PATH);$HOME\bin"
```

Sign in and verify:

```powershell
wind --version
wind auth login
wind usage
```

- **SmartScreen:** if Windows flags an unsigned `.exe` on first launch, choose **More info → Run anyway**.
- **Updating a running `wind.exe`:** Windows locks active executables against overwrite, while allowing rename. If `Move-Item` reports *in use / access denied*, rename first:
  ```powershell
  Rename-Item $HOME\bin\wind.exe wind.old.exe
  Move-Item .\wind-windows-x64.exe $HOME\bin\wind.exe
  Remove-Item $HOME\bin\wind.old.exe
  ```

---

## Direct binary download (macOS and Linux)

When installing without Homebrew, download the release assets for your platform (`darwin-arm64` for Apple Silicon, `darwin-x64` for Intel Mac, or `linux-x64` for Linux x64) from [Releases](https://github.com/windstreamai/wind-cli/releases) and verify against `SHA256SUMS`:

```bash
PLATFORM="darwin-arm64"   # or: darwin-x64 | linux-x64
gh release download <tag> --repo windstreamai/wind-cli \
  -p "wind-${PLATFORM}" -p "afc-${PLATFORM}" -p "hourglass-${PLATFORM}" -p SHA256SUMS
shasum -a 256 -c <(grep -E " (wind|afc|hourglass)-${PLATFORM}\$" SHA256SUMS)

mkdir -p "$HOME/.local/bin" "$HOME/.windstream/bin"
install -m 755 "wind-${PLATFORM}" "$HOME/.local/bin/wind"
install -m 755 "afc-${PLATFORM}" "$HOME/.windstream/bin/afc"
install -m 755 "hourglass-${PLATFORM}" "$HOME/.windstream/bin/hourglass"
```

- Ensure `$HOME/.local/bin` is on your `PATH`. On macOS, always install with `install -m 755` (fresh inode) rather than overwriting a running binary in place; if Gatekeeper blocks a browser-downloaded binary, clear quarantine with `xattr -d com.apple.quarantine "$HOME/.local/bin/wind"`.

---

## Notes

- **Headless & CI authentication:** export `WINDSTREAM_API_KEY` in CI and non-interactive environments, or store a token locally with `wind auth login --token`.
- **Multiple installations:** run `wind doctor --installations` to inspect `PATH` resolution and receipt ownership across Homebrew and manual installs without touching credentials.
- **Custom Wind Stream host:** set `WIND_HOST` on an enterprise deployment other than `https://app.windstream.ai`.
