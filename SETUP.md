# GENSIBLE: setup and launch

The site runs on Next.js with a Postgres database. It works on this computer with no accounts. To put it online you need a host (Vercel is used below) and a Supabase project. Razorpay and Google Sheets are optional and can be added later.

## 1. Run it on this computer

Needs Node.js 20.9 or newer.

```powershell
npm install
```

```powershell
npm run dev
```

- Shop: http://localhost:3000
- Admin: http://localhost:3000/admin

The first sign-in uses `ADMIN_INITIAL_USERNAME` and `ADMIN_INITIAL_PASSWORD` from `.env.local`. You must choose a new password before any admin page opens.

Local data lives in `.data/` (database) and `storage/` (uploads). It is separate from the online shop. Stop the dev server before running the scripts in this guide.

## 2. Database and image storage (Supabase)

1. Create a project at supabase.com. Choose the Mumbai region for customers in India. Save the database password.
2. Open **Connect** and copy the **Transaction pooler** connection string (port 6543). Put your password in it. This is `DATABASE_URL`.
3. Open **Storage**, create a bucket called `media` and make it **Public**. It only holds shop images.
4. Open **Project Settings, API**. Copy the project URL (`SUPABASE_URL`) and the secret `service_role` key (`SUPABASE_SERVICE_ROLE_KEY`).
5. Put these in `.env.local` on this computer, and check that the two `ADMIN_INITIAL_` values are set.
6. Create the tables, the first admin and the starting products:

```powershell
npm run db:setup
```

It is safe to run again: it never overwrites existing data. Afterwards, remove `DATABASE_URL` from `.env.local` if you want local work to use local data again.

Row level security is switched on for every table with no public access, so customer data can only be read by the website's server.

**Recommended:** download the SSL certificate from Supabase under **Database, Settings** and set it as `DATABASE_SSL_CA`. Without it the connection is encrypted, but the server's identity is not checked.

## 3. Put it online (Vercel)

1. Push this folder to a private GitHub repository. `.env.local`, `.data/` and `storage/` are ignored and must stay that way.
2. In Vercel choose **Add New, Project** and import the repository.
3. Add the environment variables below, then deploy.
4. Add your domain under **Settings, Domains**. Set `SITE_URL` to it and deploy again.

| Variable | Needed | What it is |
| --- | --- | --- |
| `SITE_URL` | Yes | Your address, such as `https://yourdomain.com` |
| `DATABASE_URL` | Yes | From step 2 |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Yes | Image uploads |
| `SUPABASE_BUCKET` | No | Only if the bucket is not called `media` |
| `DATABASE_SSL_CA` | Recommended | Supabase certificate, with `\n` for new lines |
| `CRON_SECRET` | Yes | Any long random text |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET` | For online payment | Step 5 |
| `GOOGLE_SHEETS_WEBHOOK_URL`, `GOOGLE_SHEETS_SECRET` | For Sheets | Step 4 |

Do not add the `ADMIN_INITIAL_` values to Vercel. `db:setup` has already used them.

Every change to a variable needs a new deployment. Vercel's free plan is meant for non-commercial sites, so check which plan your shop needs.

`vercel.json` runs a daily job that retries failed Google Sheets updates and releases stock from unpaid online orders. Both also happen after new orders and when you use the admin panel. On a paid plan you can change its schedule to `*/10 * * * *`.

## 4. Google Sheets

1. Create a Google Sheet and keep it private. Do not share it publicly.
2. Open **Extensions, Apps Script**. Delete what is there and paste in all of `integrations/google-apps-script.gs`.
3. Open **Project Settings, Script Properties**. Add a property called `SECRET` with a long random value.
4. Choose **Deploy, New deployment, Web app**. Set **Execute as** to **Me** and **Who has access** to **Anyone**. Google will ask you to authorise it.
5. Copy the address ending in `/exec`.
6. Set `GOOGLE_SHEETS_WEBHOOK_URL` to that address and `GOOGLE_SHEETS_SECRET` to the same secret, then redeploy.
7. In the admin open **Google Sheets** and press **Send everything waiting**.

"Anyone" lets your website reach the script. The script rejects any request without the secret, and it only writes rows, so nobody can read the sheet through it.

There is one row for each product in an order, with all 20 columns. Sending an order again updates its rows. If you edit the script later, use **Manage deployments, Edit, New version**, so the address stays the same.

## 5. Razorpay

Cash on Delivery works without this. Online payment appears at checkout once the keys are set.

1. In the Razorpay dashboard switch to **Test mode** and create API keys. Set `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET`.
2. Under **Webhooks** add `https://yourdomain.com/api/razorpay/webhook`. Choose the events `payment.captured` and `order.paid`, and set a secret. Use the same value for `RAZORPAY_WEBHOOK_SECRET`.
3. Set payment capture to **automatic**.
4. Redeploy and place a test order with one of Razorpay's published test cards.
5. Repeat with **Live mode** keys when Razorpay has approved your account.

An online order is only accepted after the server has checked the payment with Razorpay. Refunds are made in the Razorpay dashboard. Then use **mark it as refunded** on the order.

## 6. Before you open the shop

The admin dashboard lists what is missing. Also check:

- **Prices, stock and size chart.** The starting values are placeholders.
- **Shipping charge** and the free shipping limit, under **Website, Shipping and payment**.
- **Policies.** They are drafts with a 7-day return window, not legal advice. Have them reviewed.
- **Business name, address and GSTIN**, under **Website, Contact**. They print on invoices.
- **Hoodies and accessories.** They show "In development" with an email sign-up until you publish products in them.
- Place one real order yourself, then cancel it.

## 7. Everyday help

**Forgot the admin password?** With `DATABASE_URL` set in `.env.local`, this prints a temporary password and signs out every session:

```powershell
npm run admin:reset -- YOUR_USERNAME
```

**Too many wrong sign-ins** lock the form for a while. Wait, then try again.

**An order is not in the sheet?** Open **Google Sheets** in the admin to see the reason and press **Send now**. The order itself is always safe in the database.

**Backups.** Check that your Supabase plan includes them. You can also export orders as CSV from the Orders page.

**Check the code after changes:**

```powershell
npm test
```

```powershell
npm run build
```
