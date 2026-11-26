# Business Order Management SaaS for Bangladesh

## Product Story, Problem, Vision, Technical Feasibility, and Initial Plan

**Document status:** Discussion draft\
**Last updated:** 26 November 2026\
**Purpose:** A shared product brief to discuss, challenge, and refine
with Claude before committing to implementation.

------------------------------------------------------------------------

## 1. Executive Summary

We are exploring a lightweight order-management and sales-tracking SaaS
for small and medium-sized businesses in Bangladesh.

The initial target users are social-commerce and F-commerce sellers who
receive orders through Facebook Pages, Messenger, WhatsApp, Instagram,
and similar channels. We may later expand to small offline businesses
that currently maintain sales records in notebooks, spreadsheets, or
simple accounting apps.

The core problem is not that these businesses lack a place to store
orders. The deeper problem is that their order information starts in
scattered conversations and then has to be manually copied into another
system. That creates repetitive work, missed details, inconsistent
records, and little visibility into business performance.

Our initial idea was a simple order-management tool where a seller
manually adds orders, while the system gradually remembers products and
customers and provides sales analytics. After discussing the idea
further, we identified a major weakness: **asking sellers to manually
enter every order into yet another app may not be compelling enough in
an era where messaging platforms and automation already exist.**

So the product direction should evolve from:

> Manual Order Entry → Product Memory → Analytics

towards:

> **Order Capture → Smart Order Draft → Product and Customer Memory →
> Order Management → Business Insights**

Manual order entry remains available as a fallback. The product should
reduce repetitive work by capturing order-related information from
connected channels, extracting structured details, and presenting a
draft that the seller can review and confirm.

The first technical proof of concept (POC) should focus on one channel,
most likely Facebook Page Messenger. A Meta webhook can deliver Page
messaging events to our backend. Our backend can store the event,
extract the message and sender information, identify possible order
intent, and create a draft order using rules, AI, or a hybrid parser.

The system should not automatically turn every interpreted message into
a confirmed order. Initially, the merchant should review, edit, confirm,
or ignore each draft.

------------------------------------------------------------------------

## 2. The Problem We Want to Solve

### 2.1 Current workflow

A typical small social-commerce seller may receive customer messages
throughout the day:

-   A customer asks about a product.
-   The customer asks for a price, size, colour, or availability.
-   The customer confirms that they want to buy.
-   The customer shares their name, phone number, and delivery address.
-   The seller manually copies the details into a notebook, spreadsheet,
    or another order-management tool.
-   The seller later updates the order status and checks sales manually.

A seller may receive only 5--10 orders per day, but the process is still
fragmented. They may use:

-   Facebook Page inbox or Messenger
-   WhatsApp
-   Instagram DMs
-   Excel or Google Sheets
-   Tally Khata or another simple accounting app
-   Paper notebooks
-   Personal memory

The seller does not necessarily want a complete e-commerce platform.
They may not need a storefront, custom domain, hosting, product
catalogue setup, warehouse management, or a complicated inventory
system.

They primarily need a simple way to keep track of orders and understand
how their business is doing.

### 2.2 Key pain points

1.  **Repeated data entry:** Order details are copied from chat
    conversations into another place.
2.  **Scattered customer information:** Customer details and previous
    purchases are spread across conversations and records.
3.  **Missed or incomplete orders:** Important information can be
    overlooked in busy inboxes.
4.  **No consistent product history:** Sellers may write the same
    product name in different ways.
5.  **Weak business visibility:** It is difficult to quickly answer
    questions such as:
    -   How many orders did I receive today?
    -   How much did I sell this week?
    -   Which products are selling most?
    -   Which orders are pending?
    -   Which customers order repeatedly?
6.  **Manual reporting:** Sellers have to calculate totals or search
    through old records.
7.  **Operational friction:** A complicated system with mandatory
    product, inventory, or catalogue setup may be too much work for a
    small seller.

### 2.3 The problem statement

> Small businesses that receive orders through conversations need a
> simple system that captures order information from those
> conversations, helps them manage the resulting orders, and gives them
> useful business records without forcing them to set up and maintain a
> complicated e-commerce or inventory platform.

------------------------------------------------------------------------

## 3. Target Users and Initial Market

### 3.1 Initial target segment

Start with Bangladesh-based small and medium social-commerce sellers,
especially businesses that:

-   Sell through Facebook Pages and Messenger.
-   Receive orders through WhatsApp or Instagram.
-   Handle around 5--10 orders per day, with room to support larger
    volumes later.
-   Currently use spreadsheets, notebooks, or basic apps to record
    orders.
-   Do not need a full e-commerce website to operate.
-   Have recurring products and customers.
-   Want to save time and maintain better order records.

Possible categories include:

-   Clothing and fashion
-   Panjabi, T-shirts, and other apparel
-   Cosmetics and beauty products
-   Jewellery and accessories
-   Home and lifestyle products
-   Food businesses, if the workflow fits

These are hypotheses, not confirmed market research findings. We need to
interview actual sellers before deciding which segment to serve first.

### 3.2 A second potential segment

Small offline businesses may also benefit from lightweight order and
sales tracking. However, we should not target every type of business in
the first release.

The first version should focus on one clear workflow and one reachable
customer segment. Social-commerce sellers are a promising starting point
because their order conversations already happen in digital channels.

### 3.3 What we are not trying to build initially

We are not initially trying to build:

-   A full e-commerce website builder
-   A marketplace
-   A complete accounting or ERP system
-   A full warehouse or inventory management platform
-   A courier company or delivery network
-   A chatbot that independently handles every customer conversation
-   A general-purpose CRM with complex sales pipelines

We should resist feature expansion until the core order-capture workflow
is validated.

------------------------------------------------------------------------

## 4. Product Vision

### 4.1 Product promise

**Help small businesses capture, manage, and understand their orders
with less repetitive work.**

The product should feel like a simple business assistant rather than a
complex business-management suite.

### 4.2 Core product flow

The intended high-level workflow is:

1.  A customer sends a message through a connected channel.
2.  The platform receives the relevant event.
3.  The backend stores the original event and message.
4.  The system identifies whether the message may contain an order or
    order update.
5.  A parser extracts relevant information.
6.  The system matches mentioned products and customers against existing
    records.
7.  A draft order is created with confidence and missing-field
    indicators.
8.  The merchant reviews, edits, confirms, or ignores the draft.
9.  Confirmed orders appear in the order-management dashboard.
10. The system updates customer and product history and business
    analytics.

Manual quick-add should remain available for orders received by phone,
in person, or through channels that are not integrated.

### 4.3 Product principles

-   **Capture first:** Reduce the effort required to get order
    information into the system.
-   **Merchant stays in control:** AI suggestions are not automatically
    treated as confirmed business records.
-   **No forced catalogue setup:** A seller can start by adding an
    order. Product records can be created or learned from orders.
-   **Simple by default:** Show the most important information first.
-   **Useful without AI:** Manual entry and deterministic rules should
    keep the product usable if AI is unavailable.
-   **Bangladesh-first:** Consider Bangla, Banglish, local phone
    numbers, addresses, currency, and seller workflows.
-   **Incremental automation:** Start with draft suggestions, then
    automate only after reliability and user trust are demonstrated.

------------------------------------------------------------------------

## 5. Core Product Concepts

### 5.1 Order capture

Order capture is the entry point. The product should support multiple
sources over time:

-   Facebook Page Messenger
-   WhatsApp Business
-   Instagram messaging
-   Copy-and-paste message input
-   Voice input
-   Manual quick-add
-   API or webhook integrations

These channels will not all be equally easy to integrate. Each platform
has its own API, permission, review, policy, and technical requirements.

For the first POC, focus on Facebook Page Messenger only.

### 5.2 Smart order draft

A message may contain incomplete or informal information, for example:

> "আপু ওই কালো panjabi টা দুইটা দেন, আগেরবার যেটা 1200 ছিল"

The system may extract:

-   Intent: possible order
-   Product reference: black panjabi
-   Quantity: 2
-   Possible unit price: 1200 BDT
-   Customer: identified from the messaging sender, if possible
-   Missing fields: size, delivery address, phone number, confirmation,
    or other required details

The system should not invent missing information. It should show what it
knows and what needs confirmation.

Example draft:

  Field          Extracted value
  -------------- ------------------------------------------------------
  Customer       Existing Messenger customer, if matched
  Product        Black Panjabi, suggested match
  Quantity       2
  Unit price     ৳1,200, suggested from message or product history
  Total          ৳2,400, calculated from confirmed quantity and price
  Source         Facebook Messenger
  Status         Draft
  Needs review   Product match and any missing details

The price in this example is illustrative. A parser should not assume
that an old price is still valid unless the seller's rules or
confirmation support it.

### 5.3 Product memory without mandatory catalogue setup

The seller should not have to create a full catalogue before recording
the first order.

Possible workflow:

1.  Seller receives an order for a product not yet in the system.
2.  The seller confirms the draft and adds or corrects the product name,
    price, variant, and other relevant information.
3.  The system creates or updates a product record.
4.  When a similar product is mentioned later, the system suggests the
    existing product.
5.  The seller confirms the match or selects a different product.

Product matching should use more than exact text matching. Product
aliases, variants, seller-specific names, and historical order data may
help.

However, product matching must be transparent. If two products are
similar, the system should ask the merchant instead of silently choosing
the wrong one.

### 5.4 Customer memory

A customer record can be linked to a channel-specific identity.

For example, a Messenger customer ID is not automatically the same thing
as a phone number or a WhatsApp identity. The system should keep channel
identities separate and allow the merchant to link them when
appropriate.

Useful customer history may include:

-   Name, if provided
-   Phone number, if provided
-   Delivery addresses
-   Channel identities
-   Previous orders
-   Total purchase amount
-   Last order date
-   Merchant notes

Do not assume that a messaging platform provides a customer's phone
number or real-world identity. The merchant may need to collect and
confirm those details.

### 5.5 Order management

The first useful order-management capabilities may include:

-   Order list
-   Search and filters
-   Draft, confirmed, processing, shipped, delivered, cancelled, and
    returned statuses
-   Order details
-   Customer information
-   Product and variant details
-   Quantity and unit price
-   Delivery charge and discount, if applicable
-   Notes
-   Order source
-   Created and updated timestamps
-   Manual order creation and editing

The exact status model should be validated with sellers. Avoid adding
too many statuses before understanding their workflow.

### 5.6 Business insights

Start with simple, trustworthy metrics:

-   Orders today
-   Confirmed sales today
-   Pending orders
-   Cancelled orders
-   Sales by day or week
-   Best-selling products
-   Repeat customers
-   Order status breakdown

We must define what "sales" means. For example, an order's total value
is not necessarily revenue received or profit. A future version may
track payment status, delivery cost, product cost, expenses, and profit,
but the MVP should not imply that order value equals profit.

### 5.7 Manual quick-add

Manual entry is still necessary for:

-   Phone orders
-   Walk-in customers
-   Orders from unsupported platforms
-   Historical records
-   Cases where the seller prefers manual control

It should be fast and should not require a long setup process.

------------------------------------------------------------------------

## 6. Why Webhooks Make the Automation Possible

A webhook is a way for one platform to notify another system when an
event happens.

For our use case:

-   A customer sends a message to a connected Facebook Page.
-   Meta sends a messaging event to our configured webhook URL.
-   Our backend receives an HTTP request containing event data.
-   Our backend validates and processes the event.
-   Our application decides whether the message may represent an order.

**Important:** A webhook does not return a ready-made order to our
application. Meta sends an HTTP request containing an event payload. We
must extract and interpret the relevant data ourselves.

### 6.1 Conceptual architecture

``` text
Customer
   |
   | Sends a message
   v
Facebook Page / Messenger
   |
   | Meta webhook event (HTTP POST)
   v
Our public HTTPS webhook endpoint
   |
   v
Webhook validation and event ingestion
   |
   +--> Store raw event
   |
   +--> Extract message, sender, Page, timestamp
   |
   +--> Save conversation/message
   |
   v
Order-intent detection
   |
   v
Rules / AI / Hybrid extraction
   |
   v
Product and customer matching
   |
   v
Draft order
   |
   v
Merchant reviews and confirms
   |
   v
Order management + analytics
```

### 6.2 What does the webhook send?

A webhook request is an HTTP POST to our server. A simplified conceptual
Messenger event may look like this:

``` json
{
  "object": "page",
  "entry": [
    {
      "id": "PAGE_ID",
      "time": 1790000000000,
      "messaging": [
        {
          "sender": {
            "id": "CUSTOMER_PAGE_SCOPED_ID"
          },
          "recipient": {
            "id": "PAGE_ID"
          },
          "timestamp": 1790000000000,
          "message": {
            "mid": "MESSAGE_ID",
            "text": "2 ta black panjabi den"
          }
        }
      ]
    }
  ]
}
```

This is an illustrative structure, not a guarantee that every event has
exactly these fields. Actual payloads vary by event type and API
version. We must implement against the current Meta documentation and
test with real events.

Potential fields include:

-   `object`: the subscribed object type, such as a Page
-   `entry`: one or more event entries
-   `entry[].id`: the Page ID
-   `entry[].time`: event time
-   `messaging[]`: messaging events
-   `sender.id`: the sender's Page-scoped ID
-   `recipient.id`: the receiving Page ID
-   `message.mid`: message identifier
-   `message.text`: text content, when the event contains text

Not every event contains `message.text`. Attachments, postbacks,
delivery receipts, read events, and other event types need separate
handling.

### 6.3 What does the webhook endpoint return?

There are two different HTTP interactions to understand.

**A. Webhook subscription verification**

When configuring a webhook, Meta performs a verification request to our
callback URL. Our endpoint must validate the verification token and
respond with the supplied challenge value when valid.

Conceptually:

``` text
Meta -> GET /webhooks/meta?
       hub.mode=subscribe
       hub.verify_token=OUR_VERIFY_TOKEN
       hub.challenge=CHALLENGE_VALUE

Our server:
- Checks hub.mode
- Compares hub.verify_token with our configured token
- If valid, responds with hub.challenge
- If invalid, rejects the request
```

The challenge response proves that we control the callback endpoint.

**B. Actual event delivery**

When a subscribed event occurs, Meta sends an HTTP POST containing the
event payload.

Our endpoint should:

1.  Verify the request's authenticity using the mechanism required by
    Meta, including signature validation where applicable.
2.  Parse the request body.
3.  Persist the event or enqueue it for processing.
4.  Return a successful HTTP response promptly.

The response to the POST is generally an acknowledgement that we
received the event. It is not the extracted order. The actual order
processing happens in our backend after receiving the event.

We should confirm the exact current verification and signature
requirements for the selected Graph API version before implementation.

### 6.4 Extracting data in the backend

A simplified Node.js example:

``` js
function extractMessengerEvent(body) {
  const entry = body.entry?.[0];
  const event = entry?.messaging?.[0];

  if (!event) {
    return null;
  }

  return {
    pageId: entry.id ?? event.recipient?.id ?? null,
    customerPageScopedId: event.sender?.id ?? null,
    messageId: event.message?.mid ?? null,
    text: event.message?.text ?? null,
    timestamp: event.timestamp ?? entry.time ?? null,
    rawEvent: event,
  };
}
```

This is only a minimal example. Production code must iterate through
every `entry` and every event in `messaging`, handle different event
types, validate input, and avoid assuming that the first entry is the
only one.

### 6.5 Raw event storage

We should preserve the original event for debugging, replay, and future
parser improvements.

Possible table:

``` text
webhook_events
--------------
id
merchant_id
channel
external_page_id
event_type
external_event_id
payload_json
received_at
processed_at
processing_status
error_message
```

The exact schema will depend on the database and architecture.

Important considerations:

-   Avoid processing the same event more than once.
-   Use message/event IDs for deduplication when available.
-   Keep raw payload access restricted.
-   Define a retention policy.
-   Do not log access tokens or secrets.
-   Consider privacy and platform data-use requirements.

------------------------------------------------------------------------

## 7. Facebook Page Messenger Integration: Expected Flow

### 7.1 Merchant connection flow

The merchant should connect their own Facebook Page to our SaaS through
an authorized Meta flow.

At a high level:

1.  The merchant signs in to our SaaS.
2.  They choose "Connect Facebook Page".
3.  They are redirected through Meta authorization.
4.  They grant the permissions required by the integration.
5.  Our backend receives and securely stores the relevant authorization
    data.
6.  The merchant selects or confirms the Page.
7.  Our backend subscribes the Page to the required webhook events.
8.  Incoming events for that Page can then be delivered to our webhook,
    subject to Meta's permissions, review, and platform requirements.

We must not ask merchants to paste their personal Facebook password into
our product.

### 7.2 Page access and permissions

Messenger Platform integrations generally involve a Facebook Page, a
Meta app, Page authorization, access tokens, and permissions.

The exact permissions, access level, app review, business verification,
and testing requirements depend on the features we request and the
current Meta platform policies.

We should distinguish between:

-   Testing with a Page and app roles that we control.
-   Running in development mode.
-   Supporting real external merchants in production.

A POC may work with our own test Page but that does not prove that the
product is ready for public onboarding.

Also, this integration is for supported Page messaging surfaces. It does
not mean we can freely read every user's personal Messenger inbox or
private conversations.

### 7.3 Sending a reply

Receiving messages and sending messages are separate capabilities.

If we later want to send replies through the connected Page, we would
use the relevant Messenger Send API with the required Page access token
and recipient identifier.

A simplified request shape may look like:

``` http
POST /{PAGE_ID}/messages
```

``` json
{
  "recipient": {
    "id": "CUSTOMER_PAGE_SCOPED_ID"
  },
  "message": {
    "text": "আপনার অর্ডারটি পেয়েছি।"
  }
}
```

The actual endpoint version, token, permissions, recipient rules, and
messaging window policies must be checked against current Meta
documentation before implementation.

For the first POC, sending replies is not required. Receiving and
processing messages is enough to validate the core idea.

------------------------------------------------------------------------

## 8. Rules vs AI vs Hybrid Parsing

A webhook only transports event data. It does not understand the meaning
of the message.

We need a separate processing layer to interpret the message.

### 8.1 Rules-based parsing

Rules can handle predictable formats, such as:

-   `2 ta black panjabi`
-   `quantity: 2`
-   `size L`
-   Known product aliases
-   Known phone-number patterns

Advantages:

-   Predictable
-   Easier to test
-   Lower cost
-   No external AI dependency

Limitations:

-   Breaks with varied wording
-   Difficult to support Bangla, Banglish, typos, and conversational
    context comprehensively
-   Can become a large collection of fragile conditions

### 8.2 AI-based extraction

An AI model can interpret less structured messages, including Bangla,
Banglish, abbreviations, and conversational references.

Example message:

> "আপু ওই কালো panjabi টা দুইটা দেন, আগেরবার যেটা 1200 ছিল"

A model may produce structured output:

``` json
{
  "intent": "possible_order",
  "items": [
    {
      "product_reference": "কালো panjabi",
      "quantity": 2,
      "unit_price_mentioned": 1200
    }
  ],
  "missing_fields": [
    "size",
    "delivery_address",
    "customer_phone"
  ],
  "requires_merchant_review": true
}
```

This is an example of the desired output contract, not a claim that
every model will extract it correctly.

### 8.3 Recommended hybrid approach

Use deterministic code for validation and business rules, and use AI
only where language understanding is needed.

``` text
Incoming message
   |
   v
Normalize and validate event
   |
   v
Simple rules and intent checks
   |
   +--> Clearly not an order: store as conversation only
   |
   +--> Predictable order format: deterministic extraction
   |
   +--> Ambiguous natural language: AI extraction
   |
   v
Validate structured output
   |
   v
Match products and customers using our database
   |
   v
Create draft for merchant review
```

AI should be an information extractor, not the final authority over
business records.

### 8.4 What AI should not do

AI should not:

-   Directly write confirmed orders into the database without
    validation.
-   Invent missing customer details.
-   Assume a product match when multiple products are plausible.
-   Treat every message as an order.
-   Assume a mentioned price is the current selling price.
-   Decide payment or delivery status without evidence.
-   Change a customer's saved data without review or clear rules.

### 8.5 Structured output validation

The model should return a constrained schema. Our backend should
validate it before using it.

Potential fields:

``` json
{
  "intent": "possible_order",
  "confidence": 0.91,
  "items": [
    {
      "product_reference": "black panjabi",
      "variant_reference": null,
      "quantity": 2,
      "unit_price_mentioned": 1200
    }
  ],
  "customer_details": {
    "name": null,
    "phone": null,
    "address": null
  },
  "missing_fields": [
    "variant",
    "phone",
    "address"
  ],
  "requires_merchant_review": true
}
```

The confidence value should be treated as a model estimate, not a
guaranteed probability of correctness.

Backend validation should check:

-   Is the intent one of the allowed values?
-   Is quantity a valid positive number?
-   Is the price a valid non-negative amount?
-   Does the product match an existing product?
-   Is the product match ambiguous?
-   Are required fields missing?
-   Does the source event already have a draft?
-   Is the message actually from a customer rather than our own Page?

------------------------------------------------------------------------

## 9. Draft-First Workflow and Merchant Control

The most important safety and trust decision is to create a **draft
order**, not a confirmed order, from an interpreted message.

The merchant should be able to:

-   Confirm
-   Edit
-   Ignore
-   Mark as not an order
-   Link to an existing customer
-   Choose or correct a product
-   Add missing information

This is important because real conversations are messy.

Examples:

-   "দুইটা দেন" may refer to a product discussed several messages
    earlier.
-   "আগেরটার মতো" depends on conversation context.
-   A customer may ask about a product without intending to buy.
-   A seller may discuss a price but not confirm an order.
-   A customer may cancel or change an order in a later message.

The system may eventually support conversation context and order
updates, but the first version should avoid silently converting
uncertain messages into final orders.

------------------------------------------------------------------------

## 10. Suggested MVP Scope

The MVP should prove that the product solves one meaningful workflow,
not attempt to build every feature.

### Phase 0: Customer discovery

Before significant implementation:

-   Interview 10--15 relevant sellers.
-   Ask them to show their current order-recording workflow.
-   Observe how they move from customer message to confirmed order.
-   Ask what information they record.
-   Find out which channels they use most.
-   Ask what they currently dislike about their process.
-   Ask whether they would connect a Facebook Page to a third-party
    SaaS.
-   Ask what level of automation they would trust.
-   Ask whether they would pay for the solution and what they currently
    pay for alternatives.

Do not ask only, "Would you use this?" Observe their actual workflow and
ask for examples.

### Phase 1: Messenger webhook POC

Goal: prove that we can receive and reliably inspect events from a
Facebook Page that we control.

Tasks:

1.  Create a Meta developer app.
2.  Create or use a test Facebook Page.
3.  Configure a public HTTPS webhook endpoint.
4.  Implement webhook verification.
5.  Subscribe to the required messaging event fields.
6.  Send a message to the test Page.
7.  Receive the event in our backend.
8.  Log and inspect the payload safely.
9.  Extract sender ID, Page ID, message ID, timestamp, and text where
    present.
10. Handle multiple events and non-text event types.
11. Add basic deduplication.
12. Document the permissions and setup limitations.

**Success criteria:** A message sent to our test Page reliably appears
in our backend with the correct sender, Page, message ID, and text when
the event contains text.

Do not add AI before this works.

### Phase 2: Basic order-management app

Build the minimum useful business workflow:

-   Merchant authentication
-   Business/workspace setup
-   Manual quick-add order
-   Order list and detail
-   Basic order statuses
-   Customer records
-   Product records created from orders
-   Search and filtering
-   Basic sales/order summary
-   Export, if it proves useful to interviewed sellers

The app should still work if Messenger integration is disconnected.

### Phase 3: Message-to-draft pipeline

Connect the webhook POC to the application:

1.  Persist incoming events.
2.  Save supported messages.
3.  Identify possible order intent.
4.  Extract structured order details using simple rules first.
5.  Add AI for messages that need language understanding.
6.  Match products and customers.
7.  Create draft orders.
8.  Show drafts in a review queue.
9.  Let merchants confirm, edit, or ignore drafts.

**Success criteria:** A seller can send representative test messages to
their connected Page and see useful draft suggestions, while uncertain
cases are clearly marked for review.

### Phase 4: Pilot with real sellers

Run a small pilot with a few sellers.

Measure:

-   Number of incoming messages
-   Number of messages classified as possible orders
-   Number of drafts created
-   Draft acceptance rate
-   Number of edits per draft
-   Incorrect product matches
-   Incorrect quantities or prices
-   Time saved compared with manual entry
-   Number of orders still entered manually
-   Whether sellers continue using the app after the initial trial

Do not use only AI accuracy as the success metric. The actual question
is whether the product reduces the seller's work and improves their
records.

### Phase 5: Improve and expand

Only after validating the first channel and workflow, consider:

-   Better conversation context
-   Order updates and cancellation detection
-   WhatsApp Business integration
-   Instagram messaging integration
-   Voice-based order entry
-   Product aliases and variants
-   Customer merging across channels
-   Payment tracking
-   Delivery and courier integrations
-   Expenses and profit tracking
-   Multi-user access
-   Notifications and reminders
-   More advanced analytics

Each additional channel needs its own feasibility and policy review. Do
not assume that WhatsApp, Instagram, and Messenger expose identical
webhook capabilities or permissions.

------------------------------------------------------------------------

## 11. Initial Technical Architecture

This is a conceptual architecture. The exact stack and service
boundaries should be selected after the POC and team discussion.

``` text
                  +----------------------+
                  | Facebook Page        |
                  | Messenger            |
                  +----------+-----------+
                             |
                             | Webhook event
                             v
                  +----------------------+
                  | Webhook API          |
                  | HTTPS endpoint       |
                  +----------+-----------+
                             |
                             v
                  +----------------------+
                  | Event ingestion      |
                  | Signature validation |
                  | Deduplication        |
                  +----------+-----------+
                             |
                 +-----------+-----------+
                 |                       |
                 v                       v
       +------------------+    +--------------------+
       | Raw event store  |    | Processing queue   |
       +------------------+    +---------+----------+
                                         |
                                         v
                              +----------------------+
                              | Message processor    |
                              +----------+-----------+
                                         |
                                         v
                              +----------------------+
                              | Intent detection     |
                              | Rules / AI           |
                              +----------+-----------+
                                         |
                                         v
                              +----------------------+
                              | Structured extraction|
                              | and validation       |
                              +----------+-----------+
                                         |
                                         v
                              +----------------------+
                              | Product/customer     |
                              | matching             |
                              +----------+-----------+
                                         |
                                         v
                              +----------------------+
                              | Draft order          |
                              +----------+-----------+
                                         |
                                         v
                              +----------------------+
                              | Merchant dashboard  |
                              +----------------------+
```

### 11.1 Why separate event ingestion from processing?

Webhook handlers should be fast and reliable. Heavy AI processing should
not block the webhook response.

A robust flow is:

1.  Receive request.
2.  Verify authenticity.
3.  Persist the event or enqueue it safely.
4.  Return a successful acknowledgement promptly.
5.  Process the event asynchronously.
6.  Record processing results and errors.

A queue is recommended for production reliability, but the first local
POC can be simpler. Do not introduce unnecessary infrastructure before
the basic event flow works.

### 11.2 Possible data entities

Initial domain entities may include:

-   `users`
-   `businesses` or `workspaces`
-   `channel_connections`
-   `channel_customers`
-   `conversations`
-   `messages`
-   `webhook_events`
-   `customers`
-   `customer_channel_identities`
-   `products`
-   `product_aliases`
-   `product_variants`
-   `orders`
-   `order_items`
-   `order_draft_suggestions`
-   `order_status_history`

This is a starting list, not a final database schema. Some entities may
be combined or split depending on the chosen architecture.

### 11.3 Important relationships

-   A business can connect multiple messaging channels.
-   A channel connection belongs to one business.
-   A channel customer belongs to a channel connection.
-   A customer may have multiple channel identities, if the merchant
    links them.
-   A conversation belongs to a channel connection and a channel
    customer.
-   Messages belong to conversations.
-   An order belongs to a business and may be associated with a
    customer.
-   An order has one or more order items.
-   An order draft should reference the source message or event that
    generated it.
-   Products belong to a business, not globally shared across unrelated
    sellers.

### 11.4 Multi-tenancy and data isolation

This is a multi-business SaaS. One seller must never see another
seller's messages, customers, products, or orders.

Every business-owned record should be scoped to the correct
business/workspace. Authorization must be enforced in the backend, not
only by hiding data in the frontend.

Channel tokens and secrets must be encrypted or otherwise stored
securely. They should never be exposed to the browser or written to
logs.

------------------------------------------------------------------------

## 12. Reliability, Security, and Platform Constraints

This product depends on external messaging platforms. Their APIs and
policies are part of our product risk.

We need to plan for:

-   Meta app review and required permissions
-   Page authorization and access-token lifecycle
-   Webhook verification
-   Webhook signature validation
-   Duplicate event delivery
-   Events arriving late or out of order
-   Temporary outages
-   Retry and failure handling
-   API version changes
-   Messaging policies and allowed reply windows
-   User data privacy and retention
-   Merchant disconnection and token revocation
-   Secure tenant isolation

### 12.1 Idempotency

Webhook events may be retried. We must not create duplicate messages or
duplicate draft orders from the same event.

Use an external event/message identifier where available, scoped to the
connected Page or channel. Enforce uniqueness in the database where
appropriate.

### 12.2 Event processing status

Track states such as:

-   received
-   queued
-   processing
-   processed
-   ignored
-   failed

This makes it easier to investigate missing drafts and retry failed
processing.

### 12.3 Privacy

Customer messages may contain personal information such as names, phone
numbers, and addresses.

We should:

-   Store only what the product needs.
-   Restrict access by business/workspace.
-   Avoid exposing raw message payloads unnecessarily.
-   Define data retention and deletion policies.
-   Secure tokens and secrets.
-   Explain to merchants what data is processed.
-   Review Meta's platform terms and applicable privacy obligations
    before launch.

------------------------------------------------------------------------

## 13. Monetization Hypotheses

Pricing should be validated with actual sellers rather than chosen from
assumptions.

Potential models:

### Free or trial tier

-   Limited number of orders
-   Manual order management
-   Basic reporting
-   One channel connection or limited automation, if economically
    feasible

### Paid tier

-   Higher order limits
-   Messaging integrations
-   Smart draft extraction
-   More users
-   Advanced reports
-   Export and operational tools

### Future add-ons

-   Additional channel connections
-   Higher AI processing limits
-   Courier integrations
-   Advanced automation
-   Multi-branch or team features

We need to calculate the cost of AI, infrastructure, messaging
integrations, support, and payment processing before setting prices.

A key pricing question: should merchants pay based on orders, connected
channels, team members, or a combination? This should be tested during
discovery.

------------------------------------------------------------------------

## 14. Product Risks and Open Questions

These questions should be challenged before committing to the product
direction.

### Customer and market questions

1.  Do sellers genuinely feel pain from manually recording orders, or is
    their bigger pain managing conversations, delivery, payment, and
    follow-ups?
2.  Which seller segment has the strongest and most frequent problem?
3.  What tools do they currently use, and why do they continue using
    them?
4.  Would they trust a third-party app with access to their Facebook
    Page?
5.  Would they pay to reduce order-entry work?
6.  Is 5--10 orders per day enough pain to justify a subscription?

### Integration questions

1.  What exact Meta permissions are required for receiving Page
    messages?
2.  What app review and business verification requirements apply to
    production use?
3.  Can the integration support the specific types of Pages and merchant
    accounts our target users have?
4.  What happens when a Page disconnects or a token expires?
5.  Which message types and events can we receive?
6.  What are the current messaging policies and limitations?
7.  Can we support multiple Pages per business?
8.  What is the realistic onboarding friction for a non-technical
    seller?

### Product and AI questions

1.  How much conversation history is needed to interpret messages like
    "আগেরটার মতো দুইটা দেন"?
2.  How should we handle multiple products mentioned in one message?
3.  How do we distinguish an enquiry from an actual order?
4.  What minimum information is required before a draft can be created?
5.  How do we handle product variants, sizes, colours, and changing
    prices?
6.  Should the system create a draft from one message or wait for a
    clear confirmation?
7.  How should sellers correct a bad extraction so the system improves
    safely?

### Business questions

1.  What is the smallest feature set users would pay for?
2.  How much can we spend per order on AI and infrastructure?
3.  What is the expected support burden?
4.  Which integrations are worth maintaining?
5.  What is the best acquisition channel for small Bangladeshi sellers?

------------------------------------------------------------------------

## 15. Suggested Team Approach

We are a two-person team:

-   One developer primarily focused on frontend and MERN technologies.
-   One developer primarily focused on backend technologies, including
    PHP/Python.

The division should be based on ownership, not strict technology
boundaries.

Possible ownership:

**Frontend/product experience** - Seller onboarding - Dashboard and
order-management UI - Draft review experience - Product/customer
screens - UX testing with sellers

**Backend/integration** - Meta app and webhook integration -
Authentication and channel connection - Event ingestion and
persistence - Processing pipeline - Database and tenant isolation -
AI/rules extraction service

**Shared responsibilities** - Customer interviews - Product decisions -
API contracts - End-to-end testing - Deployment and monitoring - Pilot
feedback and prioritization

The first POC should be small enough that both developers understand the
full event flow.

------------------------------------------------------------------------

## 16. Recommended Immediate Plan

Do not start by building a large SaaS dashboard.

### Step 1: Validate the workflow

Talk to 10--15 sellers. Get permission to observe their current order
workflow. Write down exactly what information they copy, where they copy
it, and what they do after an order is recorded.

### Step 2: Prove Meta webhook connectivity

Use a test Page and a Meta developer app. Receive a real message event
on a public HTTPS endpoint. Inspect the actual payload and document the
event variants.

### Step 3: Build a tiny message viewer

Before AI, display incoming messages in a basic internal page with:

-   Page
-   Sender ID
-   Message text
-   Message ID
-   Timestamp
-   Processing status

This proves the connection and creates a foundation for debugging.

### Step 4: Build a manual order workflow

Create the simplest usable order-management flow. Make sure sellers can
create, edit, search, and update orders without the integration.

### Step 5: Add a draft parser

Start with simple extraction and validation. Add AI only for cases that
deterministic rules cannot handle well.

### Step 6: Test draft quality

Use real, permissioned, anonymized examples from sellers. Measure
acceptance and correction rates. Do not rely on a few hand-written demo
messages.

### Step 7: Pilot and decide

Run a small pilot. Continue only if sellers repeatedly use the system
and it measurably reduces effort or improves business visibility.

------------------------------------------------------------------------

## 17. Definition of a Successful First Version

The first meaningful release should allow a seller to:

1.  Connect a supported Facebook Page, subject to Meta's requirements.
2.  Receive supported Page messaging events.
3.  View incoming messages in the product.
4.  See possible order drafts extracted from relevant messages.
5.  Correct and confirm those drafts.
6.  Manage confirmed orders.
7.  View basic customer and product history.
8.  See simple, accurate order and sales summaries.
9.  Add an order manually when automation is unavailable.

The product should demonstrate a measurable improvement over the
seller's current process.

A possible north-star outcome:

> **Reduce the time and effort required for a seller to turn a customer
> conversation into a correctly recorded, manageable order.**

Supporting metrics:

-   Median time from customer confirmation to recorded order
-   Percentage of eligible messages that produce useful drafts
-   Draft acceptance rate
-   Average number of corrections per draft
-   Duplicate-order rate
-   Weekly active sellers
-   Orders managed per active seller
-   Seller retention after the pilot

------------------------------------------------------------------------

## 18. Reference Material and Technical Starting Points

The following sources were reviewed as starting points for the Messenger
webhook discussion. They should be rechecked before implementation
because Meta APIs, permissions, versions, and policies can change.

1.  **Meta Messenger Platform sample applications**\
    https://github.com/fbsamples/messenger-platform-samples\
    Meta's sample repository includes examples for Messenger Platform,
    including webhook and Send API workflows.

2.  **Meta Messenger Platform Node.js sample README**\
    https://github.com/fbsamples/messenger-platform-samples/blob/main/node/README.md\
    Useful for understanding a Node-based Messenger server, webhook
    route, and sample handling for messages and other events.

3.  **Meta Messenger Platform API collection on Postman**\
    https://www.postman.com/meta/messenger-platform-api/documentation/iyp204x/messenger-platform-api\
    Useful API reference collection for Send API and related Messenger
    Platform requests, permissions, and examples.

4.  **AWS sample Facebook setup guide**\
    https://github.com/aws-samples/sample-amazon-connect-social-integration/blob/main/facebook_setup.md\
    A third-party implementation guide that demonstrates Page
    subscription and webhook configuration. Use it as a practical
    reference, not as the final authority for Meta policy.

5.  **Hookdeck Facebook Webhooks setup reference**\
    https://github.com/hookdeck/webhook-skills/blob/main/skills/facebook-webhooks/references/setup.md\
    Practical walkthrough of callback URL verification, challenge
    response, and webhook subscription concepts.

**Source priority for implementation:** Meta's current official
developer documentation and API reference should take precedence over
third-party tutorials, sample repositories, blog posts, or this planning
document.

------------------------------------------------------------------------

## 19. How to Use This Document in the Next Discussion

This is a working product hypothesis, not a final specification.

Ask Claude to challenge the idea rather than simply agree with it. In
particular, ask it to:

1.  Identify weak assumptions in the target market and problem
    statement.
2.  Evaluate whether Messenger-first is the right initial integration.
3.  Verify current Meta webhook, permission, app review, and production
    requirements.
4.  Separate what is technically possible from what is commercially
    practical.
5.  Identify the smallest POC that can prove or disprove the core
    assumption.
6.  Recommend a minimal domain model and architecture without
    overengineering.
7.  Identify privacy, platform-policy, reliability, and operational
    risks.
8.  Suggest seller interview questions that uncover actual workflows
    rather than leading users.
9.  Define measurable go/no-go criteria for the first pilot.
10. Point out any claims in this document that need stronger evidence.

**Most important question to answer before building:** Are we solving a
painful, frequent problem that sellers will pay to remove, or are we
merely creating another place for them to manage business data?

The product should earn its place in the seller's workflow by reducing
work, not by adding another dashboard.
