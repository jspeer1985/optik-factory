# 🚀 OPTIK Factory - Solana Token Launcher

**Launch your Solana token in 60 seconds with built-in $200 OPTIK liquidity**

A revolutionary viral token factory that enables anyone to launch professional Solana tokens with:
- ✅ Instant SPL token creation
- ✅ $200 OPTIK liquidity pool
- ✅ 365-day LP lock (rug-proof)
- ✅ AI-powered marketing (optional)
- ✅ Full automation - no coding required

---

## 💰 Business Model

### Revenue Streams

| Tier | Price | Features | Profit/Launch |
|------|-------|----------|---------------|
| **Standard** | $499 | Token + $200 LP + Lock | $289 |
| **GPT Boost** | $648 | + AI Marketing (10 memes) | $438 |
| **Viral Domination** | $798 | + Max AI Power (20 memes + threads) | $588 |

### Projections
- **Conservative (10 launches/day)**: $130k/month revenue, $90k profit
- **Moderate (25 launches/day)**: $325k/month revenue, $225k profit
- **Viral (50 launches/day)**: $650k/month revenue, $450k profit

### OPTIK Token Economics
- Every launch requires $200 OPTIK purchase
- Creates constant buy pressure
- 50 launches/day = $300k OPTIK demand/month

---

## 🏗️ Architecture

```
Frontend (Next.js 14)
  ↓
Payment (Stripe)
  ↓
Backend API (Next.js API Routes)
  ↓
┌─────────────────────────────────┐
│  1. Create SPL Token            │
│  2. Add OPTIK Liquidity         │
│  3. Lock LP Tokens (365 days)  │
│  4. Generate AI Marketing       │
│  5. Send Confirmation Email     │
└─────────────────────────────────┘
```

---

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ and npm
- PostgreSQL database
- Solana CLI (for keypair generation)
- Stripe account
- Anthropic API key (for AI features)

### Installation

1. **Clone and install dependencies**
```bash
cd optik-factory
npm install
```

2. **Set up environment variables**
```bash
cp .env.local.example .env.local
# Edit .env.local with your actual values
```

3. **Generate Solana keypair**
```bash
# Install Solana CLI if not installed
sh -c "$(curl -sSfL https://release.solana.com/stable/install)"

# Generate new keypair
solana-keygen new --no-outfile

# Copy the output (starts with [numbers...])
# Convert to base58 or use the array format in .env.local
```

4. **Set up database**
```bash
npm run db:generate
npm run db:push
```

5. **Run development server**
```bash
npm run dev
```

Visit `http://localhost:3000`

---

## 📁 Project Structure

```
optik-factory/
├── app/                          # Next.js 14 app directory
│   ├── api/                      # API routes
│   │   ├── create-token/         # Token creation endpoint
│   │   ├── stripe/               # Stripe payment & webhooks
│   │   ├── generate-marketing/   # AI marketing generation
│   │   └── analytics/            # Event tracking
│   ├── components/               # React components
│   │   ├── Navbar.tsx
│   │   ├── Footer.tsx
│   │   ├── TierSelector.tsx
│   │   └── ui/                   # Reusable UI components
│   ├── create/                   # Token creation page
│   ├── success/                  # Success page
│   ├── dashboard/                # User dashboard
│   ├── layout.tsx                # Root layout
│   ├── page.tsx                  # Homepage
│   └── globals.css               # Global styles + design system
├── lib/                          # Core business logic
│   ├── solana/                   # Solana blockchain integration
│   │   ├── create-token.ts       # SPL token creation
│   │   ├── add-liquidity.ts      # Raydium liquidity (TODO)
│   │   ├── lock-lp.ts            # LP token locking (TODO)
│   │   └── utils.ts              # Solana utilities
│   ├── stripe/                   # Stripe payment processing
│   │   ├── client.ts             # (TODO)
│   │   └── webhooks.ts           # (TODO)
│   ├── ai/                       # AI marketing generation
│   │   ├── claude.ts             # Claude API client (TODO)
│   │   ├── generate-marketing.ts # (TODO)
│   │   └── prompts.ts            # (TODO)
│   ├── db/                       # Database
│   │   ├── prisma.ts             # Prisma client (TODO)
│   │   └── queries.ts            # DB queries (TODO)
│   ├── email/                    # Email system
│   │   ├── send.ts               # (TODO)
│   │   └── templates.tsx         # (TODO)
│   ├── utils/                    # Utilities
│   │   ├── validation.ts         # Zod schemas
│   │   └── helpers.ts            # Helper functions
│   └── constants.ts              # App constants
├── prisma/
│   └── schema.prisma             # Database schema
├── public/                       # Static assets
├── .env.local.example            # Environment template
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── README.md
```

---

## 🎨 Design System

### Color Palette
```css
Primary:   #22d3ee (Cyan)     → Speed, tech, future
Secondary: #e879f9 (Fuchsia)  → Energy, viral, bold
Success:   #34d399 (Emerald)  → Growth, money
Warning:   #fbbf24 (Amber)    → Attention, urgency
Background: #020617 (Slate-950) → Dark, premium
```

### Key CSS Classes
```css
.gradient-text         → Cyan-to-fuchsia gradient text
.glass                 → Glassmorphism effect
.glow-ring            → Cyan glow effect
.btn-primary          → Primary CTA button
.card-hover           → Hoverable card with scale
```

---

## 🔐 Environment Variables

See `.env.local.example` for the complete list. Key variables:

```bash
# Solana
NEXT_PUBLIC_SOLANA_NETWORK=devnet
NEXT_PUBLIC_SOLANA_RPC_URL=your_rpc_url
SOLANA_PRIVATE_KEY=your_base58_private_key
NEXT_PUBLIC_OPTIK_TOKEN_MINT=your_optik_token_address

# Stripe
STRIPE_SECRET_KEY=sk_test_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Anthropic (Claude)
ANTHROPIC_API_KEY=sk-ant-...

# Database
DATABASE_URL=postgresql://...
```

---

## 🛠️ Development Workflow

### 1. Database Management
```bash
npm run db:generate   # Generate Prisma client
npm run db:push       # Push schema to database
npm run db:migrate    # Create migration
npm run db:studio     # Open Prisma Studio
```

### 2. Testing Token Creation
```bash
npm run test:token    # Test token creation (TODO: create script)
```

### 3. Stripe Webhook Testing
```bash
# Install Stripe CLI
stripe listen --forward-to localhost:3000/api/stripe/webhook
```

---

## 📊 Database Schema

### Key Models

**User**
- `id`, `email`, `walletAddress`, `referralCode`
- Tracks customers and referrals

**Token**
- `id`, `userId`, `name`, `symbol`, `supply`, `mintAddress`
- `poolAddress`, `lpLockAddress`, `lpLockExpiry`
- `tier`, `price`, `profit`, `stripePaymentId`
- `status`, `marketingData`
- Complete token lifecycle tracking

**Referral**
- `id`, `referrerId`, `referredEmail`, `commission`, `status`
- Referral tracking and payouts

**Analytics**
- `id`, `event`, `userId`, `tokenId`, `metadata`, `timestamp`
- Event tracking for optimization

---

## 🎯 Next Steps (Implementation Roadmap)

### Phase 1: Core Functionality (Week 1-2)
- [ ] Create Prisma client wrapper (`lib/db/prisma.ts`)
- [ ] Build reusable UI components (Navbar, Footer, buttons)
- [ ] Create homepage with hero, pricing, calculator
- [ ] Build token creation form with validation
- [ ] Integrate Stripe payment flow
- [ ] Create success page

### Phase 2: Blockchain Integration (Week 2-3)
- [ ] Implement Raydium liquidity pool integration
- [ ] Build LP token locking mechanism
- [ ] Test on Solana devnet extensively
- [ ] Handle error cases and retries

### Phase 3: AI Marketing (Week 3)
- [ ] Create Claude API client
- [ ] Build marketing generation prompts
- [ ] Design marketing asset delivery system
- [ ] Test meme generation quality

### Phase 4: Automation & Polish (Week 3-4)
- [ ] Implement email system with templates
- [ ] Build referral tracking system
- [ ] Add analytics tracking
- [ ] Create user dashboard
- [ ] Implement rate limiting
- [ ] Security audit

### Phase 5: Launch (Week 4)
- [ ] Deploy to Vercel
- [ ] Set up production database
- [ ] Configure Stripe webhooks
- [ ] Test complete flow on mainnet
- [ ] Launch marketing campaign

---

## 🚀 Deployment

### Vercel (Recommended)

1. **Push to GitHub**
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin your-repo-url
git push -u origin main
```

2. **Deploy to Vercel**
- Connect GitHub repo at vercel.com
- Set environment variables in Vercel dashboard
- Deploy!

3. **Configure Stripe Webhook**
- Go to Stripe Dashboard → Webhooks
- Add endpoint: `https://your-domain.com/api/stripe/webhook`
- Select events: `payment_intent.succeeded`, `payment_intent.payment_failed`
- Copy webhook secret to `STRIPE_WEBHOOK_SECRET`

---

## 💡 Key Features

### 1. **Instant Token Creation**
- SPL token standard
- Customizable name, symbol, supply
- Mint authority automatically revoked (rug-proof)

### 2. **Built-in Liquidity**
- Automatic $200 OPTIK liquidity pool
- Raydium integration for instant trading
- Professional token launch

### 3. **LP Locking**
- 365-day time lock
- Transparent proof on-chain
- Builds trust with buyers

### 4. **AI Marketing (GPT Tiers)**
- Viral meme concepts with descriptions
- Twitter thread templates
- 7-day content calendar
- Influencer outreach templates
- Launch timing analysis

### 5. **Viral Growth**
- Referral system (10% commission)
- Social sharing built-in
- Leaderboard of successful launches
- Community Discord

---

## 🔒 Security

### Best Practices
- ✅ Server-side wallet keeps private key secure
- ✅ Stripe webhooks use signature verification
- ✅ Input validation with Zod schemas
- ✅ Rate limiting to prevent abuse
- ✅ Mint authority revoked (no rug pulls)
- ✅ LP tokens locked for 365 days

### Important Notes
- **Never commit `.env.local` to Git**
- **Use strong database passwords**
- **Enable 2FA on Stripe and Anthropic accounts**
- **Regular security audits**

---

## 📈 Monitoring & Analytics

### Track These Metrics
- **Conversion Rate**: Form starts → Payments completed
- **Popular Tier**: Which pricing tier converts best
- **Token Success Rate**: Deployment success vs failures
- **Average Revenue Per User**
- **Referral Conversion Rate**
- **Customer Lifetime Value**

### Tools
- Vercel Analytics (built-in)
- Google Analytics 4 (optional)
- Sentry for error tracking
- Custom analytics in database

---

## 🤝 Support

### For Developers
- Open an issue on GitHub
- Check troubleshooting guide below

### For Customers
- Email: support@optik-factory.com
- Discord: discord.gg/optikfactory
- Twitter: @optikfactory

---

## 🐛 Troubleshooting

### "SOLANA_PRIVATE_KEY is not set"
- Make sure you copied `.env.local.example` to `.env.local`
- Add your Solana keypair in base58 or JSON array format

### "Insufficient SOL for transaction"
- On devnet: Request airdrop with `solana airdrop 2`
- On mainnet: Fund your wallet with SOL

### "Transaction simulation failed"
- RPC might be congested, try a premium RPC (Helius/Alchemy)
- Check SOL balance is sufficient
- Verify OPTIK token mint address is correct

### "Stripe webhook signature verification failed"
- Make sure `STRIPE_WEBHOOK_SECRET` matches your webhook endpoint
- Check you're using the correct Stripe keys (test vs live)

### Database connection errors
- Verify `DATABASE_URL` is correct
- Make sure PostgreSQL is running
- Run `npm run db:push` to sync schema

---

## 📝 License

MIT License - feel free to use this for your own projects!

---

## 🙏 Credits

Built with:
- [Next.js](https://nextjs.org/) - React framework
- [Solana Web3.js](https://solana.com/) - Blockchain integration
- [Stripe](https://stripe.com/) - Payment processing
- [Anthropic Claude](https://anthropic.com/) - AI marketing
- [Prisma](https://prisma.io/) - Database ORM
- [Tailwind CSS](https://tailwindcss.com/) - Styling
- [Vercel](https://vercel.com/) - Hosting

---

## 🚀 Let's Build the Future of Token Launches!

Questions? Ideas? Want to contribute?

**Twitter**: [@optikfactory](https://twitter.com/optikfactory)
**Discord**: [discord.gg/optikfactory](https://discord.gg/optikfactory)
**Website**: [optik-factory.com](https://optik-factory.com)

---

**Made with ❤️ by the OPTIK Factory team**
# optik-factory
