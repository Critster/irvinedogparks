# Launching irvinedogparks.com

Before upload, replace these placeholders in index.html:
- Contact email is set to info@irvinedogparks.com
- NEWSLETTER_FORM_ACTION: your Brevo signup form (Brevo > Contacts > Forms > Embed)
- DONATE_URL: a Stripe Payment Link, PayPal or Zeffy donation page
- Review the text marked DRAFT (Central Bark, Great Park, History)

Upload (GoDaddy cPanel):
1. cPanel > File Manager > public_html
2. Download a copy of the existing index.html (the "Coming Soon" page) as a backup, then delete or rename it
3. Upload index.html, styles.css, favicon.svg, logo.png, central-bark-flooding.jpg, oak-creek-dog-park-plan.jpg, and the whole "logos" folder (32 breed logos for the rotating hero)
4. Visit https://irvinedogparks.com and test the signup form

Either host works (GoDaddy hosting or the RavenDomain reseller cPanel). The steps are the same in any cPanel.

If you use the RavenDomain reseller: first create a cPanel account for irvinedogparks.com in WHM (or add it as an Addon Domain), then upload the files to that account's public_html.

Pointing the domain (only if needed):
- In the cPanel you chose, find its server IP (right sidebar, "Shared IP Address").
- Look up where irvinedogparks.com points now (GoDaddy > My Products > DNS for the domain, the "A" record named @).
- If the A record already shows that IP, you're done. If not, change the @ A record (and the "www" record if it's an A record) to the new IP.
- Do NOT change MX, TXT/SPF or other email records: the board's @IrvineDogParks.com mailboxes depend on them.
- If the board mailboxes live in the old cPanel (Email Accounts), keep that hosting active.
- Changes can take a few minutes to a few hours. Turn on free SSL (AutoSSL) in the new cPanel afterward.
