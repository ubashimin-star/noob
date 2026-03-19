## The Verified Post

Production-ready article website built with:

- **Frontend**: Next.js (App Router) + Tailwind CSS
- **CMS**: Sanity Studio (embedded at `/studio`)
- **Hosting**: Vercel

## Getting Started

### 1) Install dependencies

```bash
npm install
```

### 2) Generate logo assets (SVG → PNG)

```bash
npm run generate:assets
```

This generates:

- `public/logo.png` (used in the header)
- `public/favicon.png` (site icon)
- `src/app/icon.png` + `src/app/apple-icon.png` (Next.js icons)
- `public/demo/*.jpg` (nice-looking demo images)

### 3) Configure environment variables (optional but recommended)

Copy `.env.example` to `.env.local`:

```bash
cp .env.example .env.local
```

If you haven’t created a Sanity project yet, you can still run the site in **demo mode** (it will use local demo articles).

### 4) Run locally

```bash
npm run dev
```

Open `http://localhost:3000`.

## CMS / Admin (Sanity Studio)

- Studio runs at `http://localhost:3000/studio`
- Create / edit / delete articles
- Fields include: title, slug, excerpt, publish date, images, categories, tags, rich text content, optional tweet URL/ID, affiliate link fields, SEO fields
- Sanity provides a built-in “draft” workflow so you can preview and publish when ready

### Connecting Sanity

1. Create a Sanity project + dataset in the Sanity dashboard
2. Put your values in `.env.local`:
   - `NEXT_PUBLIC_SANITY_PROJECT_ID`
   - `NEXT_PUBLIC_SANITY_DATASET`
   - `NEXT_PUBLIC_SANITY_API_VERSION`
3. Restart `npm run dev`

## Monetization

- **AdSense**: The article page includes three responsive placeholders (top/middle/bottom) in `src/components/ads/AdSlot.tsx`. Replace with your AdSense units.
- **Affiliate links**: Each article supports an affiliate button (label + URL) via CMS fields, and you can also include affiliate links directly in the article content.

## Tweet embed (optional)

If an article has a Tweet URL/ID:

- The tweet is embedded using Twitter’s widget
- Basic stats (likes/retweets/replies) are fetched via `src/app/api/tweet-stats/route.ts`

If Twitter changes the public stats endpoint, the UI will degrade gracefully.

## Deploy to Vercel

1. Push the project to GitHub
2. Import into Vercel
3. Set environment variables in Vercel (same as `.env.local`)
4. Deploy

## Folder structure (high level)

- `src/app/`: routes (homepage, article page, studio, API)
- `src/components/`: UI components (header/footer, carousel, cards, ads, tweet embed)
- `src/lib/`: content fetching, Sanity client/queries, utilities
- `sanity/`: Sanity schemas


You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
