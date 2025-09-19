# BitVault Collateralized NFT Platform

**Bitcoin-backed NFT ecosystem** enabling creators to mint assets with BTC collateral while earning yield through decentralized staking pools. Built on **Stacks Layer 2**, BitVault ensures that every NFT is underpinned by real collateral and designed with institutional-grade safeguards.

---

## 🌐 System Overview

BitVault introduces **collateralized NFTs (cNFTs)**, requiring each asset to be backed by Bitcoin collateral at a minimum **150% ratio**. This ensures **real-world value**, while also enabling:

* **NFT Minting with Collateralization** — Each NFT is minted against BTC collateral locked in the protocol.
* **Staking & Yield** — NFT holders can stake their NFTs to earn protocol yield.
* **Fractional Ownership** — Democratizes access by enabling transfer of fractional shares of NFTs.
* **Marketplace Trading** — NFTs can be listed, bought, and sold with protocol fee capture.
* **Automated Security** — Safe arithmetic, URI validation, and recipient validation baked into core logic.

The protocol enforces **robust error handling**, **overflow protection**, and **institutional-grade collateral ratios** for resilience against market volatility.

---

## ⚙️ Contract Architecture

### **Core Components**

1. **Token Registry (`tokens` map)**
   Stores NFT ownership, metadata, collateral requirements, staking status, and fractional share allocation.

2. **Marketplace (`token-listings` map)**
   Handles active sales with pricing, seller info, and listing management.

3. **Fractional Ownership (`fractional-ownership` map)**
   Tracks share distribution among multiple owners.

4. **Staking & Rewards (`staking-rewards` map)**
   Manages staking lifecycle, accumulated yield, and distribution.

### **Protocol Parameters**

* `min-collateral-ratio` → Default: **150%**
* `protocol-fee` → Default: **2.5%** (basis points)
* `yield-rate` → Default: **5% annualized** (basis points)

---

## 🔄 Data Flow

### **Minting Flow**

1. User calls `mint-nft` with `uri` + `collateral`.
2. Protocol checks collateral sufficiency against `min-collateral-ratio`.
3. Collateral is transferred into the contract.
4. NFT entry created in `tokens` registry.

### **Marketplace Flow**

1. Owner calls `list-nft` with `price`.
2. Listing stored in `token-listings`.
3. Buyer calls `purchase-nft`.

   * Price and protocol fee transferred.
   * Ownership updated in `tokens`.
   * Listing deactivated.

### **Staking Flow**

1. Owner calls `stake-nft`.
2. Token flagged as staked, timestamp recorded.
3. Rewards accrue each block at `yield-rate`.
4. On `unstake-nft`, rewards claimed + token unstaked.

### **Fractional Flow**

1. Owner allocates shares via `transfer-shares`.
2. Updates `fractional-ownership` mapping for both sender and recipient.

---

## 📜 Error Handling

BitVault employs a **comprehensive error code system** for clarity and safety:

* `u100` → Owner-only action
* `u102` → Insufficient balance
* `u106` → Insufficient collateral
* `u107` → Already staked
* `u112` → Arithmetic overflow

…and more, ensuring robust developer and user feedback.

---

## 🚀 Deployment & Usage

1. Deploy the Clarity contract to Stacks testnet or mainnet.
2. Interact using **Clarity CLI**, **Stacks.js**, or integrated dApps.
3. Key entrypoints:

   * `mint-nft (uri collateral)` → Mint new cNFT
   * `transfer-nft (token-id recipient)` → Transfer ownership
   * `list-nft (token-id price)` → List NFT for sale
   * `purchase-nft (token-id)` → Buy NFT
   * `stake-nft (token-id)` / `unstake-nft (token-id)` → Staking lifecycle
   * `transfer-shares (token-id recipient share-amount)` → Transfer fractional ownership

---

## 🛡️ Security Considerations

* **Collateralization**: Every NFT requires **150% BTC collateral** by default.
* **Overflow Protection**: All math uses safe wrappers.
* **Recipient Validation**: Contracts cannot receive NFTs or shares, preventing black-hole transfers.
* **Error Codes**: Comprehensive system ensures predictable contract responses.

---

## 📈 Roadmap

* Cross-chain collateral verification with BTC anchoring.
* Advanced fractional governance & DAO modules.
* Layered staking pools with variable yield strategies.
