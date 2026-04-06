# Poopzter — Mechanics

## Core Mechanics

### 1. Dynamic Trait System (Muta721 + TraitManager)
- Muta721: ERC-721 character ที่รับ ERC-1155 traits ได้
- TraitManager: จัดการ equip/unequip/transfer traits
- Traits เป็น ERC-1155 — 1 trait type = 1 token ID
- On-chain metadata generation (Base64 encoded)
- Character appearance เปลี่ยนตาม equipped traits

### 2. Multi-Minter Architecture
- FreeBaseMinter: mint base character ฟรี
- FreeTraitsMinter_Manual: เลือก trait ที่จะ mint
- FreeTraitsMinter_Random: random trait minting
- Poopzter_CreditMinter: ใช้ credit ในการ mint
- Poopzter_PoopMinter: ใช้ $POOP token ในการ mint
- Poopzter_RandomMinter_V2: improved random mint
- PoopzterOgMinter_Random: OG holder special mint
- PoopzterOgMinter_RandomWithPoop: OG + POOP combo
- Booster_Minter: booster pack minting
- PoopzMarket_Minter_V1: marketplace minting

### 3. $POOP Token Economy
- ERC-20 + ERC20Bridgeable (ERC-7802) → Superchain cross-chain
- SuperchainTokenBridge integration
- ใช้ mint traits, ซื้อ items, reward

### 4. Superchain Cross-Chain
- superchain1155 + managedSuperchain1155: cross-chain NFT
- ERC-7802: standard cross-chain token interface
- Deploy บน multiple chains (Base, Soneium, etc.)

### 5. Airdrop + Distribution
- AirdropMinter: batch airdrop ERC-1155
- Disperse: batch ERC-20 transfers
- KOL airdrop campaigns
- Snapshot-based eligibility

### 6. Reward Treasury
- On-chain reward pool
- Distribution mechanics

## Tech Stack
- Frontend: Vike + React + Zustand + Tailwind
- Backend: Hono + Telefunc
- Blockchain: Hardhat, Solidity 0.8.22, OpenZeppelin, ERC-721/1155/20/2771/7802
- Chain: Base (Superchain) + Soneium
- Auth: LINE LIFF + Thirdweb
- Deploy: Cloudflare
