# beboshaMate: UI Plan (before Figma)

**Status:** Draft for review, 26 Nov 2026.
**Design source:** our internal design system (a separate project). We copy its shell, tokens, components and tone so the screens can later be reused there with little change.

---

## 1. Visual foundation (copied from the internal design system)

| Item | Value (from the internal design system's theme) |
|---|---|
| Brand green | `--sp-primary: oklch(0.6857 0.1521 161.25)` |
| Button fill (white text) | `--sp-primary-solid: oklch(0.532 0.142 161.25)` |
| AI accent | `--sp-ai-ink: oklch(0.25 0.03 163)` (dark ink) + green-to-mint spark gradient (`--sp-ai-from/via/to`) |
| Icon rail (always dark) | `--nav-bg: oklch(0.118 0.018 245)` |
| Page background | `--sp-surface-1: oklch(0.971 0.007 152)` |
| Cards / panels | `--sp-surface-2: oklch(0.99 0.003 152)` |
| Muted fills | `--sp-surface-3: oklch(0.95 0.013 152)` |
| Borders | `--sp-border: oklch(0.878 0.011 152)` |
| Text | primary `oklch(0.175 0.012 240)`, secondary `oklch(0.42 0.01 240)`, muted `oklch(0.52 0.006 240)` |
| Positive / negative numbers | `--sp-text-positive` / `--sp-text-negative` |
| Font | Inter, base 15px |
| Radius | 8px (`--radius: 0.5rem`) |
| Icons | Hugeicons only |
| Themes | Light first in Figma. Dark later (tokens already exist) |

### New tokens we add (built from the internal design system's existing colour families)

**Order status** (reuses the internal design system's status and priority hues):

| Status | Look |
|---|---|
| Draft | AI ink pill with a spark icon |
| New | blue (priority-medium) |
| Packed | amber (status-pending) |
| Shipped | violet (chart-5 hue) |
| Delivered | green (status-open) |
| Returned | red (priority-urgent) |
| Cancelled | grey (status-closed) |

**Stock level:**
- In stock: normal text
- Low (at or below the product's alert number): amber
- Out: red with a strike-through on the variant chip

**Draft field state:**
- Found: quiet, no badge
- Unsure: amber dot + "Check"
- Missing: red outline + "Ask"

**Money:**
- `৳1,200` with tabular numbers
- profit uses the positive/negative text colours

### Bangla font
Inter has no Bangla letters, so it's paired with **Noto Sans Bengali** (same weights 400/500/600, neutral shapes that sit well next to Inter). Bangla UI text and Bangla chat messages use it automatically. This is to be checked in Figma next to Inter. Hind Siliguri is the backup.

---

## 2. App shell (copied from the internal design system)

```
┌────┬──────────────┬──────────────────────────────────────────────┐
│Rail│ Section menu │ Top bar: Shop switcher · Search ⌘K · 🔔 · 👤   │
│68px│ 200px        ├──────────────────────────────────────────────┤
│dark│ light        │ Page content                                  │
│    │ title +      │                                               │
│ ⌂  │ views with   │                                               │
│ 💬 │ counts       │                                               │
│ 📦 │              │                                               │
│ 🏷 │              │                                               │
│ 👥 │              │                                               │
│ 📈 │              │                                               │
│    │              │                                               │
│ ⚙  │              │                                               │
│ ?  │              │                                               │
└────┴──────────────┴──────────────────────────────────────────────┘
```

**Rail items:**
- Home
- Inbox
- Orders
- Products
- Customers
- Reports
- bottom: Settings, Help

The rail has tooltips, a sliding active indicator, and a green left bar, all as in the internal design system.

**Section menus (the 200px sidebar):**

| Rail item | Section menu views |
|---|---|
| Inbox | (replaced by the chat list, see §3) |
| Orders | **Drafts (n)**, New (n), Packed, Shipped, Delivered, Returned, Cancelled, All orders |
| Products | All products, Low stock (n), Out of stock, Stock in, Import |
| Customers | All customers, Repeat, Risky |
| Reports | Sales & profit, Products, Returns |
| Settings | Shop profile, Delivery & payment, Channels, Team & roles, Order rules, Saved replies |

Count badges work as in the internal design system: a grey pill for team queues, a green pill for "mine".

---

## 3. Screens

⭐ = the first set for the presentation.

### A. Getting started
1. **Sign up / OTP.** Light only, like the internal design system's auth screens.
2. **Shop setup.** Shop name, what you sell (the category fills in size presets).
3. **Home, new user state.** Setup guide card: Add products → Delivery charges → Connect Page → Invite team → Try it. Progress "1 of 5".

### B. Products & stock
4. ⭐ **Products list.** Table: photo, name, price, variant chips (`M 4 · L 5 · XL 1`), total stock, status. The Low stock and Out of stock views come from the section menu.
5. ⭐ **Add / edit product.** Main column: name, description, photos. Price & stock card: price, cost (owner only), a "has sizes/colours" switch that opens a **size × colour grid with a quantity in each cell**, and a low-stock alert number.
6. **Import.** Upload Excel or paste a list → preview table with errors marked → Save.
7. **Stock in.** Pick a product, add quantity per variant and cost per piece, plus an optional supplier note. History list below.

### C. Settings
8. **Delivery & payment.** Area rows (Inside Dhaka ৳__, Outside Dhaka ৳__, custom areas). Payment: COD, bKash advance.
9. **Channels.** Facebook Page and WhatsApp cards with status (Connected / Reconnect needed).
10. **Team & roles.** Invite an Agent or Manager. **Order rules:** "Owner approves orders from new agents / risky customers" (off by default).

### D. Inbox (the main screen)
11. ⭐ **Inbox.** the internal design system's ticket page, changed for fast chat:

```
┌────┬──────────────┬───────────────────────────────┬──┬─────────────────┐
│Rail│ Chat list    │ Conversation                  │  │ Order panel     │
│    │ [Mine|All|..]│ Rima Akter · Messenger · 2m   │✦ │ ✦ Order draft   │
│    │ ● Rima   2m  │                               │👤│   Ready to       │
│    │   Sakib  5m  │ (customer bubbles left,       │📦│   confirm        │
│    │   Nila  12m  │  agent bubbles right in green │  │ Items            │
│    │   ...        │  tint, notes in yellow)       │  │ Customer         │
│    │              │                               │  │ Delivery         │
│    │              │ [Reply | Note]                │  │ Total            │
│    │              │ Type a reply... 📦 Product ✦AI│  │ [Ask] [Confirm]  │
└────┴──────────────┴───────────────────────────────┴──┴─────────────────┘
 68     320                  flexible                 40     320
```

**One change from the internal design system:** in the Inbox, the 200px section menu is replaced by a 320px chat list, because agents switch chats every few seconds. The views (Mine / Unassigned / All / Closed) become tabs at the top of the list.

**Chat list row:**
- avatar, name, channel icon, last message, time, unread dot
- a small "Draft ready" or "Needs info" chip when a draft exists

**Right panel tabs** (thin icon rail, as in the internal design system):
- ✦ Order (default)
- 👤 Customer (past orders, returns, total spent)
- 📦 Products (search stock, send a product card into the chat)

**Order panel states** (each one its own Figma frame):

| State | What it shows |
|---|---|
| a. No draft yet | "Just questions so far." Plus "Start an order yourself" |
| b. Draft needs info | Problem fields marked. "Ask for missing info" fills the composer with a ready question |
| c. Draft ready | All quiet. Primary button **Confirm order** |
| d. Confirmed | Panel becomes "Order #1023 · New", with status, a link to the order, and the confirmation message that was sent |

**Trust detail:** hovering a draft field highlights the chat message it came from ("from Rima's message, 10:42").

**Composer:**
- Reply / Note tabs
- "📦 Product" inserts a product card (photo, name, price, sizes in stock)
- ✦ AI writes a reply draft (same as the internal design system's AI button)

### E. Orders
12. ⭐ **Orders list.** Table: order no., customer, items, total, status, risk badge, channel, agent, time. The section menu filters by status. Bulk action: Mark packed.
13. ⭐ **Order detail.** the internal design system's ticket layout: the center column has items, customer, delivery and payment, and a timeline (created from chat → confirmed by agent → packed → shipped with tracking ID). The right panel has a status select, assignee and tags. **Return popup:** each item gets "Back to stock" or "Damaged", the return charge is pre-filled from the area, plus a note.

### F. Customers
14. **Customers list.** Name, phone, orders, total spent, returns, last order, risk.
15. **Customer detail.** Orders, returns, addresses, chats.

### G. Home
16. ⭐ **Dashboard.** the internal design system's dashboard pattern.
- **Four stat cards:**
  - Orders today
  - Sales today
  - Profit today (owner only)
  - To pack
- **Below the cards:**
  - Drafts waiting
  - Low stock list
  - Sales vs profit chart (7 / 30 days)
  - Top products
  - Return rate

---

## 4. States every screen must cover

- **Empty:** no products yet → points to setup. No chats yet → "Message your Page to try it".
- **AI failed:** the draft panel shows the same form empty, with "Fill it yourself". Nothing blocks the agent.
- **Stock conflict:** the last piece was taken by another agent while drafting → inline warning on Confirm, plus the remaining options.
- **24-hour window closed:** the composer is disabled with one plain line explaining why.
- **Channel disconnected:** a banner at the top with a "Reconnect" button.
- **Customer phone missing** (WhatsApp username): the phone field is marked Missing and "Ask" fills the composer.
- **Agent role:** cost and profit are hidden everywhere.

---

## 5. Copy and tone

The tone follows the internal design system's voice:
- short, plain, human
- say what happens, not how it works
- buttons say the result: "Confirm order", "Ask for missing info", "Back to stock"

Demo data uses fictional shops and people ("Nokshi Fashion", "Rima Akter").

---

## 6. Figma file structure

1. **Foundations:** colours (the internal design system tokens + new ones), type (Inter + Noto Sans Bengali), icons, radius, spacing
2. **Components:**
   - rail, section menu, top bar
   - stat card, table row, status badge, stock chip
   - draft field (3 states), product card, composer, chat bubble, return popup
3. **Screens ⭐ first:** Home · Inbox (states b, c, d) · Orders list · Order detail + return popup · Products list · Add product
4. **Remaining screens**

Desktop frames are 1440 × 900. The phone versions of Home, Orders and Order detail come later.

---

## 7. Open decisions

1. UI language shown in the Figma frames (English or Bangla).
2. Whether to accept the Inbox change (chat list replaces the section menu).
