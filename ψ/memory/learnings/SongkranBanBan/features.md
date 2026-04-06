# SongkranBanBan — Features

> การ์ดปี๋ใหม่เมือง — การ์ดอวยพรสงกรานต์สไตล์แพร่

## Core Features

1. **AI Card Generation** — upload หน้า user → TensorArt Stages API รวมกับ character template + background + ทราย + ตุง + ป่าแป้ → ภาพการ์ดสไตล์อนิเมะ
2. **9 Sacred Places Collection** — สะสมการ์ดจาก 9 สถานที่วัฒนธรรมแพร่ (วัดพระธาตุช่อแฮ, กาดกองเก่า, คุ้มเจ้าหลวง, etc.)
3. **LINE Login (LIFF)** — sign in ผ่าน LINE LIFF App
4. **NFT Minting** — mint การ์ดเป็น ERC-721 NFT บน JFIN chain
5. **Social Sharing** — แชร์ไป Facebook, Instagram, X
6. **Collection Page** — แสดงการ์ดทั้งหมด + progress N/9
7. **Staff Dashboard** — admin panel สำหรับจัดการ
8. **คำอวยพร** — preset 9 แบบจากผู้ว่าราชการจังหวัดแพร่
9. **Gender Selection** — เลือกเพศก่อนสร้างการ์ด → ใช้ character set ตามเพศ

## Secondary Features

- Gasless minting (ERC-2771 meta-transactions)
- Arweave permanent storage สำหรับ NFT metadata
- Supabase Realtime สำหรับ AI image preview
- Webhook-based AI generation (ไม่ poll)
- Privacy: ลบรูปหน้า user หลัง confirm
