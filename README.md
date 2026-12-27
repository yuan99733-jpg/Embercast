# Embercast — Manual UPI Story Unlock, CMS, Bulk Audio & AI Voice Studio

This upgraded build of Embercast preserves your original design, stories, covers, and audio player while removing Razorpay, Supabase, fake demo accounts/statistics, mandatory login/registration, and the coin wallet.

## Key Features
- **Manual UPI Payments (`8092859536@ybl`)**: UPI intent launch, UTR submission with duplicate protection, server-side payment approval/rejection, unique story-specific access codes, and code revocation.
- **WhatsApp Click-to-Chat (`+91 8092859536`)**: Support, payment, pending-payment, and approval access-code links (plus optional Meta WhatsApp Cloud API / webhook).
- **Protected Admin Dashboard**: Real server-backed overview, story & chapter CRUD, cover upload, bulk audio upload with HTTP Range streaming, payment & access-code management, and AI Voice Studio.

## Quick Start
1. Copy `.env.example` to `.env` and set strong `ADMIN_PASSWORD` and `SESSION_SECRET`.
2. Install dependencies: `npm install`
3. Build frontend: `npm run build`
4. Start API + static server: `npm run server` (runs on `http://localhost:4000`)
