GENGRAIL TCG — EBAY SANDBOX BACKEND
=====================================

Purpose
-------
This Cloudflare Worker completes the eBay OAuth Authorization Code flow securely.
It keeps the eBay Client Secret and refresh token OUT of the public GitHub Pages app.

Included endpoints
------------------
GET  /health
GET  /oauth/start
GET  /ebay/callback
GET  /api/ebay/status
GET  /api/ebay/policies
GET  /api/ebay/orders
POST /api/ebay/disconnect

The worker requests these eBay Sandbox scopes:
- sell.account
- sell.inventory
- sell.fulfillment

IMPORTANT SECURITY RULE
-----------------------
NEVER paste EBAY_CLIENT_SECRET into index.html, gengrail-ebay.js, GitHub, or any public file.
It belongs only in Cloudflare as an encrypted Worker secret.

QUICKEST SETUP — CLOUDFLARE DASHBOARD
--------------------------------------
1. Create/sign in to a Cloudflare account.
2. Go to Workers & Pages -> Create -> Worker.
3. Name it: gengrail-ebay-sandbox
4. Deploy the starter Worker once.
5. Open Edit Code and replace the starter code with worker.js from this package.
6. In the Worker settings, add these VARIABLES:
      APP_URL       = https://jackdav91.github.io/gengrail-business-log/
      APP_ORIGIN    = https://jackdav91.github.io
      EBAY_CLIENT_ID = your eBay SANDBOX App ID / Client ID
      EBAY_RUNAME    = your SANDBOX OAuth-enabled RuName
7. Add this SECRET:
      EBAY_CLIENT_SECRET = your SANDBOX Cert ID / Client Secret
8. Create a Workers KV namespace called:
      GENGRAIL_EBAY_AUTH
9. Bind that namespace to the Worker with binding name:
      EBAY_AUTH
10. Deploy the Worker.

You will receive a Worker address similar to:
https://gengrail-ebay-sandbox.<your-subdomain>.workers.dev

EBAY DEVELOPER PORTAL CHANGE AFTER DEPLOYMENT
---------------------------------------------
Open the Sandbox OAuth RuName settings you created earlier.

Keep:
Privacy URL:
https://jackdav91.github.io/gengrail-business-log/privacy.html

Change "Auth accepted URL" to:
https://YOUR-WORKER-ADDRESS/ebay/callback

You can keep "Auth declined URL" as:
https://jackdav91.github.io/gengrail-business-log/ebay-declined.html

Make sure OAuth remains selected and save the RuName settings.

FIRST REAL OAUTH TEST
---------------------
In Safari open:
https://YOUR-WORKER-ADDRESS/oauth/start

This is different from eBay's Developer Portal "Test Sign-In" helper.

The correct flow is:
Worker /oauth/start
 -> eBay Sandbox login/consent
 -> eBay returns code + state to Worker /ebay/callback
 -> Worker validates state
 -> Worker exchanges the code for access + refresh tokens
 -> Worker stores tokens in Workers KV
 -> Worker redirects back to Gengrail with ?ebay=connected

CHECK CONNECTION
----------------
Open:
https://YOUR-WORKER-ADDRESS/api/ebay/status

Expected after success:
"connected": true

Then test business-policy access:
https://YOUR-WORKER-ADDRESS/api/ebay/policies

And Sandbox orders:
https://YOUR-WORKER-ADDRESS/api/ebay/orders

NOTES
-----
- This package is SANDBOX ONLY.
- Do not change the eBay endpoints to Production yet.
- The eBay redirect_uri parameter is the RuName, not the callback URL.
- The RuName itself contains the accepted/rejected destination URLs.
- Workers KV stores the Sandbox refresh token and access-token metadata.
- Before public/commercial Production launch, review token storage, user separation,
  privacy obligations, authorization, audit logging and multi-user architecture.
