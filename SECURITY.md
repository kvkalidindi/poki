# Security policy

Poki controls a real iPhone and sends screen contents to your configured model service. Report anything that could expose that access or those contents.

## Report a vulnerability

Report it through [GitHub private vulnerability reporting](https://github.com/JosssphZhou/poki/security/advisories/new). Do not open a public issue.

Include the affected commit, the steps to reproduce, and the impact. Remove passcodes, tokens, and private screen contents from what you send.

## Supported versions

Security fixes go to the latest commit on `main`.

## What Poki protects, and what it does not

These points come from a source review of commit `ad04b16` in December 2026. They describe how the code behaves; read them before you decide where to run Poki.

### Approvals

- Payments and deletions are recognised by the words on the control. The lists cover English, Chinese, Japanese, Korean, Spanish, Turkish, German and French. A control labelled in another language, or drawn with no readable text, may not be recognised as a payment or a deletion.
- Wallet is held by its bundle identifier, whatever the language.
- Text on the screen and on web pages reaches the model. A page or message can try to steer a task, so keep approvals on for apps where a wrong step costs money or data.

### Connections on your local network

- **Computer to phone over Wi-Fi is not encrypted.** Poki Setup's `poki-mcp` and the phone prove their keys to each other when they connect, but the requests and answers that follow (screenshots and screen text included) are sent in the clear, and the connection is not tied to that proof. Use the USB cable, or Wi-Fi you control. Do not use this path on shared or public Wi-Fi.
- **Pairing by QR code sends the pairing record in the clear** over the local network. The record is now served once only. Pair on a network you trust, or use the cable.
- **Poki CLI and the voice bridge use plain HTTP** and listen on every interface by default. Their tokens and the files Poki CLI shares (Desktop and Downloads unless you choose otherwise) cross the network unencrypted. Pass `--host` with one address, and run them only on a network you trust.
- **The relay is not end-to-end encrypted.** See [deploy/cf-relay/PRIVACY.md](deploy/cf-relay/PRIVACY.md).

### On the phone

- Keys and tokens are kept in the Keychain for this device only. The list of computers allowed to connect is kept in the app's preferences, not the Keychain.
- Poki's browser refuses addresses on this iPhone and its local network by name. A public name that resolves to a private address is not caught.
- Plain HTTP is allowed to the local network, to `100.64.0.0/10` and to `*.ts.net`, for model servers reached through Tailscale. `100.64.0.0/10` is also used by some carriers, so prefer a `*.ts.net` name or HTTPS for a custom model server.

### On the computer

- `run_code` runs model-written JavaScript in a `node:vm` context with no file, network or process access handed to it. Node does not treat `vm` as a security boundary.
- Apple Account sign-in from Windows, Linux and recent macOS uses a community anisette server for the device identity. The server does not receive the Apple Account or its password.
- The BlueBubbles gateway sends its password as a URL parameter, as the BlueBubbles API requires, over HTTPS or loopback only.

### Builds and releases

- **This fork updates only from `kvkalidindi/poki`.** Builds from this repository do not read the original project's release catalog or its GitHub releases, and the proxy-module links point at this repository. The updater offers Beta releases only, so a build finds no update until this repository publishes one.
- This fork has no signed catalog: its releases are checked against the `SHA256SUMS` file in the same GitHub release, so their integrity rests on this repository's GitHub account. In the original project, release catalogs are signed (Ed25519) and every asset is checked against its SHA-256.
- A build made before this change, and any Poki Setup downloaded from the original project, still updates from the original project.
- The install instructions in the READMEs, guides and install skill point at this repository. Until it publishes a Beta release and a Poki Setup release of its own, those instructions have nothing to download; build from source in the meantime. The version badges and the Poki MCP `v0.1.1` download in `docs/poki-mcp.md` still link to the original project's releases.
- Test builds from pull requests are not covered by that signature. Install them only from authors you trust.
- Maintainers: keep signing and release secrets in protected environments, and pin third-party actions to commit SHAs. The workflows in this repository reference actions by tag.
