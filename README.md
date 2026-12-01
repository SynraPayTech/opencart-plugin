# 💳 SynraPay for OpenCart 4

Accept **Visa, Mastercard and American Express** on your OpenCart store with
SynraPay. The card fields are SynraPay's own, shown **inside the checkout confirm
step** (no redirect), with 3-D Secure in an overlay. Card data never touches your
server.

| | |
|---|---|
| 📦 Extension | `synra_pay` v1.0.8 — folder [`synra_pay/`](./synra_pay), zip `synra_pay.ocmod.zip` |
| 🛒 OpenCart | 4.0.2.0 or greater (written against 4.0.2.x) |
| 🐘 PHP | 8.2 or greater |
| 🔐 Integration | SynraPay Direct API — hosted session, signature v2 |

---

## ✨ What the shopper sees

1. Picks **Credit / Debit card** at checkout.
2. SynraPay's card fields load in the payment block of the confirm step.
3. Clicks **Pay** → the card goes from SynraPay's frame to SynraPay, 3-D Secure opens in an overlay.
4. Lands on the normal OpenCart **success page**. The order moves to your *Paid* status.

---

## ✅ Before you start

You need these from the **SynraPay Merchant Portal** (sign in → pick the store → **Developers**):

| Item | Where in the portal |
|---|---|
| **Merchant ID** (`x-merchant-id`) | Developers → **API Keys** → Request Signing |
| **API Signature Key** | Developers → **API Keys** → Request Signing (Direct API grant required) |
| **Webhook secret (KEY_SHA512)** | Developers → **API Keys** → Webhook Verification. One secret signs every webhook |
| **Allowed origin** | Developers → **Integrations** → add your store's origin, e.g. `https://shop.example.com` |

Sandbox and Live each have their **own portal and own keys**. Start with Sandbox.

---

## 📦 Installation

### Option A — upload the ready zip

1. Download [`synra_pay.ocmod.zip`](https://github.com/SynraPayTech/opencart-plugin/releases/latest/download/synra_pay.ocmod.zip) (always the latest release).
2. Admin → **Extensions → Installer** → *Upload* → choose the zip → **Install** (green button).

### Option B — zip the folder yourself

1. Clone this repository.
2. Zip the **contents** of `synra_pay/` (so `install.json`, `admin/`, `catalog/`, `system/` are at the zip root) and name it `synra_pay.ocmod.zip`. Or run `sh build-zip.sh`.
3. Upload it via **Extensions → Installer** as above.

### Then enable the payment method

1. Admin → **Extensions → Extensions** → filter **Payments** → *SynraPay — Credit / Debit card* → **Install** (green +) → **Edit**.
2. Fill in the settings below → **Status** = Enabled → **Save**.

---

## ⚙️ Configuration

| Setting | What to enter |
|---|---|
| 🌍 Environment | **Sandbox** while testing, **Live** when you go live |
| 🆔 Merchant ID | From API Keys (for the chosen environment) |
| 🔑 API Key | From API Keys. Stays on your server, never sent to the browser |
| 📞 Fallback customer phone | SynraPay requires a phone on every order; used when the shopper's phone is missing or invalid |
| 🔔 Webhook secret (KEY_SHA512) | From API Keys → Webhook Verification |
| Webhook API-Key header name / value | Optional extra check on webhooks (API Keys → Webhook Verification) |
| Paid / Awaiting / Failed order status | Which OpenCart statuses the extension sets |
| Geo zone, Sort order, Status | Standard OpenCart payment options |

Save, then **copy two values printed on the same page**:

- 🔗 **Your Webhook URL** → Merchant Portal → Developers → Webhooks → *Update Webhook* → Endpoint URL, with **All events** subscribed.
- 🌐 **Your checkout origin** → Merchant Portal → Developers → Integrations → allowed origins.
  Without it the card form answers `ORIGIN_NOT_REGISTERED`. Live requires `https://`; Sandbox also accepts `http://localhost`.

🕒 **Cron**: make sure OpenCart's cron runs (`index.php?route=cron/cron`). The install adds an hourly `synra_pay` job that re-checks orders left awaiting SynraPay's final confirmation. The webhook remains the primary path.

---

## 🧪 Testing

1. Set Environment = **Sandbox** with Sandbox keys, register the Sandbox webhook URL and origin.
2. Place an order with a SynraPay sandbox test card.
3. Check: the order has your *Paid* status with a *SynraPay: payment captured* history line, and the webhook arrived (OpenCart → System → Maintenance → Error Logs shows order ids and statuses only).
4. Switch Environment to **Live**, paste the Live keys, register the Live webhook URL and origin.

---

## 🔄 How a payment flows

```
confirm step    POST extension/synra_pay/payment/synra_pay.session
   store        POST /v1/direct/create-order                merchant_order_id OC-<site>-<order_id>-<time>-<rand>
   store        POST /v1/direct/hosted-session              origin = your store → client_token
   page         SynraHostedSession.mount({ clientToken }) card fields mount in the payment block

"Pay"        →  session.pay()                             3-D Secure in an overlay
   page         POST …synra_pay.confirm (polls)
   store        GET /v1/direct/payment/{order_id}/status
                   CAPTURED / AUTHORIZED  → Paid status → checkout/success
                   FAILED / DECLINED …    → order stays unconfirmed, new card session for a retry
                   approved, not final    → Awaiting status → checkout/success; webhook / hourly cron finish it
   webhook      POST …synra_pay.webhook&token=<per-store token>   signed (v2), source of truth
```

---

## 🔒 Security

- The browser only ever holds a short-lived **client token**. Merchant ID and API key stay on your server and sign every call (`HMAC-SHA512`, signature v2).
- The store **never trusts the browser** about the outcome: only SynraPay's order status moves an OpenCart order.
- The **amount paid must equal the order total** (same currency) or the order is held with a note.
- Webhooks are accepted only with a valid **signature + timestamp (5 min window)**, a per-store secret token in the URL and, optionally, your API-key header. Webhooks about superseded (declined) tries are acknowledged and ignored.
- Endpoints accept only requests from your own store's origin, scoped to the checkout session's order, with rate limits.
- Client-token environment must match the Environment setting.
- Nothing logs card data or keys.

---

## 🛠️ Troubleshooting

| Message | Meaning / fix |
|---|---|
| `ORIGIN_NOT_REGISTERED` | Register the exact origin printed on the settings page (scheme + host + port) under Developers → Integrations. |
| `MERCHANT_NOT_IDENTIFIED` | Merchant ID is wrong or belongs to another environment. |
| `ENVIRONMENT_MISMATCH` / 409 | The keys pasted are for a different environment than the one selected. |
| Card form keeps loading | Check System → Maintenance → Error Logs; usually a missing phone (set a fallback phone) or an unregistered origin. |
| Webhook answers 401 | Webhook secret (KEY_SHA512) differs from the portal, or the API-key header name/value does not match. |
| Order stays *Awaiting* | Cron not running or webhook URL not registered. |

---

## 📁 Repository layout

```
synra_pay/
├── install.json
├── admin/controller/payment/synra_pay.php     settings form, install (table, webhook token, cron), uninstall
├── admin/model/payment/synra_pay.php          creates oc_synra_pay_order
├── catalog/controller/payment/synra_pay.php   index (block), session, confirm, webhook, recheck (cron)
├── catalog/model/payment/synra_pay.php        getMethods + order link table
├── catalog/view/template/payment/synra_pay.twig   card block + page script
└── system/library/synra_pay.php               SynraPayDirectClient: signed Direct API client, webhook verify, phone split
build-zip.sh                                   builds dist/synra_pay.ocmod.zip
dist/                                          ready-to-install zip
```

### 🧑‍💻 Notes for developers

- Rebuild the zip with `sh build-zip.sh` (uses `zip` or Windows `tar`; forward-slash entries).
- Settings keys: `payment_synra_pay_*`. Link table `oc_synra_pay_order`: one row per order with the SynraPay (Direct) order id used for API calls, the dashboard Transaction ID, auth code, amount, currency, status and the history of superseded tries.
- OpenCart 4.1 renamed some checkout internals (`payment_method` session shape); verify `currentOrder()` there.
- Refunds from the admin are not wired (Direct `/refund` is still a placeholder route).
- Not included on purpose: hosted-checkout redirect mode.

---

## 📝 Changelog

- **1.0.8** (2026-12-01) Choosing SynraPay at checkout no longer leaves a new "Created" order behind when the card form cannot open (for example when the store address is refused). The order made for the cart is kept and used again on the next try; a new one is made only when that order is closed or the amount or shopper changes.
- **1.0.7** (2026-12-01) Apple Pay, for an account that has it and a store domain verified with Apple (Live only: Sandbox has no Apple Pay). Apple's button appears above the card form with "or" between the two: at once in Safari, and in Chrome, Edge or Firefox on a computer as a code to scan with an iPhone. An Apple Pay payment the bank approved goes to the success page at once, as a card payment does. The method is named "Apple Pay / Cards" where the button is shown and "Credit / Debit card" everywhere else. The description under the method's name is no longer shown.
- **1.0.6** (2026-11-19) The card form's script is loaded from SynraPay's one public address (`https://js.synrapay.com/hosted-session.js`, Sandbox: `https://sandbox.js.synrapay.com/hosted-session.js`). An order is marked paid only when SynraPay reports it CAPTURED; AUTHORIZED is not paid. A payment SynraPay still marks `awaiting_confirmation` is not final: the order waits for the webhook.
- **1.0.5** (2026-11-18) A shopper who cancels the bank check is sent to OpenCart's failed-payment page; the cart is unchanged. A declined card stays on the checkout for another try.
- **1.0.4** (2026-11-17) The plugin calls its own door on SynraPay (`/v1/direct/plugins/opencart`): the bank's 3-D Secure check opens over the checkout page. The line under the Pay button ("Your card details are entered in SynraPay's secure frame…") is gone.
- **1.0.3** (2026-11-14) SynraPay made its card-fields script (sdk.js) internal: a store page that loads it directly now gets "Something went wrong" and no card form. The card form is loaded through SynraPay's public hosted-session.js (SynraHostedSession.mount) instead. Environments are Sandbox and Live only (a store saved on Develop runs as Sandbox). The webhook secret is the one "Webhook secret (KEY_SHA512)" from Developers → API Keys; the per-endpoint Signing secret is gone from the portal.
- **1.0.2** (2026-11-11) One transaction id. The Direct API order id is the Transaction ID the merchant dashboard shows, and every Direct API answer carries `transaction_id` equal to it. The OpenCart transaction id is `transaction_id` (falling back to the Direct order id); `synrapay_transaction_id` is no longer read from the API (the link table column of that name is kept as storage). Webhook settlement takes the Transaction ID from the webhook body's `transactionId` and no longer makes a status read for it. The paid history line lists Merchant order ID, Transaction ID and the auth code when present; the "SynraPay order ID" line is gone because it would repeat the Transaction ID.
- **1.0.1** — The OpenCart transaction id now matches the SynraPay merchant dashboard's **Transaction ID** (`synrapay_transaction_id` from the status read, falling back to the Direct order id). Webhook settlement makes one best-effort status read for it and never blocks on it. The paid history line lists Merchant order ID, Transaction ID, SynraPay order ID and the auth code when present. No gateway reference is stored or shown any more (it is internal to SynraPay; the 1.0.0 `gateway_ref` column is kept but no longer written). Link table gains `synrapay_transaction_id` + `auth_code` (added automatically when missing).
- **1.0.0** — First release: hosted-session card fields on the confirm step, webhook, hourly re-check, admin settings.

## 🙋 Support

Open an issue in this repository or contact your SynraPay account manager through the Merchant Portal.
