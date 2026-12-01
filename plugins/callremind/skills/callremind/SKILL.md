---
description: Guide to using CallRemind from Claude Code — make automated AI voice calls in English or Malay, schedule reminders, preview voices, and manage agents, leads, and notifications.
---

# CallRemind

CallRemind is automated AI voice call reminders (Malaysia, RM2 free credit on signup). Once
this plugin's MCP server (`https://mcp.callremind.my/mcp`) is connected, Claude Code can act
on your CallRemind account after you sign in.

## Quick start
- Ask Claude: *"Call my customer at +60123456789 and remind them about their appointment tomorrow."*
- Ask Claude: *"Schedule a reminder call for this Thursday 10am."*
- Ask Claude: *"Send a quick one-way reminder to +60123456789 in Malay using ms_elena."*
- Ask Claude: *"Play me a sample of ms_yati."*

## Voices
Use `listNotificationVoices` to see them and `previewVoiceSample` to hear a cached
sample in the voice's own language ("Hey! How are you? I'm good, thanks.").
`suggestVoice({ text })` detects the reminder's language and returns a recommended
voice plus a provider list; pass no voice to `sendNotificationCall` and it will
pick the best local voice automatically. `previewNotificationVoice` synthesizes
arbitrary text.

- **Kecil (Malay, local)** — `ms_yati`, `ms_nicole`, `ms_firdaus`, `ms_michael`
- **Kucing (Malay, local)** — `ms_elena`, `ms_eda`, `ms_gita`, `ms_seri`, `ms_omar`,
  `ms_danial`, `ms_arif`, `ms_gary`, plus `_expression` variants (e.g. `ms_elena_expression`)
- **Kokoro (English)** — `af_heart`, `am_adam`, `bf_emma`, ...
- **Kitten (multilingual)** — `kt_<lang>_<voice>` (English, German, Russian, Hindi, Spanish, French, Italian, Portuguese, Japanese, Korean, Dutch, Danish, Swedish, Finnish, Turkish, Swahili)
- **Tiny Voca Arabic (MSA)** — `ar_a000`, `ar_am6`, `ar_nf2`, `ar_nm2`, `ar_sf1`, `ar_sm3`, `ar_pf4`, `ar_pm2`
- **Piper (Indonesian)** — `id_ID-news_tts-medium`
- **Edge** — 300+ locales (network, rate-limited; not the default)

Default to Malay (`ms_*`) for Malaysian numbers. For other languages use the worker voice for that language (`kt_de_…`, `ar_nf2`), not an English voice. If no natural voice exists for a language, CallRemind falls back to eSpeak (correct pronunciation, robotic) rather than reading it in English.

## What you can do
- **One-way reminder call** — phone + message + **voice** (required). Call `suggestVoice({ text })` to get the best voice for the language, or `listNotificationVoices({})` to browse; fallback for non-MCP callers is Kokoro `af_heart`. The portal's "instant" and "quick" call are the same one-way action — not two different MCP tools.
- **Schedule** — plan a reminder call for a future time and cancel it with `deleteScheduledCall` if plans change.
- **Voices** — when asked "what voices can I use?", `listNotificationVoices({})` returns every option with code, language, description and `sample_url`; `detectLanguage({text})` identifies the language of pasted text; `suggestVoice({text})` narrows it to voices for that language; `previewVoiceSample`/`previewNotificationVoice` play a clip.
- **Agents** — list/create/update AI agents and their voices.
- **Leads** — add/list contacts/leads.
- **Webhooks** — configure call events → your endpoint.
- **CEMAS** — emergency/notification callback destination + WhatsApp.
- **Reports & logs** — call analytics and history.

## Notes
- Sign in with your CallRemind account (email OTP, GitHub, or Google). A new account gets RM2 free credit.
- Messages are auto-checked for inappropriate language before they are spoken.
- Malay, Arabic and multilingual voices run locally on CallRemind's servers; Edge is network-based and rate-limited, so it is not the default.
- Every action also maps to a REST API at `https://api.callremind.my/v1`.
