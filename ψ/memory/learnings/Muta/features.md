# Muta — Features

> Smart Contract Library — Dynamic NFT + Trait System (Core Engine)

## Core Features

1. **Muta721** — ERC-721 NFT with dynamic traits, on-chain metadata, ASCII art branding
2. **TraitManager** — equip/unequip/transfer ERC-1155 traits on ERC-721 characters
3. **Multi-type Contracts**:
   - Common20: standard ERC-20 (mintable, burnable, pausable, permit)
   - Common721: standard ERC-721 (mintable, burnable, pausable)
   - base1155: base ERC-1155 template
   - managed1155: managed ERC-1155 with admin controls
   - superchain1155: cross-chain ERC-1155
   - managedSuperchain1155: managed + cross-chain ERC-1155
4. **Minter Library** — 12+ minter contracts for different use cases
5. **Flusher** — token recovery/flush utility
6. **ZK Support** — artifacts-zk, cache-zk directories

## Minter Contracts
- FreeBaseMinter, FreeTraitsMinter_Manual, FreeTraitsMinter_Random
- Poopzter_CreditMinter, Poopzter_PoopMinter, Poopzter_RandomMinter_V2
- PoopzterOgMinter_Random, PoopzterOgMinter_RandomWithPoop
- Booster_Minter, PoopzMarket_Minter_V1
- PoopzterSoneium_Minter, PoopzterSoneium_MinterDemo

## Notes
- เป็น **contract library หลัก** ที่ Poopzter + BarBored + อื่นๆ ใช้ร่วมกัน
- รองรับ ZK proofs
- IMuta721 interface สำหรับ cross-contract interaction
