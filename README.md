# Phishing Checker

A single-page tool that helps users spot phishing emails. Paste the email source, or drop a `.eml` / `.msg` file, to get a risk score with plain-language explanations.

**Privacy:** everything runs in the browser. A Content-Security-Policy blocks all network requests, so email content never leaves the user's machine.

## What it checks
- **Sender:** SPF / DKIM / DMARC / Microsoft compauth results, brand impersonation in the display name, look-alike domains, Reply-To mismatches, free-mail senders, fake "RE:" subjects.
- **Links:** text that doesn't match the real destination, IP addresses, the `@` trick, punycode, shorteners, free hosting, suspicious TLDs, direct downloads. Microsoft Safe Links are unwrapped first.
- **Attachments:** executables and scripts, HTML attachments, macro documents, archives, double extensions, RTLO tricks.
- **Wording (English and Greek):** urgency, threats, credential or OTP requests, payment or IBAN changes, parcel scams.

## Deploy
Static site, no build step. On Vercel: import the repo, set the framework preset to **Other**, then deploy.

## Configure
Edit `DEFAULT_TRUSTED` (trusted domains) and `DEFAULT_REPORT` (reporting instructions) in `index.html`. Users can also change these under **Settings** on the page; their changes are stored in their own browser only.
