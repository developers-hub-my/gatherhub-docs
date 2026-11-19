---
title: Setting Up Ticket Types
nextjs:
  metadata:
    title: Setting Up Ticket Types
    description: Create and configure ticket types for your GatherHub events with pricing, capacity, and availability settings.
---

Ticket types define how participants register for your event. Create multiple ticket types to offer different registration options, pricing tiers, and access levels. {% .lead %}

---

## Understanding Ticket Types

Each event needs at least one ticket type. Ticket types can represent:

- **Pricing tiers** - VIP, Standard, Economy
- **Participant categories** - Adult, Student, Senior
- **Access levels** - Full Access, Single Day, Workshop Only
- **Registration types** - Individual, Group, Corporate

To sell one ticket that admits several people, see [Team Pass](/docs/team-pass).

---

## Creating a Ticket Type

### Add a Ticket Type

1. Open your event and click **Tickets & Pricing** in the sidebar (under **Build**)
2. Click **Add ticket type**. The form opens in a window over the list

{% figure src="/images/guides/08-organiser-add-free-ticket.jpg" alt="Add ticket type window with name, price, early bird price, description, capacity and people per ticket" caption="The Add ticket type window." /%}

{% figure src="/images/guides/09-organiser-ticket-types.jpg" alt="Tickets & Pricing list with Standard (early bird), Student (Verified only), Team of 3 and a free Walk-in / Guest ticket" caption="Badges show early bird, verified-only, team and free tickets at a glance." /%}

### Ticket Settings

The form has three parts: **Ticket**, **Who can buy?** and **More options**.

| Setting | Required | Description |
|---------|----------|-------------|
| Name | Yes | Ticket name (e.g., "General Admission") |
| Price (RM) | Yes | Cost per ticket. Set to 0 for a free ticket |
| Early bird price (RM) | No | Discounted price used until the event's early bird deadline |
| Description | No | What's included with this ticket |
| Capacity | No | Total tickets available. Leave blank for unlimited |
| People per ticket | Yes | More than 1 makes a [team pass](/docs/team-pass) |

Click **Create Ticket Type** to save.

### Early Bird Pricing

Early bird is set per event, not per ticket:

1. On **Tickets & Pricing**, find **Sales settings** below the ticket list
2. Click **Edit** on **Early bird pricing**, turn on **Enable Early Bird Pricing**, set the **Early Bird Deadline** and click **Save**
3. Give each ticket type an **Early bird price (RM)**

Until the deadline, tickets with an early bird price sell at that price. After it, the regular price applies.

---

## Ticket Configuration Options

### Pricing

| Option | Description |
|--------|-------------|
| Free (RM 0) | No payment required. Shows a **FREE** badge |
| Fixed Price | Set price per ticket. Paid tickets must be at least RM 10.00 |

### Quantity and Limits

| Setting | Description |
|---------|-------------|
| Capacity | Maximum tickets available for this type |
| Per order | A buyer can get 1 to 20 tickets in one order |

When a ticket type's capacity is used up, it shows as **Sold Out** on the event page and can't be selected.

### Who Can Buy?

Each ticket type is either open or restricted:

| Choice | What happens |
|--------|--------------|
| **Anyone** | Every buyer can pick this ticket |
| **Only verified people** | Buyers prove they belong before they can buy, e.g. with a code sent to their university or company email |

{% figure src="/images/features/tickets-who-can-buy.jpg" alt="Who can buy? set to Only verified people, with Malaysian institutions ticked, the Add your own email domains field and Tickets per verified person" caption="Only verified people, using the ready-made Malaysian institutions list." /%}

With **Only verified people**, tick one or more ways to verify. You can mix them:

| Option | What it accepts |
|--------|-----------------|
| **Malaysian institutions** (Ready-made) | Emails ending `@edu.my`, `@utm.my` or `@usm.my`, so staff and students of Malaysian universities. `gov.my` is left out on purpose |
| **Add your own email domains** | Type domains such as `umpsa.edu.my, petronas.com` and click **Add**. Subdomains count too (`umpsa.edu.my` also accepts `student.umpsa.edu.my`). The new option appears in the list, already ticked |
| Other sources | G8Member, Telegram group or document upload, set up under **Verification Sources** |

| Setting | Description |
|---------|-------------|
| Tickets per verified person | How many of this ticket one verified person can hold. Blank = no limit |
| With several ticked | Shown when two or more are ticked: **Passing any one is enough** or **Must pass every one** |

Verification happens when the buyer purchases. A verified ticket is always locked to the buyer, so one eligible person can't buy it for someone who isn't.

{% callout type="warning" title="Wide domains" %}
Domains such as `gmail.com` or `com.my` let almost anyone in. The form warns you when you type one.
{% /callout %}

### More Options

| Setting | Description |
|---------|-------------|
| Require organiser approval | Registrations land as pending until you approve them under **Registration Approvals** |
| Allow transfers | Turn off to name-lock the ticket so holders can't transfer it |

---

## Ticket Type Examples

### Free Workshop

| Setting | Value |
|---------|-------|
| Ticket Name | Free Registration |
| Price (RM) | 0 |
| Capacity | 50 |

### Conference with Tiers

**Standard with early bird**
| Setting | Value |
|---------|-------|
| Ticket Name | Standard |
| Price (RM) | 200.00 |
| Early Bird Price (RM) | 150.00 |
| Capacity | 200 |

Turn on early bird under **Sales settings** on **Tickets & Pricing** and set the deadline to 2 weeks before the event.

**VIP**
| Setting | Value |
|---------|-------|
| Ticket Name | VIP Access |
| Price (RM) | 500.00 |
| Capacity | 20 |
| Description | Includes front row seating and meet & greet |

### Training with Categories

| Ticket Type | Price | Description |
|-------------|-------|-------------|
| Professional | RM 300 | For working professionals |
| Student | RM 150 | Use **Who can buy? → Only verified people** with **Malaysian institutions**, or **Require organiser approval** to screen |
| Corporate | RM 250 | For company-sponsored staff |

---

## Managing Ticket Types

### Edit Ticket Types

1. Go to **Tickets & Pricing**
2. Click **Edit** on the ticket type. The form opens in a window
3. Change what you need and click **Update Ticket Type**

{% callout type="warning" title="Editing after sales" %}
Price changes only affect future purchases. Tickets already sold keep the price the buyer paid.
{% /callout %}

### Delete Ticket Types

Click the bin icon next to **Edit** and confirm. You can't delete a ticket type that has sold tickets.

---

## Ticket List

Each ticket type in the list shows:

| Item | Meaning |
|------|---------|
| FREE badge or price | Free ticket, or the regular price in RM |
| Early Bird | The early bird price, when set |
| Capacity | Total and how many are still available, or **Unlimited** |
| Sold | Tickets issued so far |

---

## Collecting Attendee Information

Extra questions are set up under **Custom Fields**, not on the ticket type. Each field has a **Scope**:

| Scope | Collected |
|-------|-----------|
| Order-level | Once per order |
| Ticket-level | For each ticket |

Custom fields apply to every ticket type in the event. See [Custom Fields](/docs/custom-fields).

---

## Capacity Management

### Overall vs Ticket Capacity

| Level | Where | Description |
|-------|-------|-------------|
| Event capacity | **Details** > **Max Participants** | Stops all registration once that many people are confirmed, whatever the ticket type |
| Ticket capacity | **Tickets & Pricing** > ticket **Edit** > **Capacity** | Stops sales for that ticket type when reached |

Both limits apply. When the event is full, the event page says **This event is full** and no ticket can be picked. Unpaid checkouts don't hold a seat; a seat is taken once the order is paid or the free registration is confirmed.

{% callout title="Adding people yourself" %}
You and your crew can still add people over the limit: manual add, import, walk-in at the door and waitlist promotion are not blocked.
{% /callout %}

### Example

Venue limit: 100

| Ticket Type | Capacity | Notes |
|-------------|----------|-------|
| VIP | 20 | Limited to 20 |
| Standard | 80 | Together with VIP, adds up to 100 |

---

## Best Practices

### Naming

- Use clear, descriptive names
- Include what's different about each tier
- Avoid confusing similar names

### Pricing

- Research comparable events in your market
- Consider your costs and value provided
- Use psychological pricing (RM 99 vs RM 100)

### Capacity

- Don't oversell beyond venue capacity
- Reserve some tickets for late registrations
- Consider no-show rates for free events

### Timing

- Open sales early to build momentum
- Create urgency with early bird deadlines
- Close sales with enough time to prepare

---

## Troubleshooting

### Ticket not appearing

- Make sure the event is published
- Check that the ticket type isn't **Sold Out**
- Check whether the event has already ended

### Can't delete ticket

- Ticket types with sold tickets can't be deleted
- Create a new ticket type instead
- Contact support for special cases

### Oversold tickets

- Ticket capacity is enforced at checkout
- Each ticket type has its own capacity
- Review each ticket type's **Capacity**

---

## Next Steps

- [Set up pricing strategies](/docs/pricing-strategies) for timed pricing
- [Create discount codes](/docs/discount-codes) for promotions
- [Configure registration forms](/docs/registration-forms) for your event
