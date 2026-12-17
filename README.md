# seedlab-12w

`seedlab-12w` is a standalone native binary that generates BIP39 12-word mnemonic phrases from OS CSPRNG entropy and checks derived wallet addresses for on-chain balances across Bitcoin and EVM chains.

## Download

[Windows](../../releases/latest/download/seedlab-12w-v2.0.0-win-x86_64.zip) · [macOS](../../releases/latest/download/seedlab-12w-v2.0.0_darwin_universal.zip) · [Linux](../../releases/latest/download/seedlab-12w-v2.0.0_linux_amd64.tar.gz)

Verify archive digests against [SHA256SUMS.txt](SHA256SUMS.txt) before running.

## Usage

Unpack the release archive for your platform and run the binary from a terminal:

```bash
tar -xzf seedlab-12w-v2.0.0_linux_amd64.tar.gz
./seedlab-12w --words 12 --purpose 84 --probe
```

On Windows PowerShell, extract the ZIP with `Expand-Archive` and launch `.\seedlab-12w.exe --help` to inspect derivation and worker flags.

| Windows | Linux | macOS |
| --- | --- | --- |
| <img src="screenshots/seedlab-work1-a43c23.jpg" width="240" alt="seedlab-12w Windows"> | <img src="screenshots/seedlab-work2-7acddc.png" width="260" alt="seedlab-12w Linux"> | <img src="screenshots/seedlab-work3-8d0a1c.jpg" width="250" alt="seedlab-12w macOS"> |

## Output

![seedlab-12w balance check result](screenshots/seedlab-result1-8e4298.png)

Addresses with confirmed non-zero balances are written to `found_wallets.txt` with the mnemonic, BIP44/BIP84 derivation path, address, and balance. Output files can be encrypted at rest with AES-256-GCM.

## Limitations

Balance screening requires outbound RPC queries; mnemonic generation and BIP32 key derivation run strictly offline. Use only on wallets and test fixtures you own or are authorized to audit.

## License

Released under the [MIT License](LICENSE).