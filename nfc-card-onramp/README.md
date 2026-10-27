# NFC card direct-order onramp — the email flow (identity side), modelled on the Gunnies Roll

Goal: a visitor lands on the NFC card buy page, orders a card, and ends up with a verified Pentagon account, a
shipping address on file, and receipts, with every email bringing them BACK to the buy page (never a Pentagon
dead end). Same pattern as gunnies.io/pfp-maker ("Confirm your email for your Gunnies Roll") and the Gunnies
generator activation ("Confirm & add shipping").

## 0. One decision that shapes everything: when do we ask for the email?
- **A. Email first, pay later (Gunnies Roll pattern).** Visitor types email on the buy page → account created or
  recognised → branded verify / sign-in email → tap → back on the buy page signed in → checkout → address → ship.
  Pros: every buyer is a verified member before money moves; refunds/receipts always have a login. Recommended.
- **B. Pay first, account after (Gunnies generator pattern).** Stripe checkout collects the email → after payment
  the backend calls identity to create-or-find the account and sends ONE activation email whose single button
  verifies the email AND lands on the shipping form bound to the account. Fewer steps for the buyer, but the
  address is collected after payment and an unverified buyer can exist for a while.
Both are supported today with the endpoints below; only the ORDER of steps differs.

## 1. The emails, in order (pattern A)
| # | Trigger (who calls identity) | Email the buyer gets | Button lands on | Exists today? |
|---|---|---|---|---|
| 1a | Buy page → `POST /api/v4/user/signup` {email, user_from:"nfc_card", from_website:"/nfc/buy#checkout"} — NEW email | "Confirm your email to order your NFC card" (brand template) | `<buy page origin>/validate-email?key=…&from_website=/nfc/buy%23checkout` → site signs the buyer in and returns to checkout | pattern live for gunnies; NEW brand row + template needed |
| 1b | same call — email ALREADY a Pentagon account (most will be; shared user table) | "Your sign-in link — your NFC card order is waiting" (brand magic link) | `<buy page origin>/auto-login?key=…&from_website=…` → signed in, back at checkout | pattern live; NEW brand row + template |
| 1c | same call — account soft-deleted | reactivation email (Pentagon-branded, lands on pentagon.games/reactivate) | pentagon.games/reactivate | live, no change |
| 2 | Payments webhook (first paid invoice / order paid) → `POST /user/internal/txn-email` type `payment_confirmed` | "Payment received" receipt (order id, amount, method) | pentagon.games (or buy page via source_url) | live |
| 3 | Buy page or Payments after address saved → `item_delivered` or a NEW `nfc_card_ordered` type | "Your NFC card is on its way" / "Order confirmed, ship to …" (never prints the address; just "address on file") | members.pentagon.games order status | `item_delivered` live; dedicated type = ~30 lines + 1 template |
| 4 | Optional, members backend when the card ships: `nfc_card_shipped` | tracking link, pickup hub if chosen | tracking URL | NEW, small |

Pattern B replaces 1a/1b with: Payments → `POST /user/internal/gunnies-activate`-style endpoint for the nfc brand
(create-or-find account + ONE activation email whose button verifies + mints a 30-day session + 302 to the shipping
form with `?access_token=`). That endpoint exists for Gunnies (`gunnies-activate` / `gunnies-verify`); cloning it as
`nfc-activate` / `nfc-verify` with a fixed landing URL is a 1-hour change.

## 2. What the BUY PAGE must do (same as gunnies.io EmailGate, see games-gunnies-frontend PR #118)
1. Call identity through its own server-side proxy with the brand app key (`X-PG-App-Key`), never from the browser directly.
2. Send `user_from` (signup) / `login_from` (sign-in) = `nfc_card`, and `from_website` = the path to return to
   (e.g. `/nfc/buy#checkout`). Identity URL-encodes it into the link.
3. Read the signup response and show the right panel:
   `{"status":true,"existing_account":false,"action":"verify_email_sent"}` → "Check your inbox to confirm";
   `existing_account:true,"action":"magic_link_sent"` → "You already have a Pentagon account, we emailed a sign-in link";
   `action:"reactivation_sent"`; HTTP 429 `captcha_required` → show the staged captcha.
4. On `/validate-email` and `/auto-login` landing: consume `?key=` (token-login), then return to the same-site
   `from_website` path, skip any "signed in" modal, resume checkout. (Only accept paths starting with `/`.)
5. Show the "look for this email" panel: sender **Pentagon Games <identity@pentagon.games>** (or the brand name),
   subject, thumbnail. Cuts the "is this spam?" drop-off.
6. After payment: collect shipping address on the members form (`members.pentagon.games/ship-payout-verify`, bound to the
   session) or your own form; pickup-hub alternative if you want anonymity (Hong Kong · Singapore · Toronto · Taiwan ·
   Dubai · Denver · Las Vegas · New York).

## 3. Identity-side provisioning for the new brand `nfc_card` (what I build once you confirm the details)
- PentagonEmailConfig rows: `verify_email`, `verify_email_with_creds` → callback `<origin>/validate-email`, subject
  "Confirm your email to order your NFC card"; `auto_login` → callback `<origin>/auto-login`, subject "Your sign-in link,
  your NFC card order is waiting"; `reset_password` → `<origin>/confirm-password`; and the six referral variants
  (`verify_email_with_creds_ref`, `verify_email_with_creds_ref_code`, `verify_email_ref`, `verify_email_ref_code`,
  `auto_login_ref`, `auto_login_ref_fr`) copied from those, so a buyer arriving from a friend's invite link still gets
  the email (without the row, identity sends nothing).
- Templates (home2 system or your brand kit): `verify-nfc.html`, `magic-link-nfc.html`; brand select in gmail_email.py;
  From display name per brand; starter-name greeting rule; username + PNS line as in the other signup emails.
- BRAND_CONFIG entry (brand_name, site, cross_sell — mandatory), CORS origin, captcha-less-by-default + rate limits if
  you want the Gunnies/AR smoothness (CAPTCHA_LESS_BRANDS), app key for the proxy.
- Optional dedicated receipt types `nfc_card_ordered` / `nfc_card_shipped` on `/user/internal/txn-email` (scoped
  X-Txn-Email-Key for the buy page backend or Payments; dedup_key per order).
- Apple domains get plain text; transactional = no unsubscribe, ignores marketing opt-outs; one send per dedup key.

## 4. References
- White-label SSO integration guide (public): github.com/blockchainsuperheroes/pg-identity-docs → white-label-sso/README.md
  (flow diagram, endpoint table, signup response contract, new-brand request template, provisioning checklist).
- Gunnies Roll emails + deep link: games-gunnies-frontend PR #113 (templates) and PR #118 (continue URL, inbox preview).
- Gunnies generator activation (pattern B): identity `user/gunnies_activate_view.py`, PR #244.
- Agent-facing send interface: identity `docs/EMAIL-AUTOMATION-FOR-AGENTS.md`.
- Subscription receipt with rank card: `vip_subscribed` type (PRs #265–#267) — reuse its card block if NFC orders show the card design.

## 5. What I need to provision it
1. Buy page origin and the exact return path (e.g. https://members.pentagon.games, /nfc/buy#checkout) and who owns that page (session name).
2. Pattern A (email first) or B (pay first, one activation email).
3. Brand: name on the From line and in subjects ("Pentagon Games" or a product name), logo ≥512px PNG to host at pentagon.games/email-assets/.
4. Captcha-less for this brand (recommended, with the rate limits) or captcha.
5. Which backend fires the receipts (Payments on invoice.paid, or the buy page) so the scoped key lands on the right box.
