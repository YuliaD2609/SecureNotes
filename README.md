# SecureNotes

**SecureNotes** is a decentralized Ethereum application (dApp) that combines client-side end-to-end encrypted (E2EE) one-time messaging with an on-chain digital greeting card shop.

Built with **Solidity**, **Hardhat**, **Ethers.js v6**, and **TweetNaCl**, the project demonstrates asymmetric wallet-based encryption (`x25519-xsalsa20-poly1305`), role-based smart contract access control, and safe native ETH payment handling with automatic change refunds.

---

## Key Features

- **On-Chain Public Key Registry**: Users publish their MetaMask encryption public key (`eth_getEncryptionPublicKey`) to the smart contract, allowing any sender to encrypt messages for them without sharing private keys.
- **Client-Side End-to-End Encryption**: Notes are encrypted entirely in the browser using **TweetNaCl** (`x25519-xsalsa20-poly1305`) with an ephemeral keypair and a 24-byte random nonce before being hex-encoded and stored on-chain.
- **One-Time Read Enforcement & Deletion**:
  - Recipients decrypt notes locally via MetaMask (`eth_decrypt`) and mark them as read on-chain (`readEncryptedNote`), locking subsequent read calls in the contract and hiding the content in the UI.
  - Recipients can permanently clear stored ciphertext from contract state (`deleteNote`).
- **ETH-Powered Icon Shop**:
  - Contract owner manages a catalog of digital greeting cards (`HappyBirthday`, `Congratulations`, `MerryChristmas`, `Graduation`) with configurable pricing and availability.
  - Buyers send cards to any valid Ethereum address; the contract forwards the exact price to the owner, refunds any excess ETH to the buyer, and records received cards per recipient.

---

## Architecture and Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Smart Contract** | Solidity (`^0.8.13`, compiled with `0.8.19`) | On-chain note storage, key registry, access control, and card shop payments |
| **Toolchain** | Hardhat `^2.19.0` + `@nomicfoundation/hardhat-toolbox` `^4.0.0` | Compilation, local EVM node, deployment, and catalog seeding |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript | Lightweight client UI with zero build step |
| **Web3 Client** | Ethers.js `6.7.0` (UMD) | Wallet connection, contract calls, ETH formatting, and hex encoding |
| **Cryptography** | TweetNaCl `1.0.3` + `tweetnacl-util` `0.15.1` | Off-chain asymmetric authenticated encryption compatible with MetaMask |
| **Wallet Provider** | MetaMask (`window.ethereum`) | Transaction signing, `eth_getEncryptionPublicKey`, and `eth_decrypt` |

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- **MetaMask** browser extension installed and unlocked

### Installation & Local Deployment

1. **Install dependencies**

   ```bash
   npm install
   ```

2. **Start a local Hardhat blockchain node** (keep this terminal running)

   ```bash
   npx hardhat node
   ```

3. **Deploy the smart contract** (in a new terminal)

   ```bash
   npx hardhat run scripts/deploy.js --network localhost
   ```

   This deploys `SecureNotes` to the local network and automatically writes the contract address to `frontend/src/contract-address.json`.

4. **Seed the Icon Shop catalog**

   ```bash
   npx hardhat run scripts/seed.js --network localhost
   ```

   Populates the contract with the 4 default greeting cards (`HappyBirthday` at 2 ETH, `Congratulations` at 5 ETH, `MerryChristmas` at 2 ETH, and `Graduation` at 1 ETH).

5. **Serve the frontend over HTTP**

   ```bash
   npx http-server ./frontend
   ```

   > **Note:** Opening `index.html` via `file://` will prevent MetaMask from injecting `window.ethereum`. Always serve the `frontend` directory via a local HTTP server.

6. **Open the application**

   Navigate to [http://127.0.0.1:8080](http://127.0.0.1:8080) in your browser.

### MetaMask Setup

1. Ensure MetaMask is connected to **Localhost 8545** (Chain ID `31337`, RPC URL `http://127.0.0.1:8545`).
2. Import one or more private keys printed by `npx hardhat node` into MetaMask to test sending notes and purchasing cards between accounts with test ETH.

---

## Usage Workflow

1. **Connect Wallet**: Click **Connect Wallet** in the header to authorize MetaMask.
2. **Enable Secure Notes**: If your address has not registered an encryption key yet, click **Enable Secure Notes** to retrieve your MetaMask public encryption key and store it on-chain.
3. **Send an Encrypted Note**: Enter a registered recipient's `0x...` address and message. The browser encrypts the message locally and submits only the ciphertext on-chain.
4. **Read & Delete Notes**: Under **My Notes**, click **Decrypt & Read** to decrypt via MetaMask and mark the note as read on-chain, or **Delete** to erase the stored ciphertext.
5. **Buy & Send Greeting Cards**: Select a card in the **Icon Shop**, enter the recipient address, and confirm the ETH transaction. Received cards appear under **My Cards**.

---

## Smart Contract Overview

Key functions exposed by [`contracts/SecureNotes.sol`](contracts/SecureNotes.sol):

- **Messaging and Keys**
  - `registerPublicKey(string _publicKey)` — Registers the caller's encryption public key.
  - `sendEncryptedNote(address _recipient, string _encryptedContent)` — Stores an encrypted note and emits `NoteSent`.
  - `readEncryptedNote(uint256 _id)` — Verifies `msg.sender == recipient`, `!isDeleted`, and `!isRead`; sets `isRead = true` and emits `NoteRead`.
  - `deleteNote(uint256 _id)` — Recipient-only; marks `isDeleted = true`, clears `encryptedContent`, and emits `NoteDeleted`.
  - `getNote(uint256 _id)` — Returns the `Note` struct.
- **Icon Shop**
  - `addIcon(IconType _type, uint256 _price)` / `updateIconPrice(...)` / `setIconAvailability(...)` — Restricted to `onlyOwner`.
  - `buyAndSendIcon(uint256 _id, address _recipient)` — `payable`; validates availability and payment, transfers `icon.price` to `owner`, refunds any surplus to `msg.sender`, and records the card under `receivedIcons[_recipient]`.
  - `getIcon(uint256 _id)` / `getMyReceivedIcons()` — View functions for catalog items and caller's received cards.
  - `receive()` — Explicitly reverts unsolicited direct ETH transfers.

---

## Security & Design Considerations

Engineering trade-offs and architectural boundaries to note when evaluating this codebase:

- **Public Ledger Immutability**: While `deleteNote` clears `encryptedContent` from current contract storage and `readEncryptedNote` prevents subsequent contract reads, the original ciphertext remains visible in historical transaction calldata on the blockchain. Encryption ensures only the holder of the recipient's private key can read it.
- **MetaMask Encryption API Dependency**: Off-chain encryption/decryption relies on MetaMask's `eth_getEncryptionPublicKey` and `eth_decrypt` RPC methods. Production cross-wallet deployments should plan for EIP-standard or application-managed keypairs if wallet-agnostic support is required.
- **On-Chain Note Indexing**: The frontend currently iterates from `0` to `noteCount` via `getNote(i)`. For high-volume production environments, indexing `NoteSent` events off-chain (e.g., via The Graph or a backend indexer) or maintaining per-recipient ID arrays is recommended to reduce RPC overhead.