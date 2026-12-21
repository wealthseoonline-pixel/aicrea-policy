# AICrea legal website source

This repository contains the public legal pages for **AICrea — AI Clipping Studio**. AICrea is operated by an individual developer; these pages do not describe AICrea as an incorporated company.

## Intended public URLs

After the static site is deployed to Cloudflare Pages and the custom domain is attached:

- Home: https://aicrea.site/
- Privacy: https://aicrea.site/privacy.html
- Terms: https://aicrea.site/terms.html
- Copyright: https://aicrea.site/copyright.html
- Upload Policy: https://aicrea.site/upload-policy.html
- AI Processing: https://aicrea.site/ai-processing.html
- Data Retention: https://aicrea.site/data-retention.html
- Refunds: https://aicrea.site/refund.html
- Account Deletion: https://aicrea.site/delete-account.html
- Contact: https://aicrea.site/contact.html

**Deployment status:** source pages are committed to `main`; the custom-domain production deployment is not confirmed. Do not treat the URLs above as live until Cloudflare Pages shows a successful production deployment and the custom domain is active.

## Cloudflare Pages deployment

1. Create or open the `aicrea-policy` Pages project in the existing Cloudflare account.
2. Use Direct Upload and upload the contents of the site root (the folder containing `index.html` and `styles.css`).
3. Wait for a successful production deployment and open the generated `pages.dev` URL.
4. Test the home page and each policy path.
5. In the Pages project, open **Custom domains** and attach `aicrea.site`. Follow only the DNS instructions Cloudflare displays. Do not delete unrelated DNS or email records.
6. Confirm `https://aicrea.site/` and all policy paths load over HTTPS before publishing the Android release.

## Source and accuracy

The pages are written to reflect the current Android app and Supabase backend configuration as inspected on 21 December 2026. The internal `drafts/README.md` records the technical assumptions and limitations. These documents are not a legal opinion; the individual operator should obtain legal review for the countries where AICrea is offered.

The Android app opens these pages inside its Legal & Support screen and links to the Terms, Copyright Policy and Upload Policy from the one-time account-level copyright confirmation.
