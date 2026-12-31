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
