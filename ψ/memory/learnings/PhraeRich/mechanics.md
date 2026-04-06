# PhraeRich — Mechanics

## Core Mechanics

### 1. Location-based Collection
- แผนที่แสดงจุดสะสม (Leaflet)
- Geolib ตรวจสอบ distance — ต้องอยู่ใกล้สถานที่จริง
- QR code scan เพื่อยืนยันการเข้าถึง

### 2. QR Code Verification
- react-qr-reader สำหรับ scan
- qrcode-reader สำหรับ decode
- Verify QR → unlock collect

### 3. NFT Collection
- Thirdweb SDK mint NFT
- Firebase เก็บ user data + collection progress
- Inventory แสดง items ที่ได้

### 4. Telefunc RPC
- Server-client communication via Telefunc
- Type-safe remote function calls

## Tech Stack
- Frontend: Vike + React 19 + Tailwind + Flowbite
- Backend: Hono + Firebase + Telefunc
- Maps: Leaflet + Geolib
- Blockchain: Thirdweb SDK
- Auth: LINE LIFF
- Deploy: Cloudflare (Wrangler)
