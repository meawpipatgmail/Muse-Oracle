# SongkranBanBan — Mechanics

## Core Mechanics

### 1. Random-No-Repeat Collection
- สร้างการ์ดได้ 9 ใบ (1 ใบ/สถานที่)
- สุ่ม Background, Character, ทราย, ตุง แยกกัน — **ไม่ซ้ำ**
- ครบ 9 ใบ = collect complete ทุก element
- ป่าแป้ สุ่มแยก (% chance) แต่ใบที่ 9 guarantee ถ้ายังไม่ได้

### 2. AI Image Generation Pipeline
- TensorArt Stages API (multi-image edit)
- Input: 5-6 ภาพ reference → AI รวมเป็นภาพเดียว
- Webhook callback → Supabase Realtime → frontend update
- สร้างทีละ 1 ภาพ → user เลือก "ยืนยัน" / "สร้างใหม่" (max 5 ครั้ง)
- เปลี่ยนรูปหน้าได้ระหว่าง generate

### 3. Backend-Signed NFT Minting
- User กด mint → backend sign message (ECDSA)
- messageHash = keccak256(cardHash, to, metadataURI, nonce, deadline)
- Contract verify signature กับ trustedSigner
- Anti-replay: usedSignatures mapping + per-wallet nonce + deadline expiry
- Image + metadata upload ไป Arweave ก่อน mint

### 4. Gasless Transactions (ERC-2771)
- User ไม่ต้องมี JFIN token
- Relayer จ่าย gas แทน → meta-transaction

## Tech Stack
- Frontend: Vike (SSR/SPA) + Zustand + Tailwind
- Backend: Hono + Supabase (PostgreSQL + Auth + Storage)
- Blockchain: JFIN chain, ERC-721 + ERC-2771
- Deploy: Cloudflare (Workers + Pages)
- AI: TensorArt Stages API
- Storage: Arweave (permanent NFT storage)
