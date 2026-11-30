# Demo guide

How to sign in to each portal and run one order through all four of them.

## Where to run it

- Live: https://honnavar-food-delivery.vercel.app
- Local: `docker compose up -d db`, `npm run demo:reset`, `npm run dev`, then http://localhost:3000

The demo data is the same in both. To put it back to the known state, run `npm run demo:reset`
(locally) or the Neon variant from the README "Deploying" section (live). The reset takes about
20 seconds and restores accounts, kitchens, menus, addresses and seven orders.

## Logins

One browser can hold all four sign-ins at once; each portal has its own cookie. The one-time code
is always **123456** (no SMS is sent), and every sign-in screen lists its own demo accounts.

| Portal | Path | Account | Number |
|---|---|---|---|
| Customer | `/` (sign-in at `/login`) | Demo Customer | 90000 00101 |
| Partner | `/partner` | Shobha · Karavali Shailiya Mane Oota | 90000 00307 |
| Partner (alt.) | `/partner` | Rahul · BaBa's Cafe | 90000 00306 |
| Admin | `/admin` | Operations Admin | 90000 00001 |
| Agent | `/agent` | Ravi Naik | 90000 00201 |
| Agent (alt.) | `/agent` | Suresh Gouda | 90000 00202 |

Other partner numbers follow the pattern 90000 003NN and are listed on the partner sign-in
screen. Customers can also sign in with any valid 10-digit number; a new number creates a new
customer.

Phone layout: open Chrome DevTools, toggle the device toolbar and pick a width between 360 and 430.
The admin portal is designed for a laptop.

## Before you start

- **Kitchen hours.** A kitchen only takes orders while it is open. Karavali Shailiya Mane Oota
  (the first partner account) is seeded lunch-only, 11:30–15:30. Outside those hours either use
  BaBa's Cafe (open 11:00–23:00, partner 90000 00306) or change the hours first: sign in as the
  partner and open Hours, or as admin open Partners → the kitchen → Edit hours.
- **The seeded new order (#1001)** rejects itself automatically ten minutes after a reset, because
  nobody accepted it. Reset again if you want it fresh.
- **Sound.** The partner portal plays a tone for new orders only after you tap "Turn on order
  sounds" once per page load. Browsers require that tap.

## One order, end to end

Sign in the partner, admin and agent first. Leave the customer as a guest; signing in happens at
checkout.

**Customer**

1. Home shows the kitchens with type, open state and delivery estimate. The language switch at
   the top right flips the whole app between English and Kannada.
2. Typing two letters in search shows kitchen and dish suggestions.
3. Open the kitchen your partner login belongs to (Karavali Shailiya Mane Oota or BaBa's Cafe).
   The header shows the delivery estimate; "Address and hours" expands on tap.
4. Tap Add on two dishes. The button becomes a stepper and a bar appears at the bottom with the
   item count and total. Tap "View cart".
5. The cart lists the items, the bill with the ₹30 delivery fee, and "Add more from …". Tap Place
   order; the sign-in screen appears. Enter 90000 00101, Get code, 123456, Sign in.
6. Back on the cart the saved Home address and Cash on delivery are preselected. Choose UPI, tap
   Place order, confirm the demo sheet (nothing is charged).
7. The order page shows the number, Placed, Expected by, a seven-step timeline, a map with the
   kitchen and delivery pins, and Cancel. The page refreshes itself every ten seconds.

**Partner**

8. The order appears highlighted with a countdown ("Accept or reject within …"), the items, item
   total, payment method, customer name and landmark. Tap Accept order.
9. Open the order and tap Start preparing. On the customer page, Accepted and Preparing now carry
   times and the Cancel button is gone.

**Admin**

10. The dispatch board (`/admin/orders`) has five columns. The order is under Needs agent. Pick
    Ravi Naik in the select and tap Assign; it moves to Assigned.
11. Opening the card shows the customer, kitchen, items, bill, and the history of every step with
    who did it and when. Cancel with a reason is available from here at any non-final stage.
12. Delivery agents: trying to deactivate Ravi while he holds an order is refused and names the
    order.

**Partner**

13. Tap Ready.

**Agent**

14. Home shows today's deliveries and cash collected, and the assigned order marked Ready. Open
    it: "Pick up from" with the kitchen, a call button and "Open in maps"; "Deliver to" with the
    address, landmark, rider note, voice note if any, call and maps. Tap Picked up, then Delivered.
    A cash order asks you to confirm the amount collected; the seeded #1003 at Prameela is a cash
    order if you want to see that.

**Customer**

15. The timeline reaches Delivered. Orders lists it under past orders with "Order again". Account →
    Messages shows every step as an in-app message labelled "Demo: not sent by SMS or WhatsApp".

The whole run takes about four minutes.

## Seeded orders

| # | Kitchen | State after reset | Shows |
|---|---|---|---|
| 1001 | Karavali Shailiya Mane Oota | Placed | Partner countdown and accept / reject; auto-rejects after 10 min |
| 1002 | New Rameshwaram | Accepted, no agent | Admin "Needs agent" |
| 1003 | Prameela | Ready, Ravi Naik | Agent pickup and cash confirmation (₹430) |
| 1004 | Romansiah | Picked up, Suresh Gouda | "Out for delivery" |
| 1005 | BaBa's Cafe | Delivered, Ravi Naik | Agent cash total, "Order again" |
| 1006 | Samrat Sea Food | Rejected (kitchen busy) | Customer sees the reason; "nothing was charged" |
| 1007 | Pingar Dhaba | Cancelled by admin | "Finished" column, history |

## Other things worth showing

- Adding an address: Account → Addresses → Add. Map pin with search and current location, house
  number, landmark, label, and a voice note recorded from the phone (needs HTTPS, which the live
  site has).
- Partner: Today view with counts and food value; menu editor with availability toggles; hours
  with a temporary close.
- Admin: partner onboarding with pending / active / suspended status and a verification reference;
  kitchen location pin and preparation minutes.
- Kannada on every portal: statuses, reasons, times and dish names all switch.

## If something looks wrong

- The partner sees no new order: it was placed at a different kitchen than the one you are signed
  in as.
- The kitchen page shows Closed: see "Kitchen hours" above.
- No tone: tap "Turn on order sounds" again after a page load.
- Anything else: reset the demo data and start over.
