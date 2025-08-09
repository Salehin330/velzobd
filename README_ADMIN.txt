STYLE COVER — ADMIN LOGIN (Decap / Netlify CMS)

WHAT THIS GIVES YOU
-------------------
• A secure /admin dashboard where you can edit products without coding.
• Changes are saved to data/products.json in your site repo (via Git Gateway).

QUICK SETUP ON NETLIFY
----------------------
1) In Netlify → Identity → Enable Identity.
2) Settings under Identity:
   - Registration preference: "Invite only" (recommended).
   - External providers: (optional) leave off.
3) Identity → Services → Enable Git Gateway.
4) Invite yourself: Identity → Invite users → enter your email.
   - Accept the invite from your email and set a password.
5) Go to https://YOUR_DOMAIN/admin
   - Log in with your Identity account.
   - You will see "Products" collection; edit items and publish.

HOW PRODUCTS ARE MODELED
------------------------
The CMS writes to data/products.json as a JSON object with "items": [ ... ].
If you currently have an array in products.json, CMS will rewrite it into:
    { "items": [ ...product objects... ] }
The front-end code should read either format; if you need help, tell me.

SAFETY
------
• Keep registration "Invite only".
• Create additional admin accounts only for trusted team members.
• Disable Identity if you don’t want admin access exposed.

NEED HELP?
----------
Message me with your domain and I can verify the admin works end-to-end.