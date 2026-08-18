I want to build a Telegram bot in Python using Pyrogram that converts Terabox 
share links into direct streaming and download links using a third-party API.

TECH STACK:
- Language: Python 3.11+
- Telegram library: Pyrogram (with TgCrypto for speed)
- Web framework: FastAPI (for the Mini App web player and health check endpoint)
- Database: MongoDB (using motor for async access)
- Deployment target: Koyeb (Docker-based, long-running container, polling mode — NOT webhook)
- Terabox conversion: via an external REST API (I will provide the API endpoint 
  and key separately) that takes a Terabox link and returns direct stream/download URLs

PROJECT STRUCTURE:
Create a clean, modular project with separate files for each concern:
- main.py — entry point, starts both the Pyrogram client (polling) and FastAPI server together (using asyncio)
- config.py — loads all settings from environment variables (BOT_TOKEN, API_ID, 
  API_HASH, MONGO_URI, TERABOX_API_URL, TERABOX_API_KEY, LOG_CHANNEL_ID, 
  ADMIN_IDS, FORCE_SUB_CHANNELS, OWNER_ID, PORT)
- database/ — MongoDB models and functions (users collection, premium collection, 
  banned users, settings)
- handlers/ — separate files:
  - start.py (/start command, force-subscribe check, welcome message)
  - terabox.py (detects terabox links in messages, calls API, replies with 
    inline buttons for Stream and Download, and a "Watch in Mini App" button)
  - force_sub.py (checks if user joined required channel(s) before allowing use, 
    handles ChatJoinRequestHandler for request-to-join channels with auto-approve)
  - broadcast.py (/broadcast command for admins, loops through all users in DB, 
    sends message, handles FloodWait, reports success/fail count)
  - admin.py (/admin panel with stats: total users, premium users, banned users; 
    /addpremium, /removepremium, /ban, /unban commands)
  - premium.py (checks premium status and expiry, restricts non-premium users 
    if needed, e.g. daily limit for free users vs unlimited for premium)
  - logs.py (helper function to send logs to LOG_CHANNEL_ID: new user joined, 
    link converted, errors)
- webapp/ — FastAPI routes and a simple HTML/JS page (using Telegram WebApp SDK) 
  that acts as a Mini App video player, receiving the stream link via query 
  parameter and playing it with an HTML5 <video> tag
- utils/ — helper functions (link regex detection for terabox domains, API 
  request wrapper with error handling and timeout, pagination helpers for admin 
  broadcast)
- Dockerfile — for Koyeb deployment, running main.py
- requirements.txt
- .env.example — sample environment variables
- README.md — setup and deployment instructions for Koyeb

FEATURES TO IMPLEMENT:
1. Terabox link detection and conversion via external API, reply with stream 
   link, download link, and file info (name, size) if available
2. Force Subscribe — user must join specified channel(s) before using the bot, 
   with a "Join Channel" + "I've Joined" button flow
3. Request to Join support — auto-approve join requests for private channels 
   used in force-sub, and log the user to DB
4. Broadcast — admin-only, async loop with rate-limit handling (FloodWait), 
   shows progress and final report
5. Premium system — MongoDB field for premium status + expiry date, 
   auto-expire check, different rate limits for free vs premium users
6. Log Channel — logs every new user, every conversion, and errors to a 
   private Telegram channel
7. Admin commands — stats, ban/unban, add/remove premium, broadcast
8. Mini App — a simple, mobile-friendly HTML5 video player served via FastAPI, 
   opened as a Telegram WebApp button from the bot, using Telegram WebApp JS SDK
9. User management — track all users in MongoDB with fields: user_id, username, 
   join_date, is_banned, is_premium, premium_expiry, last_active

IMPORTANT REQUIREMENTS:
- Use polling mode (not webhook), since Koyeb supports long-running containers
- All handlers should be async and non-blocking
- Include proper error handling and logging throughout (try/except with 
  meaningful log messages)
- Add comments explaining each function
- Make config fully environment-variable driven (no hardcoded secrets)
- Include a docker-compose.yml for local testing (bot + won't need local mongo 
  if using MongoDB Atlas)

Please generate this project step by step, starting with the folder structure 
and config.py, then main.py, then each handler file one at a time so I can 
review and test incrementally.
