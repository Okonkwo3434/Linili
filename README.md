# Linilis

Linilis' web app: collections, payments, the Linilis Wallet and the collector back office. It is a single page, `index.html`, which opens in any browser and deploys to Vercel as a static site with no build step.

## Files

| File | What it does |
|---|---|
| `index.html` | The whole app: pages, styles and scripts |
| `manifest.webmanifest` | Lets people install Linilis on their phone's home screen |
| `sw.js` | Lets the installed app open on a weak or missing network |
| `icons/` | App icons (192 px, 512 px and a maskable 512 px) |
| `vercel.json` | Headers so the service worker and manifest are served correctly |

## Deploying on Vercel

1. In Vercel, choose **Add New → Project** and import `Okonkwo3434/Linili`.
2. Leave Framework Preset as **Other**. There is no build command, and the output directory is the project root.
3. Deploy. Each push to `main` redeploys the site.

The "Get the app" button and offline mode only work over https, which means on the Vercel URL or your own domain. They don't work when you open the file directly from your computer.

## Features added in December 2026

All four sit together in the block marked **"Dec 2026: features that set Linilis apart"** near the end of `index.html`. Each one can be switched on or off in **Admin portal → Features**.

### 1. Linilis Circles (`#pay-circles`)
Rotating group savings (ajo, esusu, adashe, susu). Members agree on an amount, how often they pay and the payout order: a fair draw, the listed order, or organiser last. Linilis collects each contribution and shows the whole circle who has paid. Once everyone has paid, it releases the full pot to whoever's turn it is. The page also covers invites (QR code and WhatsApp), joining with a 6-character code, reminders, and each member's on-time record.

### 2. Linilis Handshake (`#pay-safe`, formerly SafePay)
Buyer protection. The buyer pays, Linilis holds the money, and the seller is paid as soon as the buyer confirms the item arrived. If the buyer does nothing, the seller is paid automatically 3 days after marking the item sent. Either side can raise a problem, and the money stays held until Linilis decides. Sellers can create Linilis Handshake links to share on Instagram, WhatsApp or TikTok. Before paying, the buyer sees a seller check showing the verified name, how long the seller has been on Linilis, completed deals and upheld problems.

### 3. Easy Mode (`#easy`, plus the "Easy" button in the top bar)
For traders who read little. It has big coloured buttons (Receive, Send, Pay bills, Savings, Ajo), a face greeting, a number pad with quick amounts, a large QR code for receiving money, and read-aloud on every screen. It's available in English, Pidgin, Yorùbá, Hausa and Igbo. Every public page header also gets a **Listen** button.

### 4. Install as an app and offline notice
There's a "Get the app" button (with instructions on iPhone), home-screen shortcuts, and a notice when the phone goes offline. If a USSD code is set in Admin, the notice points people to it.

## Added 15 December 2026

### Circle Shield (in Linilis Circles)
Built so that no one person can take a circle's money, whether organiser, member or anyone at Linilis.
- **Held, not handed over.** Each circle card shows the amount held for the round in the protected circle account, and who the pot will pay out to.
- **Paid only to the right person.** A full round pays out only to the member whose turn it is, and only once that member has verified their name and agreed the rules. Until then the pot stays held.
- **Rules locked.** The amount, schedule and payout order are locked when the circle starts. Members agree them with their PIN when they join.
- **Changes by vote.** "Propose a change" offers four changes: change the amount (from the next round), pause one round, appoint a new organiser, or end the circle early. A change passes with two-thirds of members. A change that moves someone's turn also needs that person's consent.
- **Ending early.** Every member gets back what they put in less what they have taken out, worked out from the circle book. A member who took out more than they put in owes the difference. With Circle Cover the insurer pays it; otherwise it is recovered against that member's verified identity.
- **Circle book.** Every contribution, payout, premium, refund, vote and rule change, with references, in order. Members can download it as a spreadsheet.
- **Circle Cover (optional).** A small premium on each contribution (set in `CFG.circlecover.pct`, 0.5% to start), paid to a partner insurer (`CFG.circlecover.insurer`). If a member who has already collected stops paying, or dies, the insurer pays their remaining contributions. Switch it on or off in Admin › Features.

### Insurance premiums (`#collect-premiums`) and My cover (`#pay-cover`)
- **Insurance premiums (Collect).** For insurers and HMOs: set up premium plans (daily to yearly), choose how policyholders pay (wallet auto-debit, a pot, card/transfer/USSD, agents in cash, from abroad), with a grace period and a payment link for each plan. It works with Collect by reference (policy numbers) and with bulk claim payouts in Transfers and payouts.
- **My cover (Pay).** People add the policies they pay for, pay premiums from the wallet (automatically or by hand), see when cover is in its grace period or has lapsed, and receive claim payouts in the wallet. Circles with Circle Cover show here too.
- Linilis is the payment gateway: it collects on behalf of licensed insurers and HMOs and settles to them. It does not sell, advise on or underwrite insurance.

### Notes for the backend
- **Circle book:** an append-only ledger at the licence partner. No single person can move circle money. Payouts go only to an account whose name matches the member's verified identity (BVN/NIN check).
- **Votes:** record each vote with the member's PIN confirmation, and apply a passed change only by the rules above.
- **Premium collectors:** activate a premium collector only after checking its NAICOM licence. Settle premiums to the insurer immediately, tagged with the policy number.
- **Circle Cover:** premiums go to the partner insurer under a group policy for the circle. Claims are paid by the insurer into the circle account.

## Added 16 December 2026: Government collections

Linilis as a government's collection rail for small, frequent payments: market levies first, with rates, permits, transport, utility bills and payouts to follow. It all sits in the block marked **"GOVERNMENT COLLECTIONS"** in `index.html`, and can be switched on or off in **Admin portal → Features → Government collections**.

### Collect side (new "Government" group in the Collect menu)
- **Government setup (`#collect-gov`).** Registers a council, state revenue service, agency or market authority, with the law it collects under, its MoU reference and the government (TSA-linked) account every payment settles into. Then it sets up **revenue lines**. A line can't be added without the law or bye-law and section that backs it, and any line can be paused. With Testing aids on, **Load a sample council (test)** fills in Riverside North Local Government with two markets, 72 stalls, three agents and two weeks of payments.
- **Market Pass (`#collect-market`).** It has three sections.
  - **Markets and stalls:** markets with their lines and the charges their Market Pass bundles into one daily price, plus a stall register with Stall IDs like `RCM-A-014`, search, and paid or not paid today.
  - **Levy agents:** agents approved by Linilis and by the government, each agent's collection round of unpaid stalls, cash recorded with a receipt, and same-day remittance.
  - **Check a pass:** look up a Stall ID or receipt number.
- **Revenue dashboard (`#collect-revenue`).** Covers today, 7 days or 30 days. It shows billed against collected by market and line, collections per day, the Linilis fee split off and the amount settled to the government, collections by channel, agent performance and cash not yet remitted, and the stalls that have stopped paying. It can be downloaded as CSV or printed.

### Pay side
- **Market Pass (`#pay-levies`).** A trader adds their Stall ID, pays for 1 day, 1 week or 1 month from the wallet with their PIN, can switch on daily auto-pay, and shows a full-screen pass with a QR code.

### Public
- **`#check`.** Anyone can check a Stall ID or receipt number. Stall QR codes point to `linilis.com/check/<Stall ID>`.

### Part 2: rates, permits and payouts (block marked "GOVERNMENT COLLECTIONS, PART 2")
- **Rates and permits (`#collect-rates`).** Has a payer register of business premises (`BIZ-00001`) and properties (`PRP-00001`), each with the rates or permits it owes.
  - **Issue demand notices** creates one notice a year per payer per charge (`DN-2027-00012`), skipping any already issued.
  - The notices table shows due, part-paid, overdue and paid, plus the next reminder (60, 30 and 7 days before the due date).
  - A switch turns part-payments on or off. A notice that is fully paid gets a certificate (`CT-2027-XXXXXX`) with a QR code.
- **Government payouts (`#collect-payouts`).** Programmes for stipends, social transfers, field workers or citizen rewards.
  - Add people one by one or from a CSV (name, phone, area). Duplicate phone numbers are flagged and left out.
  - One officer prepares a batch and a second officer must approve it. Money goes to the Linilis Wallet, or as a cash-out code for people without a wallet.
  - Optional conditional payments ("condition met, pay"), a breakdown by area and a CSV report. The fee is `GOVFEE.payout`, a placeholder of ₦50 per successful payout.
- **Rates and permits for payers (`#pay-rates`).** A payer adds their ID or notice number, then sees every notice.
  - Pay in full or in parts with a PIN.
  - Start a **Rates Pot**, a real Linilis Pot with monthly auto-save sized to clear the bill by its due date, and pay notices from it.
  - Switch on **auto-renewal**: each new notice is paid from the pot or wallet as soon as it arrives.
  - View certificates.
- **`#check`** now also verifies notices, certificates and payer IDs.
- **Revenue dashboard** adds rates and permits (billed, collected and overdue by charge) and a payouts summary.
- The sample council now includes 30 businesses and properties, notices for this year and next, and two payout programmes.
- **Backend:** payouts are drawn from the government account only at approval. Each beneficiary is checked against BVN or NIN at the partner bank. Cash-out codes are redeemed at agents and the redemption is recorded. Certificates need a real `/check/<id>` route.

### Part 3: transport fees and public service bills (block marked "GOVERNMENT COLLECTIONS, PART 3")
- **Transport fees (`#collect-transport`).** It has four tabs.
  - **Vehicles and park levy:** a vehicle register by plate (`RVN-214AB`). Commercial vehicles pay a daily Park Pass, priced from the daily "Transport fee" revenue line.
  - **Parking and warden check:** parking zones with an hourly rate and legal reference. A warden enters a plate to see parking, Park Pass, licence and toll status.
  - **Tolls:** toll gates with car and bus or truck charges.
  - **Buses and rail:** routes with single fares and weekly and monthly passes.
  - Yearly vehicle licences are a yearly "Transport fee" line sent as demand notices, so they appear under Rates and permits and can be paid in parts or from a pot.
- **Public service bills (`#collect-bills`).** Agencies (water corporation, waste authority, state health insurance), each with its own accounts, a monthly billing run, and owing and last-paid figures for each account.
- **Transport for drivers and riders (`#pay-transport`).** A driver adds their plate and can:
  - Pay for parking by zone and hours.
  - Buy a Park Pass for a commercial vehicle.
  - Switch on a toll pass, which charges the driver's own wallet at the gate. There is no prepaid toll balance, so Linilis holds nothing. A low-balance warning shows when the wallet is under ₦500.
  - See their licence.
  - Buy bus and rail tickets and passes, shown as a QR code.
- **Water, waste and health (`#pay-bills`).** Add an account by agency and number, for yourself or a family member or tenant. Pay one bill or all of them with one PIN, and switch on monthly auto-pay. Payers abroad use Pay from abroad with the same account number.
- **`#check`** now also verifies bus tickets and passes and transport and bill receipts. **Revenue dashboard** adds transport by type and bills by agency.
- **Backend:** where a state already runs vehicle licensing or utility billing, Linilis posts payments into that system by API instead of replacing it. Toll passes charge the driver's wallet as they pass, so no toll float is held.

### Placeholders to settle (in `GOVFEE`)
- The trader convenience fee is ₦0.
- Linilis' fee to the government is 1% per payment, capped at ₦2,000.
- Agent commission is 2.5%. It is set in each MoU.

### Notes for the backend
- Every payment settles immediately to the government's account through the licence partner, and Linilis' fee is split off at the same moment. Linilis never holds government money.
- A revenue line goes live only with its legal reference stored. A government collector takes payments only after its MoU is signed.
- Agents need vetting (BVN or NIN and a guarantor), daily cash limits and same-day remittance. Remittances are matched against receipts.
- Stall QR codes need a real `/check/<id>` route on linilis.com.
- The government owns its payer register. It is processed under a data-processing agreement in line with the Nigeria Data Protection Act.
- Data is kept in the browser (`lp-gov`) until the backend exists.

## Collector shops (added 24 December 2026)

A trader's collector page now works as their website. The code is in the block marked **"COLLECTOR SHOPS"** in `index.html`.

- **Addresses:** `linilis.com/c/<name>` (the shop), `/c/<name>/<product>` (one product first, then "More from this shop"), `/c/<name>/basket`, and `/c/<name>/all` (every product, for collectors who open with fees). `vercel.json` sends these links to the app.
- **Two layouts**, set in Dashboard › Page editor: **Shop** (products first) or **Fees and bills** (payment form first, with a "See everything" button). Shops and food sellers start on Shop.
- **Shop:** the trader's own header, photo and colours, product groups, search (over 6 items), a basket for each shop, WhatsApp sharing and chat, QR code, and delivery or pick-up. It never shows another trader's goods.
- **Page editor:** layout, photo or logo, WhatsApp number, delivery areas, product groups, sold out, price changes and removing a product.
- **Shop colour:** the banner colour (`brandOf`) sets the header, buttons, prices, groups, basket and footer. Shops with a photo banner keep the last colour chosen.
- **Orders** from the basket appear in Products and orders with the delivery address. Unfinished basket payments appear in Missed payments.
- **On the Collect page:** a finished shop to open, every shop listed with its products under Find collectors (`#collect-find`; the old `#collect-shops` address leads there), and a designer that starts with "A shop" or "Fees and bills" and previews the matching page, with product photos.
- **Sample trader** (`#c-mama-ngozi`) shows while Sample shop is on in Admin › Features. It is off by default.

### Notes for the backend
- Products, photos, stock, baskets and orders are in the browser only. Until they are on a server, a customer on another phone can't see what a trader adds.
- The server must re-price every basket and check stock before charging.
- WhatsApp picture previews for each shop need a server-made page title and image.

### Decision to make
- Delivery charges are not collected. The basket says the buyer agrees them with the shop.

## Decisions still to make before launch

- **Linilis Handshake fee.** It's set as a placeholder: 1% paid by the buyer, at least ₦100 and at most ₦2,000. You change it in `SAFE_FEE` in `index.html`. The auto-release period (3 days) is set there too.
- **Circle fees.** The page says contributions between Linilis wallets are free, and members paying from a card or bank pay the usual fee. Change that copy if the pricing ends up different.
- **Translations.** The Easy Mode wording in Pidgin, Yorùbá, Hausa and Igbo is short and plain, but a native speaker of each language should check it. It's all in `EASY_T`.
- **Voices.** Read-aloud uses the phone's built-in voice, and many phones have no Yorùbá, Hausa or Igbo voice. Real recorded voice clips will sound far better and suit your audience. Record them and list their URLs in `EASY_AUDIO`; the app will play them instead.

## Notes for the backend

- **Circle contributions** must be held in a protected circle account with the licence partner, never in a member's wallet. Payouts happen only when a round is fully paid. The on-time record comes from real contribution timestamps.
- **Linilis Handshake money** sits in a held-funds ledger with the partner. It's released only by the buyer's confirmation, by the auto-release timer, or by a dispute decision. The seller check (`sellerCheck`) currently shows sample figures and must be replaced with the real Linilis ID record.
- **Test aids.** Testing aids are now **off** by default, so test cards, PIN hints and the opening balance no longer show. Buttons ending in "(test)", such as "Others pay" and "Seller sends it", only show when Admin → Features → Testing aids is switched on. They act out the other side of a deal so the flows can be tried.
- All data is kept in the browser (`lp-wallet`) until the backend exists.

## December 2026 (second round): from review to gateway

These changes came from reviewing whether Linilis reads like a concept or like a product people use. New code sits in the block marked **"Dec 2026 (b): gateway capabilities"** at the end of `index.html`.

### Public site cleanup
- Visitors who have not signed up see an empty "Your wallet opens here" card instead of a funded wallet. Wallet actions take them to sign-up first.
- The dashboard asks for a login. A business sees only its own collectors; a personal account is sent to register an organisation.
- The Admin portal opens to a **staff sign-in** (`@linilis.com` emails). This only hides it from view; the real lock is the backend's staff accounts.
- The footer's Admin column is now **Developers** (Developers and API, Integrations, Security, Pay buttons and plugins, System status).
- The collector directory lists only collectors that are really on Linilis. Big billers (MTN, DisCos, TV, insurers) and sample collectors have the status **Coming soon (hidden)** in Admin → Collectors; switch each to Live when its connection is ready.
- The Security page keeps the plain-language promises; the architecture diagram is a downloadable **technical pack** for banks, regulators and partners.
- SafePay is renamed **Linilis Handshake**.

### Merchant ID
Every collector has a Merchant ID such as `LNM-446247` (function `MID`). It shows on the collector page, checkout, receipts, dashboard and Admin, and can be searched in the directory or pasted to open a private page. Agents and the API use it too.

### Gateway features
- **Home:** live checkout card with a currency switcher, a developer strip with a code sample, and a link to a live collector page.
- **Payer accounts** (`#dash-accounts`): a dedicated account number for every payer, matched automatically when a transfer lands. Payers see theirs on the collector page after looking up their reference. "Simulate a bank transfer" is for demos.
- **Settlements** (`#dash-settlements`): every payment followed from customer to bank, daily totals and a CSV download.
- **System status** (`#status`): public status page with email alerts.
- **Pay buttons and plugins** (`#collect-plugins`): pay-button builder, a downloadable WooCommerce plugin (`linilis-woocommerce.php`, Merchant ID pre-filled), Shopify setup and WhatsApp messages.
- **Linilis Agents** (`#agents`): cash collection at agents, paid from the agent's wallet, 0.5% commission up to ₦200.

### Agent approval (two levels)
1. **Linilis approves the agent** in Admin → Agents (identity, shop, guarantor; daily limit). Each agent gets an Agent ID such as `LNA-661002`.
2. **The collector can approve too** in Dashboard → Agents: "Any Linilis agent" or "Only agents I approve" (default for estates, schools, associations and churches), with a daily limit per agent.

### One customer number, many accounts
- A person's customer number is their phone number; a business's is its Merchant ID.
- Suffixes: `-00` wallet or operating balance, `-01`–`-49` pots, `-50` collections and settlement, `-60` agent float, `-70` Linilis Handshake held, `-80` Circles.
- **My accounts** (`#pay-accounts`) and **Business summary** (`#dash-summary`) list every account with statements and a combined statement.
- **Business pots** (`#dash-pots`): tax, payroll or rent pots inside a business account, filled by hand or by a percentage of every settlement.
- **Pot statements**: bank-style statements with brought-forward and running balances, as a printable page or CSV.

### For demos
- The transaction PIN is `1234` (the on-screen hint is hidden while testing aids are off).
- Everything is kept in the browser (local storage) until the backend is connected.

### Notes for the backend
- **Pot money** sits in a customer-funds account at the partner bank, separate from Linilis' own money. Linilis' double-entry ledger is the record of who owns what: one ledger account per pot, every movement a journal entry. Reconcile daily: the sum of all pot balances must equal the pot portion of the bank balance.
- **Dedicated payer accounts** need the partner bank's virtual-account service. **Agents** need KYC checks, guarantor records and enforcement of limits on the server.
- **Staff sign-in** must move to Supabase Auth with a staff role.

## Checkout hand-off from sister sites

Everfreshly, The Springs, GreatHall and SpacePlacers open `https://www.linilis.com/#order?from=<site>&item=&amount=&currency=&ref=`. The page shows the order and says Linilis payments open soon. It takes no card details and no money. The list of allowed sites is `ORDER_SITES` in `index.html`. When the bank partner is connected, replace the notice in `pageOrder` with the real server-backed payment session. Don't send these orders to the on-page checkout, which completes without charging. Never put a buyer's name, email or phone in the link.

## Added 26 December 2026

- **Hero currency strip** (`curStrip`): solid coins are the currencies switched on in Admin → Pricing and currencies. Outlined coins are planned ones, listed in `NEXT_CUR`. Visitors can pause it, and it stays still for people who prefer less motion.
- **Earn** (`#earn`): affiliate activities and application form. Activities are in `EARN_ACTS`. Switch the page off in Admin → Features.
- **Affiliate rates** (`#admin-affiliates`, `CFG.affiliate`): 20% of what Linilis keeps after bank and card costs, for 12 months, for each business or website; ₦200 for each person who verifies and makes a first fee-paying payment of ₦5,000 or more; 30-day wait; optional monthly limit; free-text rates for the other activities.
- **Until the backend is connected, Admin changes stay in one browser.** To change the public rates before then, edit `affiliate` in `CFG_DEFAULT` and deploy.
- **Applications** are saved as `affiliate` leads. Until a leads web address is set in Admin → Site content, the applicant sends theirs by WhatsApp or email.
- **Affiliate links**: `https://www.linilis.com/?aff=LNF-123456` keeps the code in the visitor's browser and adds it to any lead they send.
- **Backend still to build:** store and approve affiliates, link the code to each new account, block self-referrals, apply the wait and limit, calculate and pay earnings, and keep the rate each affiliate agreed.
- **One photo, one place:** pages with their own photo are listed in `PAGE_PHOTO`. Photos added in Admin → Site content → People photos are placed once each on the pages in `ART`. Pages without a photo show icon artwork.

## Linilis Settle (added 30 December 2026)

Settlement between companies, with two worked examples: telecom interconnect, and airtime, data, power and TV vending. The code sits in the block marked **SETTLE** near the end of `index.html`. Switch it on or off in **Admin portal → Features → Settle**.

- **Public page (`#settle`)** and a sample workspace: desk, members and rates, connections, records and matching, disputes, netting and approval, payments, statements and routing.
- **Check your settler (`#settle-check`)**: one company hires Linilis to compare its own records with the main settler's statement. Linilis does not check a settlement it runs itself.
- **Settle fees (`#admin-settle`)**: a planning page. Telecom 0.2% and vending 0.1% of the value before netting are trial rates.
- **Everything in the workspace is a sample.** Companies, rates, traffic, connections and bank confirmations are made up, no money moves, and state stays in the browser under `ln-settle`.

### Before real use
- Move records, rates, approvals and the ledger to a server and database. Preparer and approver must be separate logins.
- Replace the simulated feeds with signed ones, counting each reference once only.
- A licensed settlement bank holds and moves the money. A licensed exchange (NCC) or switch (CBN) carries the traffic. Confirm with counsel which licence Linilis itself needs.
