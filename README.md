<img width="907" height="509" alt="image" src="https://github.com/user-attachments/assets/663fb5c4-8098-4ba8-94cb-7991ad0fe901" />

# Dispatch — Bulk Mail Sender

A single-page tool for sending the same email to a list of people, one at a time, using your own free [EmailJS](https://www.emailjs.com) account. No backend, no database — everything runs in your browser.

**Live site:** https://bulk-emailer-pi.vercel.app/

---

## What it does

- Send one message to many recipients, personalized with each person's name
- Paste your EmailJS credentials directly into the page (nothing is stored or sent anywhere except EmailJS)
- Live "manifest" table shows Pending → Sending → Sent/Failed status per recipient
- Adjustable delay between sends to stay under EmailJS's free-tier rate limits

---

## Setup — connect your free EmailJS account

You need three values from EmailJS before the site can send anything: a **Public Key**, a **Service ID**, and a **Template ID**.

1. **Create an account** at [emailjs.com](https://www.emailjs.com) — free plan includes 200 emails/month.
2. **Add an email service**: Dashboard → *Email Services* → *Add New Service* → connect Gmail, Outlook, or your own SMTP. This is the account your emails will actually send from.
3. **Create a template**: Dashboard → *Email Templates* → *Create New Template*.
   - **Subject** field: `{{subject}}`
   - **Content** field: `Hi {{to_name}}, {{message}}`
   - **To Email** field (usually under a Settings tab): `{{to_email}}`
   - Save the template.
4. **Copy your credentials**:
   - Public Key → *Account* → *General*
   - Service ID → next to the service you created
   - Template ID → next to the template you created
5. Paste all three into the **Connection** panel on the site.

---

## How to use it

1. Fill in your name, subject, and message in the **Compose** panel.
2. Paste recipients into the **Recipients** box, one per line:
   ```
   jane@example.com, Jane
   raj@example.com, Raj
   sam@example.com
   ```
   The name after the comma is optional — it fills in `{{to_name}}` in your template.
3. Set the delay between sends (2 seconds or more is recommended).
4. Click **Send to all** and watch the manifest update as each email goes out.

---

## Important notes

- **Only email people who've opted in.** Sending unsolicited bulk email breaks EmailJS's terms of service and anti-spam laws (CAN-SPAM, GDPR), and can get your connected email account suspended.
- Free EmailJS accounts are capped at 200 emails/month and rate-limited per second — the delay setting exists to respect that.
- Nothing typed into the page is saved or transmitted anywhere except directly to EmailJS's API. Refreshing the page clears everything.

---

## Tech

Single static `index.html` file — HTML, CSS, and vanilla JavaScript. Calls the EmailJS REST API (`https://api.emailjs.com/api/v1.0/email/send`) directly via `fetch()`, so no SDK or backend server is required. Hosted on Vercel as a static site.

### Running locally

Just open `index.html` in a browser, or serve it locally:

```bash
npx serve .
```

### Deploying

Deploy as-is to Vercel, Netlify, GitHub Pages, or any static host. If deploying to Vercel, make sure the entry file is named `index.html` at the project root — Vercel serves that file at your root URL by default.
