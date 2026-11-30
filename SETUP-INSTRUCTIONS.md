# Mangalmurti Electric Shop — App (English, client-ready build)

This is the complete, ready-to-run project. It replaces everything in your
current local folder — this is the version to keep using going forward.

## 1. Setup

1. Delete your old local project folder completely (to avoid mixing old and new files).
2. Unzip this file. You'll get a `mangalmurti-electric` folder — open THAT folder
   directly in VS Code (not a parent folder).
3. Open a terminal in VS Code (Terminal → New Terminal) and run:
   ```
   npm install
   ```
4. Then run:
   ```
   npm run dev
   ```
5. Open the printed link (e.g. http://localhost:5173) in your browser.

## 2. Firestore Security Rules (only needed once — you've likely already done this)

Firebase Console → your project → Firestore Database → Rules tab → paste the
content of `firestore.rules` (included in this zip) → Publish.

## 3. What's new in this version

- Entire app is now in English, professional tone — ready to hand to a client.
- Billing is now a full GST-style invoice table: Ref No., Invoice Date,
  and per-item Qty / Unit / Price / Discount % / GST % / Amount columns,
  with Subtotal, Total Discount, Total GST, Round Off, and Grand Total.
- Shop name, owner name, and phone (set in the ⚙️ Settings page) now show
  in the header and on every printed invoice.
- Installable as an app (PWA) — open the deployed link on a phone and use
  "Add to Home Screen" for a proper app icon.

## 4. Daily use vs. development (important)

- The **live link** https://mangalmurti-electric-shop.web.app works 24/7 on any phone or
  computer. The shop owner only ever needs this link. No VS Code, no terminal.
- `http://localhost:5173` only works while `npm run dev` is running on the developer's
  computer. Never give this link to the client.

## 5. Publish changes to the live link (developer only)

One-time on a new computer:
```
npm install
npm install -g firebase-tools
firebase login
```

Then, every time something changes:
```
npm run deploy
```
(`firebase.json` and `.firebaserc` are already included, so no `firebase init` is needed.)
