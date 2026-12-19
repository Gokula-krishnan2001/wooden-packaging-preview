# Putting the V V Industry site on Hostinger with a GoDaddy domain

`vv-industry-hostinger.zip` is the finished website, ready to upload. The links have been
adjusted to work at the root of your own domain (e.g. `https://yourdomain.com/`),
instead of the GitHub preview address. Replace `yourdomain.com` below with your real domain.

---

## Step 1: Add the website in Hostinger

1. Log in to **hPanel** (hpanel.hostinger.com) → **Websites** → **Add website**.
2. Choose **Empty PHP/HTML website** (or "Skip, I'll start with an empty website"). Do **not** pick WordPress or the Website Builder.
3. When asked for a domain, pick **Use an existing domain** and type `yourdomain.com`.
4. Hostinger will then show you **nameservers** (usually `ns1.dns-parking.com` and `ns2.dns-parking.com`). Keep this page open.

## Step 2: Upload the files

1. In hPanel, open the website → **Files** → **File Manager**.
2. Open the **public_html** folder. Delete the default file in it (`default.php` or `index.php`).
3. Click **Upload** and upload `vv-industry-hostinger.zip`.
4. Right-click the zip → **Extract** → extract into `public_html` itself (leave the folder name blank or `.`).
5. Check: `index.html`, `_next`, `images` and `.htaccess` must sit **directly inside** `public_html`,
   not inside a sub-folder. If they ended up in a sub-folder, move them up one level.
6. Delete the zip file afterwards.

(`.htaccess` is a hidden file. If you don't see it, turn on "Show hidden files" in File Manager settings.)

## Step 3: Point the GoDaddy domain to Hostinger

Pick **one** option.

### Option A: Change nameservers (recommended, simplest)

1. Log in to GoDaddy → **My Products** → your domain → **DNS** → **Nameservers** → **Change Nameservers**.
2. Choose **I'll use my own nameservers** and enter:
   - `ns1.dns-parking.com`
   - `ns2.dns-parking.com`
   (Use exactly what hPanel showed you in Step 1 if it's different.)
3. Save and confirm.

Hostinger then manages all DNS for the domain.
⚠️ If you use **email on this domain through GoDaddy/Microsoft 365**, its MX records must be
re-created in Hostinger's DNS Zone Editor, or email will stop. If you have domain email, Option B is safer.

### Option B: Keep GoDaddy DNS, change records only

1. In hPanel, open the website → **Dashboard / Plan details** and copy the **IP address** of the hosting.
2. In GoDaddy → your domain → **DNS** → **DNS Records**:
   - Edit the **A** record with name **@** → set the value to the Hostinger IP. Delete any other `@` A records (e.g. "Parked").
   - Edit the **CNAME** record with name **www** → value `yourdomain.com`.
   - Leave MX (email) records alone.
3. Under GoDaddy's **Forwarding**, make sure no domain forwarding is turned on.

## Step 4: Wait, then turn on SSL (https)

1. DNS changes take from a few minutes up to 24–48 hours (nameserver changes take longer).
   You can check progress at dnschecker.org.
2. Once `yourdomain.com` opens the site, go to hPanel → **Security → SSL** and install the free SSL
   for the domain (Hostinger often does this automatically).
3. When SSL shows **Active**, switch on **Force HTTPS** on the same page.

## Updating the site later

Upload the changed files into `public_html` again, overwriting the old ones.
If the page doesn't change in your browser, hard-refresh (Ctrl+Shift+R).
