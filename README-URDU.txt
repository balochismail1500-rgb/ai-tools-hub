AI TOOLS HUB — DEPLOY GUIDE

IMPORTANT:
Aapki current website Netlify Drop se publish hui hai. AI backend chalane ke liye Netlify Function deploy hona zaroori hai. Sirf HTML folder ko manual drop karne se function deploy hone ki guarantee nahi; Netlify ko project build/deploy process mein functions directory process karni hoti hai.

Project files:
- index.html (website)
- netlify/functions/ai.mjs (Gemini backend; API key browser mein nahi jati)
- netlify.toml (Netlify configuration)

Environment variable:
GEMINI_API_KEY = aapki Gemini API key

Recommended deploy:
1. GitHub par new repository banayein.
2. Is ZIP ko unzip karein aur tamam files/folders repository ke root mein upload karein. Folder structure bilkul same rakhein.
3. Netlify dashboard > Add new project > Import an existing project > GitHub.
4. Repository select karein. Build command blank rehne dein; Publish directory `.`; Functions directory `netlify/functions`.
5. Deploy karein. Existing environment variable GEMINI_API_KEY ko same Netlify project mein rehne dein.
6. Deploy ke baad website par AI Writer test karein.

Agar Netlify build setup fields alag dikhaye to screenshot bhejein; deploy se pehle verify karein.

SECURITY:
API key ko kabhi index.html ya kisi public file mein paste na karein. Key sirf Netlify Environment Variables mein rahe. Gemini API usage par Google ki quotas/billing limits apply ho sakti hain.

This starter includes eight text tools. Ads and paid checkout are not connected yet; the ad box is only a placeholder. Add ad network code only after approval and add payment provider integration before accepting payments.
