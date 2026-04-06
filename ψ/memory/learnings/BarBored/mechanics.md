# BarBored — Mechanics

## Core Mechanics

### 1. Free Random Mint
- ตรวจ quota ก่อน mint (hasFreeMintQuota)
- mintCredit system — ใช้ credit ในการ mint
- Random mint → ได้ monster แบบสุ่ม
- Loading state management (minting, monsterLoading)

### 2. ERC-1155 NFT System
- BarBored1155 contract: AccessControl + Pausable
- MINTER_ROLE, PAUSER_ROLE separation
- Custom baseURI for metadata
- name + symbol support

### 3. Airdrop Minter
- AirdropMinter contract: batch airdrop ให้หลาย address
- AIRDROP_ROLE permission
- เรียก IMintableERC1155.mint() ต่อแต่ละ recipient

### 4. Trait/Attribute System
- AttributeEntity, UserDataEntity, nft1155Entity
- Monster มี attributes ที่กำหนดได้

### 5. Booster Mechanics
- CheatCode system — unlock special content
- 2026-Bootster campaign

## Tech Stack
- Frontend: Vike + React + Zustand + Tailwind + Rive + Framer Motion
- Backend: Firebase + Hono
- Blockchain: ERC-1155 + Thirdweb SDK
- Auth: LINE LIFF
- Deploy: Cloudflare
