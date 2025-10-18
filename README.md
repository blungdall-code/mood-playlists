# MoodPlaylists — Generador de playlists por mood

MVP SaaS para generar playlists de Spotify a partir de un "mood prompt" usando un LLM abierto (Hugging Face / modelos locales) y Workers server-side para proteger secretos. El repositorio está configurado para máxima seguridad en el arranque: el repo es privado y todas las claves se deben almacenar en GitHub Secrets y en Cloudflare/environment secrets — nunca en el código.

Estructura recomendada:
- apps/web — Frontend (Next.js o static SPA)
- apps/api — Cloudflare Workers (proxy LLM, OAuth Spotify server endpoints, payments webhook)
- infra — GitHub Actions workflows
- docs — documentación y guías de seguridad

Qué contiene este commit inicial:
- Scaffold seguro y minimal para arrancar la MVP sin exponer secretos.
- Workflows que requieren que añadas secrets en tu repo para deploy (listados abajo).

Secrets IMPORTANTES (add to GitHub repo Settings → Secrets) BEFORE running workflows:
- HF_API_KEY — Hugging Face API key (if used)
- SPOTIFY_CLIENT_ID
- SPOTIFY_CLIENT_SECRET (if using server-side exchange) or use PKCE
- SPOTIFY_REDIRECT_URI — redirect URL for Spotify app
- NOWPAYMENTS_API_KEY (if using NOWPayments)
- CLOUDFLARE_ACCOUNT_ID
- CLOUDFLARE_API_TOKEN (scoped to Workers deploy only)
- SUPABASE_URL (optional)
- SUPABASE_SERVICE_KEY (store only in server-side secrets)

Security notes:
- Repo is private by default. Enable branch protection on main and require PR reviews.
- Do NOT add any API keys to the code. Use GitHub Secrets and Cloudflare Secrets.
- Tokens for users (Spotify refresh tokens) must be stored encrypted in a secure DB (Supabase or Cloudflare KV) and never returned to the client.

How to proceed after creation:
1. Configure the listed Secrets in repository settings.
2. Create a Spotify Developer App and set the Redirect URI to the Worker or your deployed /api/auth/spotify/callback.
3. Connect Cloudflare account and add CLOUDFLARE_ACCOUNT_ID and CLOUDFLARE_API_TOKEN to GitHub Secrets.
4. Review and deploy via GitHub Actions.

For full install instructions see docs/INSTALL.md