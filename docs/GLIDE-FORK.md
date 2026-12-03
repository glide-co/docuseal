# Glide Sign fork (glide-co/docuseal)

Public Glide-branded fork of [DocuSeal](https://github.com/docusealco/docuseal),
pinned to upstream release tag **3.4.1** (`50e7ff77b78971eca82ba9a11a44288bfea9e021`).
Branch: `glide/main`. Product name: **Glide Sign**.

## License

This fork is distributed under the **GNU Affero General Public License v3**
(see [LICENSE](../LICENSE)) plus the upstream additional terms in
[LICENSE_ADDITIONAL_TERMS](../LICENSE_ADDITIONAL_TERMS), quoted here in full:

> Additional Terms
>
> In accordance with Section 7(b) of the GNU Affero General Public License,
> a covered work must retain the original DocuSeal attribution in interactive
> user interfaces.

There is no separate NOTICE file upstream; the copyright/attribution
obligations are the AGPLv3 text plus the 7(b) term above.

## Attribution kept (7b)

The original "Powered by DocuSeal" attribution is **pinned as a literal** and
is not affected by the `PRODUCT_NAME` rebrand:

- Signing UI: `app/views/shared/_powered_by.html.erb` renders
  `Powered by DocuSeal - <open_source_documents_software>` with a link to
  `https://www.docuseal.com/<page>`, exactly as upstream. It appears on every
  submit/start form state (show, completed, expired, declined, archived,
  delegated, awaiting), the QR share page (`templates_share_link_qr/_branding`),
  the landing page (with the documents-signed counter) and the send-email
  success page.
- Vue signing completion screen: `app/javascript/submission_form/completed.vue`
  keeps its hardcoded `Powered by DocuSeal` line (untouched).
- Emails: `app/views/shared/_email_attribution.html.erb` keeps the
  `Sent using Glide Sign ...` line **and** adds a second line
  `Powered by DocuSeal - open source documents software` linking to
  `https://www.docuseal.com/open`. Rendered by the mailer layout, so it ships
  in every email.
- Footer (new `app/views/shared/_glide_footer.html.erb`): admin/app pages show
  `Glide Sign · Powered by DocuSeal · Source code`; signing pages (which
  already show the attribution partial) show `Glide Sign · Source code`.

## AGPL section 13 (source offer)

Every HTML page served to users includes the footer link **"Source code"** to
`https://github.com/glide-co/docuseal` (override with `SOURCE_CODE_URL`).
The footer is rendered by all three layouts (`application`, `form`, `plain`),
the landing page links the fork's repo/releases, and signed PDFs stamp
`Creator: Glide Sign (https://github.com/glide-co/docuseal)`.

## What Glide changed

Branding is config/env/assets/CSS-override first; upstream code edits are
one-liners where theming hooks did not exist:

- `lib/docuseal.rb`: `PRODUCT_NAME` env-driven, default `Glide Sign` (page
  titles, emails, MFA issuer, PWA manifest, invitations); new `SOURCE_CODE_URL`
  defaulting to this repo; `GITHUB_URL` repointed at this repo (star button,
  settings nav, landing links).
- `app/views/shared/_logo.html.erb`: official Glide icon mark
  (`glide-mono/apps/web/public/glide-icon.svg`), same partial interface.
- `public/favicon.svg|.ico|-16x16|-32x32|-96x96.png`, `apple-touch-icon*.png`,
  `apple-icon-180x180.png`: official Glide assets; `public/logo.svg`: official
  Glide brand lockup. `public/preview.png` (og:image) intentionally unchanged.
- `public/glide.css` (new) + one `<link>` in `layouts/_head_tags`: Glide
  palette (cream `#f4efe3`, ink `#182720`, deep-green `#1d4a38`, mint
  `#9fc4ae`) via daisyUI v3 variable overrides, Glide radii, Archivo webfont
  from `public/fonts/` (OFL 1.1, `public/fonts/OFL.txt`). Upstream
  `tailwind.config.js` and compiled packs untouched.
- Titles/meta: `_title`, `_html_title`, `_head_tags`, `_meta` use
  `Docuseal.product_name`; PWA manifest + `theme-color` use Glide cream.
- Dashboard tour card: `welcome_to_docuseal` replaced with the existing
  `welcome_to_product_name` i18n key so it reads "Welcome to Glide Sign".
- Landing page: product name, fork releases/repo links.
- Upsell removed: settings "Upgrade" console button
  (`shared/_navbar_buttons`) and the `/upgrade` anchor in the bulk-send notice
  (`elements/emails_textarea.js`, now plain text). The `/upgrade` and `/manage`
  routes still redirect to the DocuSeal console for accounts that use it.
- Star badge: hardcoded upstream `19k` count replaced with `Star`.
- Mailer: default sender `Glide Sign <sign@glide.co>`, overridable with
  `MAILER_FROM` (per-account SMTP and `SMTP_FROM` still win at delivery).

## Deploy env

| Var | Default | Purpose |
| --- | ------- | ------- |
| `PRODUCT_NAME` | `Glide Sign` | Product name in titles/emails |
| `SOURCE_CODE_URL` | `https://github.com/glide-co/docuseal` | Footer source link (s13) |
| `GITHUB_URL` | `https://github.com/glide-co/docuseal` | Star button / settings / landing links |
| `PRODUCT_EMAIL_URL` | `https://www.docuseal.com` | Base of the `Sent using Glide Sign` email link; set to `https://sign.glide.co` in prod |
| `MAILER_FROM` | `Glide Sign <sign@glide.co>` | Default email sender |
| `SMTP_ADDRESS/PORT/...` | — | SMTP delivery (upstream behavior) |

## Rebasing on a new upstream release

```bash
git fetch upstream               # upstream = https://github.com/docusealco/docuseal
git checkout glide/main
git rebase <new-tag>             # e.g. git rebase 3.4.2
# resolve conflicts (Glide edits are small and commented with "Glide fork:"),
# then update the pinned tag at the top of this file and rebuild the image.
```

Image tags: `ghcr.io/glide-co/docuseal:<upstream-tag>-glide.N`
(N increments per fork-side rebuild).

## Build

```bash
docker build -t ghcr.io/glide-co/docuseal:3.4.1-glide.1 .
docker push ghcr.io/glide-co/docuseal:3.4.1-glide.1
```
