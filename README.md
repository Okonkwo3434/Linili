# Linili

Linili's web app: collections, payments, the Linili Wallet and the collector back office. It is a single page, `index.html`, which opens in any browser and deploys to Vercel as a static site with no build step.

## Files

| File | What it does |
|---|---|
| `index.html` | The whole app: pages, styles and scripts |
| `manifest.webmanifest` | Lets people install Linili on their phone's home screen |
| `sw.js` | Lets the installed app open on a weak or missing network |
| `icons/` | App icons (192 px, 512 px and a maskable 512 px) |
| `vercel.json` | Headers so the service worker and manifest are served correctly |

## Deploying on Vercel

1. In Vercel, choose **Add New → Project** and import `Okonkwo3434/Linili`.
2. Leave Framework Preset as **Other**. There is no build command, and the output directory is the project root.
3. Deploy. Each push to `main` redeploys the site.

The "Get the app" button and offline mode only work over https, which means on the Vercel URL or your own domain. They don't work when you open the file directly from your computer.

## Features added in December 2026

All four sit together in the block marked **"Dec 2026: features that set Linili apart"** near the end of `index.html`. Each one can be switched on or off in **Admin portal → Features**.

### 1. Linili Circles (`#pay-circles`)
Rotating group savings (ajo, esusu, adashe, susu). Members agree on an amount, how often they pay and the payout order: a fair draw, the listed order, or organiser last. Linili collects each contribution and shows the whole circle who has paid. Once everyone has paid, it releases the full pot to whoever's turn it is. The page also covers invites (QR code and WhatsApp), joining with a 6-character code, reminders, and each member's on-time record.

### 2. Linili Handshake (`#pay-safe`, formerly SafePay)
Buyer protection. The buyer pays, Linili holds the money, and the seller is paid as soon as the buyer confirms the item arrived. If the buyer does nothing, the seller is paid automatically 3 days after marking the item sent. Either side can raise a problem, and the money stays held until Linili decides. Sellers can create Linili Handshake links to share on Instagram, WhatsApp or TikTok. Before paying, the buyer sees a seller check showing the verified name, how long the seller has been on Linili, completed deals and upheld problems.

### 3. Easy Mode (`#easy`, plus the "Easy" button in the top bar)
For traders who read little. It has big coloured buttons (Receive, Send, Pay bills, Savings, Ajo), a face greeting, a number pad with quick amounts, a large QR code for receiving money, and read-aloud on every screen. It's available in English, Pidgin, Yorùbá, Hausa and Igbo. Every public page header also gets a **Listen** button.

### 4. Install as an app and offline notice
There's a "Get the app" button (with instructions on iPhone), home-screen shortcuts, and a notice when the phone goes offline. If a USSD code is set in Admin, the notice points people to it.

## Decisions still to make before launch

- **Linili Handshake fee.** It's set as a placeholder: 1% paid by the buyer, at least ₦100 and at most ₦2,000. You change it in `SAFE_FEE` in `index.html`. The auto-release period (3 days) is set there too.
- **Circle fees.** The page says contributions between Linili wallets are free, and members paying from a card or bank pay the usual fee. Change that copy if the pricing ends up different.
- **Translations.** The Easy Mode wording in Pidgin, Yorùbá, Hausa and Igbo is short and plain, but a native speaker of each language should check it. It's all in `EASY_T`.
- **Voices.** Read-aloud uses the phone's built-in voice, and many phones have no Yorùbá, Hausa or Igbo voice. Real recorded voice clips will sound far better and suit your audience. Record them and list their URLs in `EASY_AUDIO`; the app will play them instead.

## Notes for the backend

- **Circle contributions** must be held in a protected circle account with the licence partner, never in a member's wallet. Payouts happen only when a round is fully paid. The on-time record comes from real contribution timestamps.
- **Linili Handshake money** sits in a held-funds ledger with the partner. It's released only by the buyer's confirmation, by the auto-release timer, or by a dispute decision. The seller check (`sellerCheck`) currently shows sample figures and must be replaced with the real Linili ID record.
- **Test aids.** Testing aids are now **off** by default, so test cards, PIN hints and the opening balance no longer show. Buttons ending in "(test)", such as "Others pay" and "Seller sends it", only show when Admin → Features → Testing aids is switched on. They act out the other side of a deal so the flows can be tried.
- All data is kept in the browser (`lp-wallet`) until the backend exists.

## December 2026 (second round): from review to gateway

These changes came from reviewing whether Linili reads like a concept or like a product people use. New code sits in the block marked **"Dec 2026 (b): gateway capabilities"** at the end of `index.html`.

### Public site cleanup
- Visitors who have not signed up see an empty "Your wallet opens here" card instead of a funded wallet. Wallet actions take them to sign-up first.
- The dashboard asks for a login. A business sees only its own collectors; a personal account is sent to register an organisation.
- The Admin portal opens to a **staff sign-in** (`@linili.io` emails). This only hides it from view; the real lock is the backend's staff accounts.
- The footer's Admin column is now **Developers** (Developers and API, Integrations, Security, Pay buttons and plugins, System status).
- The collector directory lists only collectors that are really on Linili. Big billers (MTN, DisCos, TV, insurers) and sample collectors have the status **Coming soon (hidden)** in Admin → Collectors; switch each to Live when its connection is ready.
- The Security page keeps the plain-language promises; the architecture diagram is a downloadable **technical pack** for banks, regulators and partners.
- SafePay is renamed **Linili Handshake**.

### Merchant ID
Every collector has a Merchant ID such as `LNM-446247` (function `MID`). It shows on the collector page, checkout, receipts, dashboard and Admin, and can be searched in the directory or pasted to open a private page. Agents and the API use it too.

### Gateway features
- **Home:** live checkout card with a currency switcher, a developer strip with a code sample, and a link to a live collector page.
- **Payer accounts** (`#dash-accounts`): a dedicated account number for every payer, matched automatically when a transfer lands. Payers see theirs on the collector page after looking up their reference. "Simulate a bank transfer" is for demos.
- **Settlements** (`#dash-settlements`): every payment followed from customer to bank, daily totals and a CSV download.
- **System status** (`#status`): public status page with email alerts.
- **Pay buttons and plugins** (`#collect-plugins`): pay-button builder, a downloadable WooCommerce plugin (`linili-woocommerce.php`, Merchant ID pre-filled), Shopify setup and WhatsApp messages.
- **Linili Agents** (`#agents`): cash collection at agents, paid from the agent's wallet, 0.5% commission up to ₦200.

### Agent approval (two levels)
1. **Linili approves the agent** in Admin → Agents (identity, shop, guarantor; daily limit). Each agent gets an Agent ID such as `LNA-661002`.
2. **The collector can approve too** in Dashboard → Agents: "Any Linili agent" or "Only agents I approve" (default for estates, schools, associations and churches), with a daily limit per agent.

### One customer number, many accounts
- A person's customer number is their phone number; a business's is its Merchant ID.
- Suffixes: `-00` wallet or operating balance, `-01`–`-49` pots, `-50` collections and settlement, `-60` agent float, `-70` Linili Handshake held, `-80` Circles.
- **My accounts** (`#pay-accounts`) and **Business summary** (`#dash-summary`) list every account with statements and a combined statement.
- **Business pots** (`#dash-pots`): tax, payroll or rent pots inside a business account, filled by hand or by a percentage of every settlement.
- **Pot statements**: bank-style statements with brought-forward and running balances, as a printable page or CSV.

### For demos
- The transaction PIN is `1234` (the on-screen hint is hidden while testing aids are off).
- Everything is kept in the browser (local storage) until the backend is connected.

### Notes for the backend
- **Pot money** sits in a customer-funds account at the partner bank, separate from Linili's own money. Linili's double-entry ledger is the record of who owns what: one ledger account per pot, every movement a journal entry. Reconcile daily: the sum of all pot balances must equal the pot portion of the bank balance.
- **Dedicated payer accounts** need the partner bank's virtual-account service. **Agents** need KYC checks, guarantor records and enforcement of limits on the server.
- **Staff sign-in** must move to Supabase Auth with a staff role.
