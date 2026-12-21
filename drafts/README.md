# AICrea Legal Pack — Internal Review Notes

**Public policy pages updated:** 21 December 2026  
**Operator model:** Individual developer/operator. AICrea is not represented as an incorporated company. Do not add a company name, registration number or corporate address.

## Verified product and technical facts

- Product: AICrea — AI Clipping Studio; Android application ID `com.aiutility.app`.
- Users authenticate with Google through Supabase Auth.
- Original source videos used for AI analysis/transcription remain on the Android device; the Cloud Projects upload API rejects `source_video`.
- Extracted audio, transcripts, timestamps, prompts and structured visual observations may be sent to AICrea's backend and selected AI providers.
- Groq is configured for Whisper transcription and may provide text-model/fallback processing. DeepSeek is the primary AI text and clip-selection provider when configured.
- Generated MP4 clips and exports may be stored in private Cloudflare R2 project storage until the user deletes the project or account.
- Temporary queued-transcription audio is stored in a private R2 prefix with a 10-day expiry. The active scheduled cleanup function now checks expired R2 temporary objects every minute.
- Temporary preview clips are stored in Supabase Storage for approximately 10 minutes and checked by the same scheduled cleanup process every minute.
- Completed/failed AI queue records are scheduled for deletion after 30 days.
- Supabase is used for authentication, database, Edge Functions, queues and temporary preview storage.
- Other providers include Google/Google Play/YouTube, Meta/Instagram, TikTok, Firebase Cloud Messaging, Cloudflare R2, and Resend and/or Brevo for configured email delivery.
- Account deletion removes the AICrea account, cloud project files and associated records; local phone files and Google Play records are not deleted. The deletion function attempts to revoke certain Google and Meta tokens; users may also revoke third-party access in provider settings.
- AICrea supports connected/publishing actions where enabled and authorised by the user; do not state that the app never publishes directly.

## Operator and contact

- Public operator description: **individual developer/operator**.
- Public contact channel already used in the app: `support@mexbui.online`.
- Do not invent a legal name, residential address or company registration number.
- The operator has not provided a public legal name or residence/place-of-business/service address. Nigeria Data Protection Act 2023 section 27 requires a controller's identity, residence or place of business, and communication means to be disclosed where the Act applies. Do not claim the privacy notice is fully complete until the individual operator supplies a public name and a service address they are willing to publish. A service address need not be a company address; do not publish a private home address without the operator's explicit decision.
- The operator has not provided a separate copyright-agent address. Do not claim a U.S. DMCA agent designation.
- Do not claim that AICrea has registered a U.S. DMCA designated agent or qualifies for DMCA safe-harbour protection. The public Copyright Policy provides a general rights-report contact only.

## Publication and legal-review notes

The public pages are drafted to reflect the current app and backend configuration. They are not a legal opinion and cannot guarantee compliance in every country. A qualified lawyer should review applicable Nigerian data-protection, copyright, consumer and international-transfer requirements before the operator relies on the documents as final legal advice.

Do not add factual claims about AI-provider model training, exact processing regions, log retention or backup deletion unless provider terms and production configuration verify them.
