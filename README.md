# Kestrel — Minimalist Crypto Vault

A minimalist dark-mode crypto transaction app built as a single self-contained HTML application (`index.html`), featuring:

- **Biometric Security Flows**: Face ID, Touch ID, and 6-digit passcode lock screen (demo passcode: `123456`), plus biometric signing gates on Send, Swap, and Recovery Phrase reveal.
- **Portfolio Dashboard**: Total wallet balance with multi-currency switching (`USD`, `EUR`, `GBP`, `NGN`), balance privacy blur toggle, interactive SVG area chart (`24H`, `7D`, `1M`, `1Y`, `ALL`), and holdings allocation.
- **Send & Receive with QR Support**: Built-in ISO/IEC 18004 QR code generator (Byte mode, ECC Level M, Versions 1–8) producing live EIP-681 / BIP-21 / Solana payment URIs with PNG download, plus a simulated QR scanner viewfinder.
- **Transaction History & Swap**: Filterable, searchable ledger with CSV export, slide-over Transaction Receipt drawer, and instant asset swap modal.

> **Simulation Notice**: All balances, blockchain confirmations, gas fees, recovery phrase words, and biometric enclave checks are simulated client-side for demonstration purposes. Do not enter real private keys or seed phrases.
