# Muta — Mechanics

## Core Mechanics

### 1. Dynamic Trait System (Muta721 + TraitManager)
- Muta721 implements IERC721Receiver + IERC1155Receiver → รับ tokens ได้
- TraitManager: AccessControl + Pausable
- Equip: transfer ERC-1155 trait → Muta721 token (escrow)
- Unequip: return ERC-1155 trait → user wallet
- On-chain SVG/Base64 metadata generation
- ERC721Enumerable สำหรับ iterate tokens

### 2. Role-based Access Control Pattern
- DEFAULT_ADMIN_ROLE: contract owner
- MINTER_ROLE: authorized minters
- PAUSER_ROLE: emergency pause
- แยก role ชัดเจน → multi-minter architecture

### 3. Multi-Minter Pattern
- แต่ละ minter = separate contract with MINTER_ROLE
- เพิ่ม/ลบ minter ได้โดยไม่ต้องแก้ core contract
- แต่ละ minter มี business logic ต่างกัน (free, paid, random, credit, etc.)

### 4. Superchain Cross-Chain (ERC-7802)
- superchain1155: cross-chain mint/burn via SuperchainTokenBridge
- managedSuperchain1155: เพิ่ม admin controls
- Compatible กับ OP Stack Superchain

### 5. Contract Composition Pattern
- IMuta721 interface → loose coupling
- base1155 → managed1155 → managedSuperchain1155 (inheritance chain)
- Minters reference core contracts via interface

## Tech Stack
- Solidity 0.8.20-0.8.22
- OpenZeppelin Contracts v5
- Hardhat + TypeScript
- ZK tooling support
