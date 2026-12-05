# Website validation

## Audivoya 0.3.0 guide captures (December 5, 2026)

Replaced the guide screenshots (`extension-panel`, `extension-settings`, `extension-setup`, `extension-sync`, `extension-sync-controls`) with captures of the Audivoya 0.3.0 release build, so the guide shows the Google AI Studio key link, the new key-state text and the 3.0 s default picture delay. Panel and settings image sizes are now 480×510 and 448×510 and the `<img>` dimensions match. The two figcaptions for the panel and settings images read the captured version from `capture.json` instead of `site.extensionVersion`, because the site still claims 0.2.16 as live. `google-key-docs.png` is unchanged (captured October 3, 2026).

Extension reference: `origin/release/0.3.0` at `e6112ea`, clean extension worktree, `dist/chromium` built from that commit (manifest version 0.3.0; no source file newer than the build). Capture provenance (`capture.json`): extension 0.3.0, Chromium 159.0.8154.6, real installed extension action popup cropped to its visible viewport and the real sync viewer opened with Start with sync window, Audio monitor mode on an owned generated page, no API key and no provider request. Under the machine capture lock. All five images were reviewed: no key, account name or third-party content; source host 127.0.0.1; status Ready; Controls collapsed in `extension-sync` and expanded in `extension-sync-controls`. The stats line in `extension-sync-controls` (capture rate, "Display falling behind target") reflects the capture machine rendering a software-drawn demo page; it is not a performance claim.

`scripts/verify-live.mjs` now scrolls through each page in steps before waiting for lazy images. Before, it jumped to the footer, so lazy images far above never loaded and the check timed out at 320 px on the guide (the same race reproduced on the pre-#24 build, so it was pre-existing and layout-dependent). The assertion itself is unchanged.

Local checks: `npm run check` verifies 19 public files (build, link, CSP, claim and secret checks, Prettier, agents check) and `npm run test:e2e` passes 10 of 10 desktop and mobile cases. `capture-preview` PNGs of the guide and home pages were reviewed. `verify-live.mjs` with the scroll fix runs after the deploy (results in a PR comment).

The images show setup and the viewer in Audio monitor only: they prove nothing about translation, quality or latency. Version and availability claims stay at 0.2.16 until the 0.3.0 listings are verified.

## Audivoya 0.3.0 privacy and guide sync (December 5, 2026)

Phase A sync with the Audivoya 0.3.0 release candidate, before store submission. Privacy page: new **Dubbed voice** section (Gemini imitates the original speaker's voice by default, no voice choice yet, no audio, voice sample or voice profile saved, link to the Google Gemini API terms); closing the sync window ends only the delayed view while capture, transmission to Google and charges continue; the paragraph on data stored by website hostname (per-site sync-window preferences, caption position, locally saved diagnostics); exports as WebVTT, SRT or Markdown with Download. "Last updated" moved to December 5, 2026 and the sections were renumbered. Guide (setup, controls, sync, troubleshooting) and home (caption export): model `gemini-4-live-translate`, sync delay default 3 seconds with a 0 to 10 second range, the **Get a Gemini API key in Google AI Studio** link, the new status labels (Connecting…, Dubbing, Monitoring, Reconnecting…, Stopped) and the renamed caption export. Version-specific behavior is labeled "Version 0.3.0 and later"; the language catalog `src/languages.json` now matches the extension (model and `verifiedOn` December 4, 2026; same 78 languages).

Extension reference: privacy text from `origin/develop` at `cdf5b92` (#64, with #62 `4c73bd6`; `apps/extension/privacy.html` is unchanged since that commit); release notes `docs/release/RELEASE-0.3.0.md` and `docs/release/chrome-store/languages.json` from `origin/release/0.3.0` at `8c2e92f`. The previous live baseline is the 0.2.16 text this site was written for.

Captures: NOT updated in this PR. The popup and sync window changed, and captures follow in a separate PR from the final 0.3.0 release build. Until then the guide images still show 0.2.16. Store listing check: NOT RUN (Phase A makes no availability claim). `site.config.mjs` is untouched.

Local checks: `npm run check` verifies 19 public files (build, link, CSP, claim and secret checks, Prettier, agents check) and `npm run test:e2e` passes 10 of 10 desktop and mobile cases. `capture-preview` PNGs of the privacy, guide and home pages were reviewed (no clipping, overflow or missing images).

Version and availability claims stay at 0.2.16 until the 0.3.0 listings are verified. This change must be live before the extension `release/0.3.0` PR merges (store submission). It proves neither translation quality nor latency; the release makes no latency or quality claim.

## Tooling and action pin refresh (December 5, 2026)

No public page content changed. Tooling updates: `@playwright/test` 1.63.0 to 1.65.1 and `prettier` 3.9.9 to 3.10.1 (Prettier reformatted no files), and the GitHub Actions pins `actions/setup-node` v4 to v7.0.0, `actions/configure-pages` v5 to v6.0.0 and `actions/upload-pages-artifact` v4 to v5.0.0, each pinned to the verified tag commit SHA. Extension reference: Playwright 1.65.1 and Prettier 3.10.1 match the extension's matching dependency batch; the extension's Playwright pin still reads 1.64.0 on `develop` until that batch merges.

Local `npm ci`, `npm run check` (19 public files; build, link/CSP/secret checks, Prettier, agents check), `npm audit --audit-level=high` (0 vulnerabilities), `npm test` and `npm run test:e2e` (10 desktop/mobile cases) pass. Capture smoke: NOT RUN (no extension build at hand).

This does not prove the updated actions behave identically in the Pages workflow; the `verify` job and the first deploy do.

## Microsoft Edge Add-ons launch (October 12, 2026)

Verified the publisher's Microsoft Edge Add-ons URL resolves to the canonical `microsoftedge.microsoft.com/addons` listing for **Audivoya - AI Dubbing & Captions** (`ijcfkaioapolmcgmkhgaadhchiakhkeb`), returns HTTP 200, and is publicly available for desktop Edge. Home, setup guide, install section, FAQ, support copy, social sharing card and search metadata now identify version 0.2.16 as available for both desktop Chrome and Microsoft Edge and link directly to both verified listings.

Store pending state is now 0 (both desktop stores live). Local build/link/CSP/secret checks verify 19 public files and all desktop/mobile browser test cases pass.

## Audivoya 0.2.16 guide refresh (October 7, 2026)

Updated the guide, home page, FAQ, support and privacy copy for 0.2.16: the two Start choices (**Start dubbing** and **Start with sync window**, replacing the settings checkbox), the single Google audio-sharing/fees line with a Privacy & data link, and the **Stop automatically after** options from 5 minutes to 8 hours or Never (default 60 minutes). Never is described with its cost: capture and audio sent to Google continue, and Google API fees may accrue, until Stop, tab close or leaving the website.

Recaptured the setup, panel and settings images from the packaged 0.2.16 action popup in a disposable Chromium profile, and added two images of the real sync window (picture, and Controls expanded) opened by clicking Start with sync window in Audio monitor. The source is a generated canvas page labelled as a demo clip; no key, provider request, third-party site, private content or user profile was used, so the images show no translated captions and no translation performance. The home sync illustration is replaced by the real window image. The capture helper now serves this owned demo page and drives the real Start with sync window button.

Local build/link/CSP/secret checks verify 19 public files and all ten desktop/mobile browser cases pass. These checks do not prove store availability: publish this change only after Audivoya 0.2.16 is live in the Chrome Web Store, because the pages state that version is available.

## Chrome Web Store launch (October 6, 2026)

Verified the publisher's Chrome Web Store URL resolves to the canonical `chromewebstore.google.com` listing for **Audivoya - AI Dubbing & Captions**, returns HTTP 200, and includes an **Add to Chrome** action. Home, setup guide, install section, FAQ, support copy and search metadata now identify version 0.2.15 as available for desktop Chrome and link directly to the listing. Edge remains marked pending until its own Add-ons publication is verified; the site does not imply that the Chrome listing is the Edge store listing. The store settings contain only the verified Chrome URL.

The existing store-state browser assertion now expects one pending listing (Edge) instead of two. No new test was added. The Chrome item ID in the public URL is `epkhkijhmdajkhaedfdncdoaafdhnhlk`. No extension package, provider policy, key flow or privacy handling changed. Website install links remain independently verified per store.

## Audivoya 0.2.15 release guide (October 4, 2026)

Updated the guide for Fullscreen / Exit fullscreen, external native fullscreen state such as F11, restoration of normal/maximized mode, picture fitting above expanded Controls, and bounded audio catch-up. Skipped translated speech and seek-handshake waiting are disclosed without claiming lower provider latency or guaranteed completeness. The versioned privacy/config copy now targets 0.2.15. Public install links remain pending store approval.

Refreshed the setup/panel/settings screenshots from the actual packaged 0.2.15 action popup in a disposable Chromium profile on owned localhost content. No key, provider request, private content or user profile was used. The existing capture helper records the real date and crops to the visible native popup viewport to avoid compositor repetition beyond that viewport. Captions identify the crop and setup-only evidence; image dimensions match the captures. Google's separately attributed public documentation image is unchanged.

Local build/link/CSP/secret checks verify 17 public files; all ten desktop/mobile browser cases pass. Formatting is normalized in this validation record after the initial check exposed a pre-existing formatting discrepancy. GitHub Pages deployment follows protected PR verification and merge. These website checks do not prove translation performance, store acceptance or capture startup stability.

## Collapsed sync controls and source playback (October 4, 2026, candidate 0.2.14)

The guide describes a collapsed-by-default Controls panel, local play/pause, ten-second skips, playback speeds, volumes and mute. Playback commands affect the current source player immediately; seeking refills the delayed view. The guide preserves the source-tab fallback for inaccessible/custom/embedded players and blocked Play, as well as experimental synchronization limits. No website tracker, remote asset, dependency or credential flow changed. Local build/link/CSP/secret-pattern checks and ten desktop/mobile browser checks pass; public deployment follows protected-branch CI.

## Sync recovery controls (October 4, 2026, extension candidate 0.2.13)

The guide now describes original/dubbed audio sliders and mute in the sync viewer, retaining picture/original audio during temporary translation reconnects, and closing a viewer when its session ends. Source-tab playback controls and experimental synchronization limits remain explicit. Local build/link/CSP/secret-pattern checks and all ten desktop/mobile E2E cases pass. Public deployment follows the protected PR merge.

## Same-website sessions (October 4, 2026, extension candidate 0.2.12)

Updated the guide, homepage and privacy copy to describe default-on continuation through videos, full navigation, SPA route changes and reloads in the selected tab on the exact same origin. Another origin/subdomain, closing that tab, Stop or the original session time limit ends capture. Navigation origin checks are local; full URLs are not persisted or uploaded. Existing settings screenshots are labeled as earlier candidates rather than presenting them as captures of the new control. No capture, provider request or credential input occurs on this website. Local build, link/CSP/secret-pattern checks and formatting pass across 17 public files; all ten desktop/mobile E2E cases pass. Public deployment and exact live checks follow the protected PR merge.

## Local credential disclosure update (October 4, 2026)

Updated guide/home/privacy source for automatic browser-profile encryption in the 0.2.11 candidate, with explicit same-profile key limitations and the earlier 0.2.10 session-only behavior. No installer/password prompt is described. Existing screenshots are labeled as earlier candidate captures. Local build, link/anchor/CSP/secret-pattern checks, formatting and all ten desktop/mobile browser cases pass. Website source remains undeployed; older validation below records earlier deployments. No provider request or credential input occurs on this site.

## Microsoft Edge setup guidance

Added Edge-specific instructions to the installation guide: use the verified Edge Add-ons listing when public, show the extension in Edge's toolbar, grant the optional displayed Google API origin for dubbing and use Audio monitor without a provider key. The guide explains browser-session key deletion on restart/reload and where to manage/remove the extension. Existing privacy, provider-charge and delayed-viewing disclosures are unchanged. No public install link is enabled solely from a draft or successful API submission.

## Full translation language catalog (extension candidate 0.2.10)

On October 3, 2026, replaced three-language product claims with all 78 named targets documented for Gemini Live Translation. The reviewed model-specific snapshot matches the extension, including the Norwegian alias. Home, feature copy, guide, FAQ, support and metadata use the complete catalog. An accessible expandable list displays all names and links to Google's source. The text distinguishes provider-documented coverage from all-language listening validation. Existing owned screenshots remain setup examples with Vietnamese selected.

Local checks verify 17 public files, formatting, security/link/CSP guardrails. Ten desktop/mobile browser cases pass, including the full list, setup copy and expanded-list layout. Dependency audit reports zero known vulnerabilities. No new provider call, user credential, executable dependency, analytics or CSP relaxation is introduced. Public install links remain unavailable until a listing is verified; protected Pages deployment follows the reviewed merge.

## Audivoya rebrand

On October 3, 2026, the publisher selected **Audivoya - AI Dubbing & Captions**. The site uses Audivoya as its compact wordmark and the full title in homepage metadata/sharing artwork, with the existing Listen beyond language tagline. The publisher also requested the new public URL `https://xuanquangit.github.io/audivoya/`, public repository `xuanquangIT/audivoya` and private extension repository `xuanquangIT/audivoya-extension` before store submission. Current copy, policies, guide and screenshot provenance are refreshed; historical deployment evidence below retains the earlier name/URL. No analytics, credentials, payment UI, dependencies or CSP changes are introduced.

Local `npm run check` verifies all 17 public output files, including the new real primary-panel screenshot from extension 0.2.9. Eight desktop/mobile browser cases pass, and source/build validation rejects retired product text. Screenshot review confirms the branded header, empty key field and setup-only state; the native screenshot is clipped to the visible header/primary controls to avoid Chromium popup compositing beyond its viewport. Google documentation remains separately attributed. Gitleaks reports no known secret pattern in the public build; npm audit reports zero known development-package vulnerabilities. Public deployment and anonymous live checks follow the protected PR/Pages workflow.

Prepared October 3, 2026. This is a website release record; it does not certify store approval, installed user Edge behavior or live dubbing latency.

## Evidence scope

- Copy checked against the private extension's current implementation and release disclosures: three target languages, Chrome/Edge candidate, provider key/fees, direct audio sharing, one-hour saved-key use, optional local sync buffer, rate-following limits and arrival-timed VTT.
- Google key instructions checked against https://ai.google.dev/gemini-api/docs/api-key on October 3, 2026. The public documentation screenshot is attributed; no signed-in dashboard, real API key or paid provider request is used.
- Real installed extension controls captured in a disposable Chromium browser with an owned local page. Images demonstrate setup/settings, not translation quality or latency.
- Desktop/mobile checks cover all five public pages, local assets, overflow, keyboard disclosures, setup navigation, accurate pending-store controls, no unintended external requests and CSP isolation. The narrow/zoom-equivalent checks cover 320 and 640 CSS pixel viewports; they do not claim every device or native browser zoom implementation.
- Source/public artifact checks verify links, anchors, relative deployment base, size bounds, CSP, disallowed credential/transaction inputs and prohibited unsupported claims. Secrets are additionally checked with Gitleaks; npm audit covers development packages only.

Deployment and exact final outcomes are appended after live verification. The site should be accessible without GitHub sign-in at the public homepage, guide, privacy, support and terms URLs. Approved store URLs remain absent until verified by the publisher.

## Local release checks

Windows, Node.js 24.11.1 and Playwright Chromium 153.0.8010.12: `npm run check` passes for all 16 public output files; all eight desktop/mobile browser cases pass. `npm audit` reports zero known vulnerabilities across five development-package records. Screenshot review confirms a clean Ready state on the owned localhost page, an empty key field and no account identities. Static artwork is illustrative and does not depict a translated provider result.

The first Linux CI run exposed horizontal overflow at the 320-pixel desktop viewport with Linux fallback fonts. Mobile title wrapping and header spacing were adjusted without weakening the assertion. Deployment is held behind the same browser check; the failed run remains visible for audit.

## Public deployment

[Linux Pages run 37107595941](https://github.com/xuanquangIT/realtime-dubbing-site/actions/runs/37107595941) passed all checks and deployed commit `0293c5b`. The initial failed run `37107458070` remains visible; the narrow-font regression is resolved in the subsequent run.

Anonymous live verification on October 3, 2026 matches all 15 served files to the local artifact byte for byte. A fresh Chromium context passes 15 page/viewport combinations (five pages at 1440, 390 and 320 CSS pixels), with loaded images, no horizontal overflow and zero requests to other origins. Screenshots and `live-verification.json` remain local under ignored `artifacts`. The site is accessible without GitHub sign-in, including `/guide/`, `/privacy/`, `/support/` and `/terms/`. GitHub Pages reports HTTPS enforcement enabled. These checks do not establish translation quality or store approval.
