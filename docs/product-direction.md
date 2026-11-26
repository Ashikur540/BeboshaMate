# beboshaMate: Product Direction

**Status:** Locked on 26 Nov 2026. This replaces the direction in `bangladesh_order_management_saas_product_brief.md` wherever the two disagree.

## The product in one line

**The team chats from one inbox. AI prepares the order beside the chat. One tap confirms it. Stock, delivery, returns and profit run behind it.**

It works like a support helpdesk, but every chat can turn into an order.

## What makes it different

Chat tools replace your team with a bot. We give your team an AI assistant, then carry every order through stock, returns and real profit. The full evidence, competitor tables and sources are in `docs/research-and-differentiation.md`.

## Who it is for

Small and medium Bangladeshi sellers who take orders through Facebook Page Messenger and WhatsApp Business. Usually there's an owner or manager plus one or more moderators (agents) who reply to customers.

## How it works

1. **Products and stock come first.** The seller adds products with sizes, colours, price, cost and stock. Agents need this to answer "XL ache?". Drafts need it to match products.
2. **One inbox.** Every connected Page and WhatsApp number shows up in one place. Agents reply from our app, and the replies go out through Messenger or WhatsApp. Replies sent from the Page inbox or the phone also show up here.
3. **AI draft beside the chat.** AI reads the whole recent chat plus the product and stock list, and fills a draft order: product, size, quantity, name, phone, address, area and delivery charge. Each field is marked as found, unsure or missing. AI never makes up missing details. There's one draft per conversation, and it updates as new messages arrive.
4. **One tap to confirm.** The agent checks the draft, asks the customer for anything missing (from the same screen), and confirms. Stock goes down right away for everyone on the team.
5. **Order processing.** New → Packed → Shipped → Delivered, or Returned or Cancelled. A return or cancel puts the stock back, unless the item is marked damaged. A return also records the return charge.
6. **Numbers the owner can trust.** Sales, real profit (after cost, delivery and returns), low stock, and orders waiting to ship.

## Approaches we considered

| Approach | Why it was not chosen |
|---|---|
| AI chat bot that sells for you (like OmniConva) | OmniConva is already live and ahead. Many sellers do not want a bot talking to customers. |
| Simple khata + stock app (like Hishabee) | Crowded and free. No edge. |
| Copy-paste the chat into an order form | Still manual for every order. Breaks when many customers message at once. Kept only as a backup for channels we can't connect (personal WhatsApp, phone calls). |
| Order first, products later (no stock setup) | You can't answer "do you have XL?" or stop overselling without stock. Rejected. |
| **Inbox in front, AI draft in the middle, order system behind** | **Chosen.** The team keeps chatting naturally, the paperwork is automatic, and stock stays correct. |

## Goals

- Agents spend seconds per order, not minutes.
- No order is lost when many customers message at once.
- Nobody on the team can sell the same last item twice.
- The owner always knows stock, orders to ship, and real profit.

## Not in the first version

Chat bot that replies by itself, storefront or website builder, full accounting, wallet or mobile top-up, personal WhatsApp (no official API), Facebook comments, Instagram (later), courier API booking (later), matching courier payouts to orders (later).

## Constraints

- Meta rules: a registered business, Business Verification and App Review are needed before real sellers can connect. Until then we build and demo with our own test Page in development mode.
- Messenger and WhatsApp allow free replies within 24 hours of the customer's last message. After that the rules are stricter.
- The inbox is the hardest part to build. Start with Messenger text and photos.
- AI accuracy on real Banglish chats is the biggest unknown and must be tested with real chats.

## Decisions

- **Who confirms an order:** the agent (decided 26 Nov 2026). Stock is held the moment the agent confirms. Optional setting: the owner can require their own approval for new agents or risky customers.
- **Roles:** Owner/Manager sees everything. An Agent chats and handles orders but can't see cost or profit.

## User journey

**Owner, first day:**
1. Sign up (phone + OTP) → shop name, what they sell (the category fills in size presets).
2. Add products and stock (one by one, Excel, or paste a list for AI to read). This is required.
3. Delivery charges and payment method (COD default, bKash advance optional).
4. Connect a Facebook Page (WhatsApp later).
5. Invite team (Agent or Manager).
6. Try it: message their own Page → see the chat and the draft appear.

A setup checklist stays on Home until all of these are done.

**Agent, daily:** Inbox → reply → send a product card from stock → the draft fills itself → ask the customer for anything missing → Confirm → stock drops for the whole team → the customer gets a confirmation automatically.

**Owner, daily:** Home (today's orders, sales, profit, to pack, low stock) → Orders board: New → Packed → Shipped (tracking ID) → Delivered, Returned or Cancelled. A risky-customer badge means "call first". A return asks whether the item goes back to stock or is damaged.

**Growing:** Stock in from suppliers (with cost), low-stock alerts, reports, more Pages and agents. Later: courier booking, payout matching, Instagram.

## Next steps

1. ~~User journey~~ (done)
2. Screen list
3. Figma design
