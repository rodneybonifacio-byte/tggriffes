# Shopify holiday pause
- [x] Create a premium TG Griffes holiday holding-page preview for desktop and mobile, with no live Shopify changes.
- [x] Apply the approved page to Shopify and disable the regular storefront after explicit user approval; verified home, collection and cart on desktop/mobile, with the original layout backed up in the live theme.

# Annual billing
- [x] Offer annual PIX in the blocking payment dialog at the existing 20% discount.
- [x] Prevent monthly charges and billing blocks during a confirmed paid annual period.
- [x] Verify billing tests, real annual PIX, and the authenticated admin payment screen; actual payment confirmation awaits payment and was not simulated in live data.
- [x] Add a small discreet option to pay only the R$ 200,00 monthly charge, next to the annual offer in both the payment dialog and the billing screen.

# Checkout video failure
- [x] Reproduce checkout failure with the cart and staff session shown in the video, without retaining test changes.
- [x] Start storefront orders as drafts for all sessions and send only remaining active pieces in the WhatsApp summary.
- [x] Verify draft finalization and stock accounting with rolled-back live-data tests; verify the checkout button reaches WhatsApp with intercepted writes. Production deployment was not verified.

# Shopify stock and shipping
- [x] Copy available local stock to mapped Shopify variants without changing prices: 661 verified, 524 updated, no readback errors; 6 local products (18 variants) have no Shopify product and were not created in this stock-only request.
- [x] Add the stocked Avenida Celso Garcia location to the existing Correios delivery group (approved by user), preserving the carrier method and original location.
- [x] Verify Shopify inventory locations and test shipping with stocked products without placing an order: 10 pieces in two sizes, SP PAC R$35.20 / SEDEX R$36.74 and RJ PAC R$44.11 / SEDEX R$72.16; both checkouts no longer report out of stock.