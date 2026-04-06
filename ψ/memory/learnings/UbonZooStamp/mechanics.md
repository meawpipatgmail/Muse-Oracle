# UbonZooStamp — Mechanics

## Core Mechanics

### 1. Stamp Collection Loop
- เดินสำรวจสวนสัตว์ → scan QR ที่แต่ละจุด → ได้ stamp
- Map แสดง progress จุดที่ scan แล้ว/ยังไม่ scan
- สะสมครบตามเป้า → แลกรางวัล

### 2. Batch Minting (ERC-1155)
- base1155: base NFT contract
- batchMinter1155: mint หลายตัวพร้อมกัน
- 1 stamp type = 1 token ID

### 3. Survey Integration
- seed-survey-response: pre-populated survey data
- surveys-uploader: upload survey results
- เก็บ feedback จากผู้เข้าร่วม

### 4. Telegram Bot
- Bot สำหรับ interact กับ user
- แจ้งเตือน + ข้อมูลกิจกรรม

## Tech Stack
- Frontend: Vike + React + Tailwind + Flowbite
- Backend: Firebase + Hono + Telefunc
- Blockchain: Hardhat (base1155, batchMinter1155) + Thirdweb
- Auth: LINE LIFF
- Bot: Telegram
- Deploy: Cloudflare
