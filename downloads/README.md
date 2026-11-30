# Downloads

Cross-compiled Piper binaries (CGO disabled). Pick the file that matches your OS and CPU.

| File | Platform |
|------|----------|
| `piper-darwin-arm64` | macOS Apple Silicon |
| `piper-darwin-amd64` | macOS Intel |
| `piper-linux-amd64` | Linux x86_64 |
| `piper-linux-arm64` | Linux ARM64 |
| `piper-windows-amd64.exe` | Windows x86_64 |
| `piper-windows-arm64.exe` | Windows ARM64 |
| `piper-playground-darwin-arm64.zip` (and the other five platforms) | Playground plus `bin/piper` for that platform |
| `SHA256SUMS` | Checksums for every file above |

## Run without a global install

```bash
chmod +x ./piper-linux-amd64   # macOS/Linux
./piper-linux-amd64 version
./piper-linux-amd64 doctor
```

```powershell
.\piper-windows-amd64.exe version
.\piper-windows-amd64.exe doctor
```

Putting the binary on your PATH is optional. Rename it to `piper` / `piper.exe` if you want a shorter command in that folder.

## Playground

`piper-playground-<os>-<arch>.zip` is the `lite` playground plus that platform's Piper binary at `bin/piper` (`bin/piper.exe` on Windows). Unzip it, then once from the playground root:

```bash
chmod +x seed.sh reset-target.sh
# macOS if Gatekeeper quarantines the binary:
xattr -d com.apple.quarantine bin/piper
chmod +x bin/piper   # Linux/macOS if Permission denied
```

Then `docker compose up -d`, and from `runs/<direction>` use `../../bin/piper`.
