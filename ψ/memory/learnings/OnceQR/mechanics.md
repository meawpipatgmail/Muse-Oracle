# OnceQR — Mechanics

## Core Mechanics

### 1. Batch-Based QR Distribution
- Admin สร้าง batch → generate QR codes
- แต่ละ QR code = 1 NFT claim opportunity
- Pending batch → approval → active
- Track claim status per code

### 2. Wallet-Based Auth + Supabase RLS
- Supabase auth with wallet address in user_metadata
- RLS policies ใช้ auth.uid() + wallet_address
- JWT contains wallet_address for policy checks

### 3. NFT Metadata Pipeline
- CreateBatch → generate metadata → upload to Arweave
- Merkle tree for verification
- Backend signature verification (ECDSA)
- BatchManager contract: _verifyBackendSignature with replay protection

### 4. Admin Role System
- Role-based access (admin-roles page)
- Different permission levels for dashboard features

### 5. Service Architecture
- batch-creation.ts: batch lifecycle
- nft-metadata.ts: metadata generation
- pending-batch.ts: approval workflow
- wallet-login.ts: auth flow
- web3/: blockchain interactions

## Tech Stack
- Frontend: Vike + React 19 + Framer Motion
- Backend: Hono + Supabase (PostgreSQL + Auth + RLS)
- Blockchain: Hardhat + Ethers.js + Thirdweb
- Storage: Arweave (Turbo SDK + Arbundles)
- Auth: LINE LIFF + Supabase wallet auth
- Deploy: Cloudflare (Wrangler)
- Crypto: Merkle trees, ECDSA signatures, JOSE
