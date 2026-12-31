# Countyline Editions

One-page site for countylineeditions.com.

- Static: a single `index.html`, no build step.
- Hosted on Vercel. Pushing to `main` deploys.
- To add a publication, copy an `<li>` in the Publications list and edit it.
- To sell a title, copy an `<li class="book">` in "Available now": change
  `item_name`, `item_number`, `amount` and the cover in `/assets`. Checkout is
  PayPal's hosted page (PayPal, Venmo, card); PayPal collects the buyer's name,
  email and shipping address and emails the order. Shipping is set per form:
  `shipping` (first copy, $5) and `shipping2` (each additional, $1).
- Brand files: `assets/logo-primary.png`, `assets/logo-horizontal.png`,
  `assets/symbol.svg`, `favicon.ico`. Kit yellow `#E4B807` is reserved for
  order buttons.

## Stock limits (PayPal inventory)

The plain order forms can't count copies. To stop sales at a set stock:

1. In PayPal: Pay & Get Paid → PayPal Buttons → Buy Now. Create one button
   per title with the same price and $5/$1 shipping, turn on **Track
   inventory**, set the quantity (e.g. 30), and choose "don't let customers
   buy when sold out".
2. Copy each button's `hosted_button_id`.
3. In that title's form, replace all the hidden inputs with:
   `<input type="hidden" name="cmd" value="_s-xclick">` and
   `<input type="hidden" name="hosted_button_id" value="THE_ID">`.

## Pages

- `index.html`: catalog and orders. `publishing.html` (served at `/publishing`
  via `vercel.json` cleanUrls): proposals from photographers.
- Shared styles live in `styles.css`.
