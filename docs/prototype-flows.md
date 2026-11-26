# beboshaMate: How the Prototype Flows Work

This explains two flows in the Figma prototype, screen by screen:

- **Flow 2 · Chat → order:** how a customer chat becomes a confirmed order.
- **Flow 3 · After the order:** pack, ship, deliver, return and cancel.

Screen numbers (16, 17, 23b...) match the frame names in Figma.

**Figma file:** https://www.figma.com/design/ic628HdJkppt7uT8j6OfP0/BeboshaMate

## How to open it

1. Open the Figma file and go to the **"▶ Prototype"** page.
2. Press **Present** (the ▶ button, top right).
3. Open the flows menu and pick a flow.

Tip: click on an empty area and Figma flashes **blue boxes** on everything you can click.

## The demo story

The shop is **Nokshi Fashion**. The owner is **Karim**. The agents (moderators) are **Mitu** and **Rafi**.

- **Rima** orders **Black Cotton Panjabi, XL × 2** for **৳2,470**. This becomes order **#1023**. Stock of Black XL goes **3 → 1**.
- **Sakib** wants the same item at the same time, but only 1 is left.
- **Tanvir's** parcel (#1019) comes back. The item goes back to stock and the loss is recorded.

---

## Flow 2 · Chat → order

The main idea: **the team chats normally, AI fills the order form on the right side, and a person confirms it.**

### The path: 5 clicks

| Step | Screen | What you see | What to click | What it means |
|---|---|---|---|---|
| 1 | **16** Customer asking | Rima asks "black panjabi XL ache?". The agent checks stock in the right panel (XL: 3) and sends a product card. Right side: "No order yet". | **Send** (green, bottom of the chat) | Time skips ahead: Rima replies |
| 2 | **17** Draft needs info | Rima wrote "2 ta nibo", her phone and "mirpur". The **Order draft** appears on the right by itself. Name: red **Ask**. Address: amber **Check**. **Confirm is locked.** The reply box already holds a question AI wrote. | **Send** (or **Ask for missing info**) | The agent sends the question to Rima |
| 3 | **18** Draft ready | Rima sends her name and full address. Every field is now ✓. The message each detail came from is highlighted, so the agent can see AI made nothing up. | **Confirm order** (right panel) | **This is the moment the order is created** |
| 4 | **19** Order confirmed | Right side: **Order #1023**. Stock 3 → 1 for the whole team. The full order summary was sent to Rima automatically. | **Rima's row** in the chat list | Time skips ahead: Rima replies |
| 5 | **19b** Customer asks a change | Rima says "size L hobe, XL na". AI shows **XL → L**, and stock fixes itself (XL 1 → 3, L 5 → 3). | **Update order** | Opens the order page (22). Rima gets the updated summary |

### Why the customer gets a summary (screen 19)

After Confirm, the customer gets the full order: product, size, name, phone, address and total. It ends with "Kono bhul thakle ei chat e reply korun". So the customer, the agent and the owner all see the same details. If something is wrong, the customer just replies, and screen 19b shows what happens next.

### Side path: why Sakib's chat is there (screen 20)

Sakib's chat shows a real danger: **two agents selling the same last piece.**

- Mitu is chatting with **Rima**, and Rafi is chatting with **Sakib**, at the same time.
- Both want **Black Panjabi XL × 2**, but only **3** are in stock.
- Mitu confirms Rima's order first (screen 19), so stock drops **3 → 1**.
- In Sakib's chat (screen **20**), the draft turns red right away: **"Only 1 Black XL left"**. Confirm is locked. Rafi picks one of 3 options: ask Sakib, send 1 piece, or switch to size L.

**Why it matters:** with Excel or a notebook, both agents would say "ache", and one customer would get nothing. Because stock is shared live, the app catches it. This is the proof for "nobody can sell the same last piece twice."

**How to see it:** on screens 16 to 19, click **Sakib's row** in the chat list.

### Other side path

On screen 19, click **"Stock updated"** → screen **24**. The product's stock history shows **"−2 · Order #1023"**, with the note "Nobody typed this".

### In one line

**Customer chats (16) → the draft builds itself on the right (17) → missing info gets asked and filled in (18) → agent taps Confirm order (19) → customer gets the summary and can correct it (19b).**

---

## Flow 3 · After the order

It starts at screen **21** (Orders list). From there the story splits into 4 paths.

### Path A: everything goes well (pack → ship → delivered)

| Step | Screen | What you see | Click |
|---|---|---|---|
| 1 | **21** Orders · New | Orders the agents confirmed from chats. #1023 (Rima) is at the top. Tanvir's row is red: **"Returned 2 of 3 · call first"**. | **Open** on the #1023 row |
| 2 | **22** Order #1023 | Items, total ৳2,470, cash on delivery. The **timeline** tells the order's story: Rima messaged → AI made the draft → Mitu confirmed → stock 3 → 1 → summary sent. The right side shows expected profit ৳800 (owner only). | **Mark packed** |
| 3 | **23** Mark as shipped | Status is now **Packed**. Pick the courier (Steadfast) and type the tracking ID. Rima gets the tracking number on Messenger automatically. | **Mark shipped** → back to the list (21) |
| 4 | **21** → **Delivered** (left menu) | Time skips ahead: the parcel reached Rima. | |
| 5 | **23b** Delivered · money received | Where the ৳2,470 went, and the final real profit (see below). | |

#### Screen 23b in detail

**Where the money went:**

| | Amount |
|---|---|
| Rima paid the rider (cash on delivery) | ৳2,470 |
| Courier delivery fee (Inside Dhaka) | −৳70 |
| COD fee (1%) | −৳25 |
| **Steadfast sent the shop** | **৳2,375** |

**Final real profit:**

| | Amount |
|---|---|
| Sale (2 × ৳1,200) | ৳2,400 |
| Product cost (2 × ৳800) | −৳1,600 |
| COD fee | −৳25 |
| **Final real profit** | **৳775** |

Expected profit was ৳800. The ৳25 COD fee is the only difference. The ৳70 delivery charge Rima paid went straight to the courier, so it is not the shop's money.

The **timeline** now runs all the way: messaged → AI draft → confirmed → packed → shipped → delivered → money received. In v1, the owner (Karim) marks "money received" when the courier payout lands. Matching payouts automatically comes later.

### Path B: the parcel comes back (return)

| Step | Screen | What you see | Click |
|---|---|---|---|
| 1 | **21** → **Shipped** (left menu) | | |
| 2 | **25** Parcel came back · #1019 | Tanvir refused the parcel at the door. Choose **Back to stock** or **Damaged**. The return charge ৳60 is filled in from settings. A box shows what will happen: stock 5 → 6, loss −৳160, Tanvir marked risky. | **Mark returned** |
| 3 | **26** Order #1019 · Returned | **The real loss is clear: −৳160** (delivery ৳100 + return ৳60). The item is back in stock, so there is no loss on the item itself. The timeline adds "Came back" and "Tanvir marked risky". | **Tanvir Ahmed** (customer card) |
| 4 | **28** Risky customer | 3 orders, 2 returned, −৳320 lost. **Next time Tanvir orders, the draft asks him to pay the delivery charge in advance by bKash.** | |

### Path C: the order is cancelled (before shipping)

| Step | Screen | What you see | Click |
|---|---|---|---|
| 1 | **22** Order #1023 | | **Cancel order** |
| 2 | **27** Cancel popup | Pick a reason. **Stock goes back: XL 1 → 3**, so Sakib's waiting draft can use it. A message to Rima is ready. | **Cancel order** → list, or **Keep order** → back |

### Path D: the owner's view

**29 · Home:** everything above, added up. 12 orders, ৳21,400 sales, **৳5,860 real profit** (after cost, delivery and returns), 7 to pack, 3 returns. The **"Needs you now"** buttons jump straight to the right screen.

### In one line

**Order arrives (21) → owner opens it (22) → pack and ship, tracking goes to the customer (23) → delivered, money received, real profit shown (23b) → if it comes back: back to stock, loss recorded, customer marked risky (25 → 26 → 28) → if cancelled: stock goes back (27) → Home shows real profit (29).**

---

## Where does the tracking ID come from?

A **tracking ID** (also called a consignment ID) is the number the courier gives each parcel, like `SF-8823411`. The customer uses it to see where the parcel is.

**Now (v1):**

1. The owner or agent books the parcel on the **courier's own website or app** (Steadfast, Pathao, RedX). They type the customer's name, phone, address and the COD amount.
2. The courier gives back a tracking ID.
3. They paste that ID on screen **23** and tap **Mark shipped**.
4. Rima gets the tracking number on Messenger automatically.

Example: Karim opens the Steadfast merchant panel, creates a parcel for Rima with COD ৳2,470, gets `SF-8823411`, and pastes it into beboshaMate.

**Later:** Steadfast and Pathao have official APIs (a way for our app to talk to their system directly). With that, the app books the parcel itself, the tracking ID comes back on its own, and "Delivered" or "Returned" can update by itself. This is not in v1.

---

## Known gaps in the prototype

- The screens are static pictures. After "Mark shipped", the Orders list still shows #1023 as New. In the real app it would move to the Shipped tab.
- Some clicks skip time (for example pressing Send on screen 16 jumps to Rima's reply). In the real app these happen when the customer actually replies.
