# QuantumCheck Pro — Post-Quantum Crypto Risk, Migration & PQC Engine

**QuantumCheck Pro** is a zero-trust, client-side Post-Quantum Cryptography (PQC) auditing, migration, and simulation platform for Bitcoin and Ethereum assets.

## Core Capabilities
1. **Multi-Chain Quantum Risk Scanner (`BTC` & `ETH`):**
   - Inspects Bitcoin addresses (`P2PKH`, `P2SH`, `SegWit v0`, `Taproot v1`) via `mempool.space` REST APIs to detect exposed public keys from address reuse or Taproot key-path spends.
   - Inspects Ethereum addresses via keyless JSON-RPC (`PublicNode`) to detect exposed ECDSA public keys (`nonce > 0`) vs. Smart Contracts / Account Abstraction (`ERC-4337`).
2. **Enterprise Batch Portfolio Auditor & Printable Reports:**
   - Audits up to 15 BTC/ETH addresses simultaneously, aggregates total BTC/ETH at risk, and exports printable HTML/PDF Security Audit Certificates.
3. **Active Defense: BIP-174 PSBT Migration Engine:**
   - Fetches live UTXOs and recommended fee rates to construct spec-compliant **BIP-174 Base64 / `.psbt`** unsigned sweep transactions ready for Sparrow, Ledger, and Trezor hardware wallets.
4. **Post-Quantum Signer Lab (`Lamport-SHA256`):**
   - Browser-native quantum-resistant Lamport-Diffie One-Time Signature (LD-OTS) key generation, signing, and tamper-evident verification powered by `WebCrypto SHA-256`.
5. **ZK-STARK PQC Aggregation Simulator:**
   - Models blockspace bloat across `FALCON-512`, `ML-DSA (FIPS 204)`, and `SPHINCS+ (FIPS 205)` vs. off-chain ZK-STARK proof batching.

## Zero-Cost Deployment (Cloudflare Pages)
1. Push this repository to GitHub.
2. Log in to [Cloudflare Pages](https://pages.cloudflare.com/) and click **Create a project -> Connect to Git**.
3. Select the repository, leave the build command empty, and set the output directory to `/`.
4. Click **Save and Deploy** — your app will be live globally on a free `*.pages.dev` URL (and ready for a custom domain).
