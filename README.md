# PostSearchLabs $99 AI Visibility Audit: international landing page

A single page for international outreach and ads. It is separate from the India page (repo `postsearchlabs-audit`, ₹99) and from postsearchlabs.com. Nothing is shared between the two landing pages: each has its own repo, its own orders table and its own settings.

Everything is in `index.html`. The page is `noindex`, so search engines won't list it.

## What is different from the India page

- Price is **$99**, charged in US dollars.
- The form asks for a work email and country. There is no phone or WhatsApp field.
- Delivery is by email, with a walkthrough call scheduled for the buyer's time zone.
- No UPI, PhonePe or netbanking. Payment is by card through a payment link.
- US spelling and examples (no GST, no rupee price comparisons).

## Settings to fill in

All settings are in the `CONFIG` block at the top of the `<script>` near the end of `index.html`:

| Setting | What to put |
|---|---|
| `VIDEO_URL` | Your video: a YouTube link (unlisted is fine), a Vimeo link, or a direct `.mp4` link. Until it is set, the hero shows a "Video coming soon" cover. |
| `VIDEO_POSTER` | Optional cover image. YouTube links get their thumbnail automatically. |
| `PAYMENT_URL` | Your $99 payment link (for example a Razorpay international Payment Page, PayPal, Lemon Squeezy or Paddle). In the gateway, set the redirect after a successful payment to this page's address with `?paid=1` at the end. |
| `META_PIXEL_ID` | Meta (Facebook/Instagram) Pixel ID. |
| `GOOGLE_TAG_ID` | Google Ads `AW-…` or GA4 `G-…` ID. |
| `GOOGLE_ADS_LEAD_LABEL`, `GOOGLE_ADS_PURCHASE_LABEL` | Google Ads conversion labels for the form and the payment. |

While `PAYMENT_URL` is empty, the form still saves the order and tells the visitor you'll email the payment link.

## Flow and tracking

1. Visitor fills the form → the order is saved to Supabase → `Lead` event ($99).
2. Page sends them to `PAYMENT_URL` → `InitiateCheckout` event.
3. Gateway sends them back to `…?paid=1` → thank-you message → `Purchase` event ($99, once per visit).

UTM tags, `gclid` and `fbclid` from the link are saved with each order.

## Where orders go

Supabase project **agencyos** → Table editor → **audit_orders_intl**. Each new order has `status = pending_payment`. Check the payment in your gateway dashboard (match on email), then change the status to `paid`, and to `delivered` once the report is sent.

India orders are in the separate table `audit_orders`.

The key in `index.html` is Supabase's public publishable key. It can only add a new order; it cannot read, change or delete anything.

## Keeping the two pages in step

This page was generated from the India page and then adapted. A change made to one page does not reach the other. If you change the design or copy on one and want it on both, make the change on each.
