UPDATED TELEGRAM BOT + MINI APP (PHONE DISPLAY FIX)
===================================================

WHY THE PHONE NUMBER WAS NOT SHOWING:
1. API Protocol Mismatch:
   The PHP website on InfinityFree sent GET requests with "X-Bot-Contact-Secret",
   but bot.py only expected JSON POST with initData. Any lookup request from PHP
   was rejected with HTTP 400, causing public.php to crash with a 502 error.
2. InfinityFree Hosting Restrictions:
   InfinityFree free hosting blocks outbound PHP cURL requests and presents an
   interstitial cookie wall (Aes.js). Server-to-server calls between InfinityFree
   and Render could not complete reliably.
3. Volatile Database on Render:
   bot.py previously stored contacts in /tmp, which gets wiped whenever Render
   spins down or restarts.
4. CORS & Frontend Integration:
   miniapp_phone_share.html was never connected to the Mini App storefront.
   When users opened the Mini App, the frontend never queried the bot directly.

WHAT HAS BEEN FIXED:
1. bot.py (in c:\Users\bilos\Desktop\botcode\bot.py):
   - Added support for both server-to-server GET/POST (with X-Bot-Contact-Secret)
     AND client-side POST (with Telegram WebApp initData).
   - Added full CORS headers (Allow-Origin: *, Allow-Headers, Allow-Methods) so the
     Mini App in the Telegram browser can query /api/contact directly.
   - Fixed SQLite database persistence to store in the app directory rather than
     volatile /tmp (with fallback).
   - Added automatic background sync in got_contact so when the user shares their
     phone number, bot.py immediately pushes it to the PHP website's bot-contact.php.
2. PHP Backend (in c:\Users\bilos\Desktop\10\api\ and botcode\10\api\):
   - common.php: api_bot_contact_phone no longer crashes with 502/503. It gracefully
     handles cURL errors and SSL, and caches verified phone numbers into store.json.
   - public.php: Added ?action=sync_phone to let the Mini App sync verified phone
     numbers, and improved ?action=me to use locally stored contacts first.
   - submit.php: Resilient phone verification that checks local store, bot API,
     and order submission phone.
3. Mini App Frontend (in c:\Users\bilos\Desktop\10\js\app.js, app.js, index.html):
   - loadTelegramProfile() now uses a dual-layer strategy:
     First it tries the PHP backend; if the phone is not returned (due to InfinityFree
     restrictions), it immediately fetches directly from the Render bot's /api/contact
     using Telegram.WebApp.initData.
   - Verified phone is displayed in the Profile tab and Checkout form, and synced to
     the website store so order submission succeeds without errors.
   - Updated ticket search to properly read span/input elements.
   - Bumped cache-busting version so Telegram WebApp immediately loads the new code.

DEPLOYMENT INSTRUCTIONS:
------------------------
Step 1: Deploy to Render (Bot)
   - Replace bot.py in your GitHub repository connected to Render with:
     c:\Users\bilos\Desktop\botcode\bot.py
   - Deploy / trigger manual deploy on Render.

Step 2: Deploy to InfinityFree (Website)
   - Upload the updated files from c:\Users\bilos\Desktop\10 into your InfinityFree
     htdocs/ folder (especially api/, js/app.js, app.js, and index.html).
   - Make sure api/config.php contains:
     'contact_api_url' => 'https://getachew-bot-gq41.onrender.com'
     'contact_sync_secret' => '8e410f1508df1e4cad8493b57b7a24ca'

Step 3: Test
   - In Telegram, open the bot and send /start.
   - Select your language, tap "Share Phone Number", and confirm.
   - Tap "🚗 Getachew Fikadu app" to open the Mini App.
   - The phone number will now display on the Profile tab and in the Checkout form!
