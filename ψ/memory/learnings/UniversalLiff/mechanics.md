# UniversalLiff — Mechanics

## Core Mechanics

### 1. LINE LIFF + Account Abstraction
- LINE login → LIFF SDK → get LINE user profile
- Account Kit (Alchemy) → create smart wallet (Account Abstraction)
- User ได้ wallet โดยไม่ต้องจัดการ keys

### 2. Telefunc Server-Client RPC
- Type-safe function calls จาก client → server
- ลด boilerplate ของ API routes

### 3. Data Layer
- Firebase: primary data store
- TanStack Query: caching + refetching
- Viem: blockchain reads

## Tech Stack
- Frontend: Vike + React + Tailwind + Flowbite
- Auth: LINE LIFF + Account Kit (Alchemy)
- Backend: Hono + Firebase + Telefunc
- Blockchain: Viem + Account Kit
- Deploy: Cloudflare (Wrangler)
