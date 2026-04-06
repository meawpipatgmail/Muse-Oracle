# CatVote — Mechanics

## Core Mechanics

### 1. AI Image Generation Pipeline
- ใช้ Together AI SDK
- Model: black-forest-labs/FLUX.1-kontext-pro
- Input: รูปสัตว์เลี้ยง → Prompt engineering → Output: รูปที่มี background ใหม่
- Prompt preserves exact subject + pose, replaces background
- Professional studio photography style, 8k resolution, cinematic bokeh

### 2. Task-based Architecture
- แยก tasks เป็น modules (generateLivingRoomBackground.ts)
- Service layer (imageGenerator) + Model definitions (imageModels)
- Configurable input/output paths

## Tech Stack
- Runtime: Node.js + TypeScript (ts-node)
- AI: Together AI (FLUX.1-kontext-pro)
- Architecture: Task → Service → Model pattern
