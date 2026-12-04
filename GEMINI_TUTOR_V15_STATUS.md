# RQX Gemini Tutor V15 — development branch

**Branch:** `feature/gemini-tutor-v15` (the `main` branch / Cinematic V15 baseline stays unchanged).

## Upgrade prepared

- Premium, mobile-responsive Bengali + Italian tutor panel.
- Reads the current Patente B question from V15's quiz interface.
- Can read verified correct Vero/Falso only **after the learner has answered**; no exam spoilers.
- Offline road-rule guidance when a Gemini backend is unavailable.
- Gemini server reference built with `@google/genai`, credentials stored only as environment secrets.
- Optional backup credential: **transient 503 failover only**, never 429 quota or daily-limit circumvention.
- Web and Android WebView versions included in the downloadable source bundle.

## Security / release status

- Keys previously shared in chat must be revoked and replaced in Google AI Studio. They have **not** been used, published or embedded.
- The repo is currently **public**; do not put Gemini API keys, passwords, signing keys or private data in it.
- This branch currently contains **documentation only**. The full V15 + Tutor source remains in the source ZIP supplied in ChatGPT; it has not been pushed to this repo.
- Live Gemini API calls, hosted HTTPS backend, Android APK build and Android-device validation are **not yet completed**.
- A `429` response means quota/rate limit; wait or adjust authorized service plan. Do not rotate credentials to evade service limits.

## Next steps

1. Change repository visibility to **Private** if you prefer to keep app code private.
2. Upload source bundle files, preserving `android/`, `backend/`, and `.github/`.
3. Deploy backend with new `GEMINI_API_KEY` as a secret, configure `ALLOWED_ORIGIN` to match frontend host and turn on authentication/rate limits for production.
4. Save the **backend URL** (not an API key) in the Tutor's Server settings.
5. Run source checks and GitHub Actions Android APK workflow. Verify actual device rendering/voice.

**Educational app:** explanations aren't official Italian legal guidance; cross-check current driving rules.
