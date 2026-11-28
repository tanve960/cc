# Cafe Corner — Customer Ordering + Staff Billing Dashboard

This is one responsive website with two views:

- Customer menu: `/`
- Staff dashboard: `/?admin=1`

## Included

- Existing Cafe Corner menu and prices
- Customer cart with quantity controls and total amount
- Cash and PhonePe QR payment choices
- Customer name, phone, dine-in/takeaway, table number and notes
- Live order updates in the staff dashboard
- New-order sound alert (staff must press **Enable sound** once and keep the dashboard open)
- Each order shows the customer, ordered items, quantities, payment method, status and total amount
- Preparing / Complete actions
- Permanent delete option
- Print bill button for each order (browser print dialog; supports 80 mm receipt printers and regular printers)
- Today's order count, total amount, Cash total and PhonePe order total separately
- Daily date filter and previous order history
- CSV export

## Firebase project

The supplied `index.html` is configured for the Firebase project `cafecorner-f7850` and its Realtime Database URL. Keep this configuration unless you intentionally switch projects.

Before the dashboard can read, update or delete orders:

1. In Firebase Console, open **Authentication → Sign-in method** and enable **Email/Password**.
2. Under **Authentication → Users**, create your staff/admin account.
3. Copy the staff user's UID.
4. In `database.rules.json`, replace `REPLACE_WITH_ADMIN_UID` with that exact UID.
5. In Firebase Console → **Realtime Database → Rules**, paste the completed rules and click **Publish**.

Do not publish the rules with the placeholder still present. Customers can submit orders without signing in; only the configured admin UID can read, update or delete them. These starter rules do not provide bot protection or rate limiting.

## PhonePe setup

In `index.html`, find:

```js
const CAFE_UPI_ID = "YOUR_UPI_ID";
```

Replace it with the cafe's actual merchant UPI ID. PhonePe QR payments will not work until this is set. QR creation does not confirm payment automatically: staff must verify the payment in the merchant PhonePe app and then select **Mark PhonePe paid**.

## Deploy

Upload `index.html` to your GitHub repository and deploy it with Vercel (or Firebase Hosting). For Vercel, use the repository root as the output directory and leave the build command empty.

- Customer page: `https://YOUR-SITE/`
- Staff page: `https://YOUR-SITE/?admin=1`

## Test before going live

1. Open the customer page and submit a small test Cash order.
2. Open `/?admin=1`, sign in and press **Enable sound**.
3. Confirm the order, item names, quantities and total are correct.
4. Test **Print bill**, status updates and permanent delete.
5. Check today's total, Cash total and PhonePe total.
6. Configure the real merchant UPI ID and test a PhonePe QR payment; verify it manually in the merchant app.

Daily totals use the browser/device local calendar date. Orders remain in Firebase and can be viewed through Order history.


## Daily billing totals
- **Order value** includes every order placed today.
- **Cash collected** includes only Cash orders staff marked as received.
- **PhonePe collected** includes only PhonePe orders staff marked as paid after checking the merchant app.
- **Total collection** is Cash collected + PhonePe collected.
- **Payment pending** is order value minus confirmed collection.
- Use the payment button on each order card to mark Cash received or PhonePe paid.
- Previous dates remain available in Order history; Today updates using the device's local date.

## Menu artwork
The two supplied Cafe Corner menu pages are included as `menu-reference-page-1.jpeg` and `menu-reference-page-2.jpeg`.
