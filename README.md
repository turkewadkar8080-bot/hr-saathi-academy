# HR Saathi Academy website starter

A responsive single-page homepage and course catalogue with:
- 8 planned premium course tracks
- Course category filters
- Free HR tools section
- ₹999/year membership section
- FAQ and responsive mobile layout

## Preview
Open `index.html` in a browser.

## Important
The membership button is a preview only. This starter does not yet process payments, create accounts, send emails, protect premium lessons, or grant access. Do not accept live payments until the backend and payment verification are implemented.

## Publish
Push this project to GitHub, then connect the repository to a commercial-use static host such as Cloudflare Pages. GitHub Pages terms restrict sites primarily intended for commercial transactions, so use GitHub for source control, not as the paid membership production host.

## Production architecture
- Static frontend: this page
- Host: Cloudflare Pages
- Backend: Cloudflare Worker or serverless backend
- Authentication and member database: Firebase or Supabase
- Payments: approved Razorpay/Cashfree merchant account
- Webhook: server-side payment verification
- Email: transactional email provider
- Premium lessons: protected routes and private media/resources

Before launch, publish Terms, Privacy, Refund/Cancellation and contact pages; verify merchant KYC and settlement account; implement payment webhook, account activation email, premium access and expiry; test successful, failed and duplicate payments.
