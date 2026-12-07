# My Khata - update package

## Files
- index.html, cloud.js, owner.js, config.js, icon.svg: unchanged
- script.js: shop app, patched (see "App changes")
- service-worker.js: cache version bumped to khata-v32
- manifest.json: unchanged
- customer.html: customer portal, rewritten
- admin.html: admin panel (same as the previous package)
- supabase-schema.sql: backend v2 (replaces the previous SQL file)

## Setup (once)
1. Supabase > Authentication > Providers > Email: turn OFF "Confirm email".
2. Supabase > Authentication > Users > Add user: admin@mykhata.app, a strong password, tick "Auto Confirm User".
3. Supabase > SQL Editor: paste supabase-schema.sql and press Run. It is safe to run again. Tables and data are not deleted; only functions and policies are recreated.
4. Upload every file to the same folder (GitHub Pages root). These files are referenced but were not in the upload, so add them yourself: icon-192.png, icon-512.png, icon-maskable-512.png. qr.png is optional (the app falls back to a generated QR).

## App changes (script.js)
- Sync circle (top bar, next to Settings): one tap now turns cloud sync OFF as well as ON. Previously it only showed a message when sync was on.
- Expense screen: the Personal and Business buttons are swapped so their order matches the two totals cards (Personal on the left, Business on the right).
- Monthly expense form: only Name and Amount. It is always a business expense and repeats monthly. Type, Due date, "Remind me this many days before" and the repeat checkbox were removed. A new entry is due today; after "Paid" it moves to the next month.
- Share screen: the bottom navigation bar stays visible.
- Share screen: your own store is shown as 100% owned (1000 of 1000 shares).

## Customer portal changes (customer.html)
- Same colours as the app in Light and Dark. Choose Light, Dark or Auto with the sun icon (this browser only).
- Account (person icon): "New account" asks only for a password and makes an ID such as BHD338. "Log in" uses ID + password. The name can be edited with Edit.
- Products, Stores and Shares tabs, using the same grey box style. The Shares tab shows the rate per share (store value / 1000) and the total of 1000 shares. It is read-only.

## Backend changes (supabase-schema.sql v2)
- customer_accounts table. Customer IDs are 3 letters + 3 digits; the login email is ID@customers.mykhata.app and is never shown.
- New functions: customer_make_id, customer_me, customer_rename.
- Customer accounts are kept out of the owner profiles, so admin.html lists shop owners only.

## Known limits
- Passwords are stored only as hashes, so the app cannot show a password again. A "change password" option can be added instead.
- Buying and selling shares still happens only in the shop app. The customer portal is read-only.
- Customer orders and cart are not included.
- Other holders of a store's shares are recorded only on the device where the deal was made, so the total holder list cannot be shown yet.
- Tested: JavaScript and SQL syntax checks, and a headless browser test of customer.html with a mocked backend. Not yet tested against a live Supabase project or in the shop app's browser UI.
