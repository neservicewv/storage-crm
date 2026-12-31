# StorVanna

A white-label management system for self-storage facilities: customers, units, payments, past-due tracking, calendar, waiting list and reports.

## Try it

Open the live demo (GitHub Pages) or download `index.html` and open it in any modern browser. No server or install is needed.

On a fresh install, sign in with the default account (username `Test`, password `test`), then change the password under **Settings**.

## Make it yours

Go to **Settings → Business Information** to set your company name and upload your logo. They appear in the sidebar once signed in; the sign-in screen keeps the StorVanna logo.

## Sales Register

Sells locks, boxes and other merchandise, and tracks inventory. It is in the sidebar under **Sales Register**.

1. **Settings → Merchandise Sales Tax**: turn it on and enter your rate. It starts off.
2. **Settings → Sales Register**: choose payment methods, processing fees, receipt size and wording, discount limits, and whether to use a cash drawer.
3. **Sales Register → Products & Inventory**: use Starter Products, Add Product or Import CSV, then enter your real costs and quantities. Nothing is added for you.
4. **Settings → User Management**: choose what each user may do. Admins can do everything.

**Barcodes:** products without one can be given one (Create on the product form), and Barcode Labels prints them on Avery 5160 or 5167 sheets or a label printer. Scan buttons use the device's camera, or a USB/Bluetooth scanner can be used. The camera needs an `https://` address and your permission; nothing it sees is saved or sent.

Things that are not connected yet:

- **Cards, Stripe, PayPal, Cash App**: recorded only. StorVanna does not charge anyone. Charging cards needs a processor account and a small server to hold its secret keys. Never type a card number into StorVanna.
- **Email and text receipts**: open your own email or messaging app with the message filled in. Automatic sending needs an email or SMS provider account and a server.

Users and permissions are checked in the app on this computer, not on a server, so someone with developer tools and access to the computer could get around them.

The first time this version opens, it adds new tables to the browser database (version 5 to 6). Existing records are not changed. Export a backup first; an older copy of the app cannot open the upgraded database.

## Where data is stored

All data stays in the browser it was entered in (IndexedDB and localStorage). Nothing is sent to a server, so each visitor to the demo sees only their own data. Use **Settings → Data Management → Export** to back it up.

---
Created by [New Exodus LLC](https://neservicewv.com).
