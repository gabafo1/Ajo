Here’s a complete rewrite you can drop into `README.md`:

```markdown
# Balajo (Alajo)

**Digital Ajo / Esusu savings circles — transparent, automated, and secure.**

Balajo makes it easy to manage traditional rotating savings groups (known as *Ajo*, *Esusu*, *Alajo*, *Susu*, etc.) from creation and contributions through to payouts.

Live demo: [https://ajo-satw.vercel.app](https://ajo-satw.vercel.app)

---

## How it works

1. **Create or join a group**  
   Set contribution amount, cycle length, max members, and rules. Invite members by email or phone.

2. **Contribute on schedule**  
   Members pay their agreed amount each cycle. Payments are tracked, recorded in a double-entry ledger, and secured.

3. **Receive payouts in rotation**  
   When it’s a member’s turn, the pooled funds are scheduled and paid out. The platform handles the cycle transparently.

---

## Features

- **Group management** — Create public/private groups, roles (owner / admin / member), rotation order, invites
- **Cycles & contributions** — Configurable cycle duration, contribution tracking, status (pending / completed / failed)
- **Automated payouts** — Scheduled payouts with approval flow and bank account support
- **Double-entry ledger** — Proper debit/credit accounting for wallets, group pools, escrow, and platform revenue
- **Subscriptions** — Free, Community, and Enterprise plans (Stripe)
- **Payments** — Paystack for contributions & payouts (Africa-focused)
- **KYC** — BVN / NIN support for identity verification
- **Reputation & risk** — User reputation scores, missed/late payment tracking, risk flags, collateral
- **Notifications** — Email (Resend) + SMS (Termii) with user preferences
- **Audit logs** — Full action history for transparency and compliance
- **Organizations** — Multi-group / team support
- **Cron jobs** — Missed-payment checks and notification workers (Vercel Cron)

---

## Tech Stack

| Area              | Technology                          |
|-------------------|-------------------------------------|
| Framework         | Next.js 15 (App Router) + React 19  |
| Language          | TypeScript                          |
| Auth              | Clerk                               |
| Database          | Neon (PostgreSQL) + Drizzle ORM     |
| Payments          | Paystack + Stripe                   |
| Email / SMS       | Resend + Termii                     |
| UI                | Tailwind CSS + shadcn/ui + Recharts |
| Hosting           | Vercel                              |

---

## Getting Started

### Prerequisites

- Node.js 18+
- A Neon (or other Postgres) database
- Clerk, Paystack, Stripe, Resend, and (optionally) Termii accounts

### 1. Clone the repository

```bash
git clone https://github.com/gabafo1/ajo.git
cd ajo
```

### 2. Install dependencies

```bash
npm install
# or yarn / pnpm / bun
```

### 3. Environment variables

Copy the example file and fill in your values:

```bash
cp .env.example .env
```

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | Neon / Postgres connection string |
| `NEXT_PUBLIC_APP_URL` | App URL (e.g. `http://localhost:3000`) |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk publishable key |
| `CLERK_SECRET_KEY` | Clerk secret key |
| `CLERK_WEBHOOK_SECRET` | Clerk webhook signing secret |
| `PAYSTACK_SECRET` | Paystack secret key |
| `RESEND_API_KEY` | Resend API key |
| `CONTACT_INBOX_EMAIL` | Contact form destination (optional) |
| `CONTACT_FROM_EMAIL` | From address for contact emails |
| `RESEND_INVITE_FROM` | From address for group invites |
| `STRIPE_SECRET_KEY` | Stripe secret key |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook secret |
| `STRIPE_COMMUNITY_MONTHLY_PRICE_ID` | Stripe price IDs for plans |
| `STRIPE_COMMUNITY_YEARLY_PRICE_ID` | |
| `STRIPE_ENTERPRISE_MONTHLY_PRICE_ID` | |
| `STRIPE_ENTERPRISE_YEARLY_PRICE_ID` | |
| `TERMII_API_KEY` | Termii SMS API key (optional) |
| `CRON_SECRET` | Bearer token for protecting cron endpoints |

### 4. Database setup

```bash
# Generate / apply migrations
npx drizzle-kit generate
npx drizzle-kit migrate

# Or push schema directly during development
npx drizzle-kit push
```

### 5. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

---

## Project Structure

```
src/
├── app/                  # Next.js App Router
│   ├── (dashboard)/      # Authenticated dashboard (groups, ajo, transactions, admin…)
│   ├── (actions)/        # Server actions
│   ├── api/              # API routes (payments, webhooks, cron, KYC…)
│   ├── onboarding/       # User onboarding flow
│   ├── pricing/          # Subscription plans
│   └── Home/             # Landing page sections
├── components/ui/        # shadcn/ui components
├── db/                   # Drizzle schema + connection
├── services/             # Business logic
│   ├── ledger.ts         # Double-entry posting
│   ├── cycleEngine.ts    # Cycle completion checks
│   ├── payout*.ts        # Payout scheduling & processing
│   ├── reputation.ts     # Trust scores
│   ├── riskEngine.ts     # Risk evaluation
│   └── ...
├── hooks/                # React hooks
├── lib/                  # Utilities
├── types/                # Shared TypeScript types
└── middleware.ts         # Auth, onboarding & role protection
```

---

## Scripts

| Command           | Description                    |
|-------------------|--------------------------------|
| `npm run dev`     | Start dev server (Turbopack)   |
| `npm run build`   | Production build               |
| `npm run start`   | Start production server        |
| `npm run lint`    | Run ESLint                     |

---

## Cron Jobs (Vercel)

Configured in `vercel.json`:

- `/api/cron/missed-payments` — daily at 21:00 UTC  
- `/api/cron/notifications` — daily at 21:00 UTC  

Protect these routes with the `CRON_SECRET` bearer token.

---

## Security Notes

- All sensitive financial operations use a double-entry ledger.
- Cron and webhook endpoints should always verify signatures / secrets.
- KYC data (BVN, NIN) and bank details should be treated as highly sensitive; consider encryption at rest for production.
- Role and onboarding state are stored in Clerk session metadata — never trust client-supplied role claims.

---

## Roadmap / Known Areas for Improvement

- Expand cycle engine (late fees, defaults, partial payments)
- Tighten ledger ↔ balance consistency (update balances inside the same transaction)
- Add automated tests for critical money paths
- Production hardening (encryption for PII, more comprehensive audit coverage)
- Documentation for API and webhook payloads

---

## Contributing

Contributions, issues, and feature requests are welcome.  
Feel free to open an issue or submit a pull request.

1. Fork the repo  
2. Create your feature branch (`git checkout -b feature/amazing-feature`)  
3. Commit your changes  
4. Push to the branch  
5. Open a Pull Request  

---

## License

Private / All rights reserved (update this if you open-source the project).

---

Built with ❤️ for communities that save together.
```

### Quick notes for you
- I standardized on **Balajo** as the product name and explained the traditional names (Ajo / Esusu / Alajo).
- Fixed the `DATABASE_URL` typo that exists in the current `.env.example`.
- Included realistic setup steps matching your actual stack and scripts.
- Kept the tone professional but approachable.

Would you like any adjustments (shorter version, more technical depth, badges, screenshots section, different primary name, etc.)?
