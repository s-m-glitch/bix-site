# Bix — Landing Page

Marketing landing page for [trybix.com](https://trybix.com).

## Stack

Plain HTML/CSS/JS — no framework, no build step. Single file.

## Structure

```
bix-site/
├── index.html      # The entire site
└── README.md
```

## Local Preview

Open `index.html` directly in your browser. No server needed.

## Deploying to Vercel

```bash
# Install Vercel CLI (one time)
npm i -g vercel

# Deploy
vercel --prod
```

On first deploy, Vercel will prompt you to link a project. Select or create `bix-landing`.

## Custom Domain

1. In Vercel dashboard → Settings → Domains → add `trybix.com`
2. Copy the DNS records Vercel provides
3. Add them in your domain registrar (Cloudflare recommended)
4. SSL provisions automatically

## Updating the Site

Edit `index.html`, then redeploy:

```bash
vercel --prod
```

## Calendly

Demo booking links to: `https://calendly.com/sm-getbixby/bix-demo`

To update, search for `calendly.com/sm-getbixby/bix-demo` in `index.html` and replace all instances.

## Fonts

- **JetBrains Mono** — loaded from Google Fonts (all weights 200–700)

## Key Sections

| # | Section | Notes |
|---|---------|-------|
| 1 | Hero | Light background, organic gradient blobs |
| 2 | Competitor callout | Names Textura, GCPay, Procore Pay |
| 3 | Standard Platform | 5 feature cards |
| 4 | Pricing | Free vs. With Bix |
| 5 | Meet Bix | Agent loop diagram, dark section |
| 6 | Social proof | |
| 7 | Final CTA | Dark background, Calendly popup |
