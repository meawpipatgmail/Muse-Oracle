# NFTGamerThailand — Mechanics

## Core Mechanics

### 1. Web3Auth Authentication
- Web3Auth modal → social login → auto EVM wallet
- Default EVM adapter + Ethereum provider
- AuthContext manages login state globally

### 2. Protected Route System
- Protected component wraps authenticated-only pages
- Redirect to login if not authenticated

### 3. Context-based State Management
- AuthContext: login/logout state
- NavbarContext: navigation state
- PopupBoxContext: modal display state

## Tech Stack
- Frontend: React + Vite + Tailwind
- Auth: Web3Auth (social → wallet)
- Backend: Firebase
- Animation: Framer Motion
- Deploy: Firebase Hosting
