# Branded Gmail signature with a logo

1. Build the signature in HTML using tables and inline styles only (Gmail strips style sheets). Include name, title, business, the business email address, website, and phone only if the user wants it shown.
2. **Host the logo on the user's live website** (for example `https://www.theirdomain.com/img/logo.png`) and point the image tag there. Don't embed the image as base64 or attach it: Gmail strips embedded images, and attachments clutter every email. Confirm the image URL loads before using it.
3. Gmail → Settings → General → Signature → **Create new** → name it after the business.
4. Paste the rendered signature into the editor. The easiest way for the user: open the HTML file in a browser, select all, copy, and paste into Gmail's signature box. (A browser tool can paste it directly if one is available.)
5. Under **Signature defaults**, choose each business address and set both "For new emails use" and "On reply/forward use" to its signature.
6. Click **Save Changes** at the bottom, then reopen Settings and check the defaults saved.
7. Send a test to confirm the logo shows.
