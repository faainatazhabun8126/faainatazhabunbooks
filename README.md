# Fa Aina Tazhabun Books — Netlify + ToyyibPay

GitHub-ready version of the Mendakap Usia Tua landing page with secure ToyyibPay checkout.

## Prices
- Mendakap Usia Tua: RM49.00
- Syouk D’Solat: RM35.00
- Menyanggah Fitnah Terhadap Rasulullah S.A.W: RM30.00
- Postage: FREE throughout Malaysia

## Netlify build settings
- Branch: `main`
- Base directory: empty
- Build command: empty
- Publish directory: `public`
- Functions directory: `netlify/functions`

## Required Netlify environment variables
- `TOYYIBPAY_SECRET_KEY` = your ToyyibPay User Secret Key (SECRET; never upload it to GitHub)
- `TOYYIBPAY_CATEGORY_CODE` = `drnxr4ap`

## Flow
The buyer selects quantities, enters delivery details, and the Netlify Function recalculates the total server-side. It then creates a fixed-amount ToyyibPay FPX bill and redirects the buyer to ToyyibPay. ToyyibPay returns the buyer to `payment-result.html` and sends a verified server callback to `toyyibpay-callback`.

## Order records
The landing page defines Netlify Forms named `book-order` and `payment-status`. Order details are submitted before redirecting to ToyyibPay. Verified ToyyibPay callbacks are also submitted as payment-status events when possible.

## Important
The Secret Key is not contained anywhere in this repository.
