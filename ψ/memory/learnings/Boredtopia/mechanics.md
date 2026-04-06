# Boredtopia — Mechanics

## Core Mechanics

### 1. Web3Auth Social Login
- Web3Auth modal → social login (Google, etc.) → auto-create EVM wallet
- Wagmi connector integration
- Wallet services plugin

### 2. Multi-LIFF Architecture
- liff-react-login: authentication flow
- liff-react-boredtopia: main app
- liff-react: base template
- แยก LIFF app ตาม use case

### 3. Referral System
- Dedicated ref app (react-boredtopia-ref)
- Track referral chains

### 4. Game Backend (Multi-service)
- NestJS API (my-nest-app-2)
- Firebase Functions (functions-boredtopia, functions-boredtopia-ref)
- Project B API (separate game logic)

## Tech Stack
- Frontend: React + Vite + Tailwind + Framer Motion
- Auth: Web3Auth (social → wallet)
- Wallet: Wagmi + Viem
- Backend: Firebase Functions + NestJS
- LINE: LIFF SDK
- Deploy: Firebase Hosting
