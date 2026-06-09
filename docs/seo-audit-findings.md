# ShillongCafeMap — SEO Audit Findings & CafeDetailModal Fix Plan

## What's Actually Good Right Now ✅

Your SEO setup is more advanced than most indie platforms at this stage. Here's what's working well:

- **SEO.tsx is solid** — it dynamically updates `document.title`, meta description, canonical, OG tags, and injects JSON-LD per tab via `useEffect`. This is the right pattern for a Vite SPA.
- **PAGE_SEO presets are well-written** — all 7 tab pages have keyword-rich, distinct titles and descriptions (120–160 chars) targeting real search queries like *Khasi Food in Shillong — Jadoh, Dohneiiong, Tungrymbai*.
- **FAQBlock + faqPageSchema** — you have a FAQPage JSON-LD schema component ready to use, and native `<details><summary>` which Google indexes directly.
- **index.html baseline** — after yesterday's commit, it now has correct geo meta tags, preconnect hints, fixed OG image ratio, and an ItemList schema for the top 10 cafés.
- **sitemap.xml** — fixed namespace, all 49 cafés listed, `<lastmod>` added.

---

## What's Still the Biggest Weakness ⚠️

The single biggest SEO problem right now is this line in your own SEO.tsx comment:

> *"Server-side rendering would be better for Googlebot, but Google has rendered JS pages reliably for years and the static `<head>` in index.html still provides the baseline crawl signal."*

This is partially true but optimistic. The real gap is:

| Problem | Impact |
|---|---|
| All 49 café pages (`/cafe/rynsan-cafe` etc.) have no individual meta tags — they all share the homepage `index.html` title | Google sees every café page as a duplicate of the homepage — they won't rank individually |
| `CafeDetailModal.tsx` (48KB) renders café content inside a modal/overlay, not at a dedicated URL | Google may not even treat `/cafe/rynsan-cafe` as a distinct page |
| The `SEO.tsx` useEffect fires after JS loads — Googlebot's first wave sees only the generic `index.html` title | Café pages may be indexed with wrong titles/descriptions for weeks |
| No Restaurant JSON-LD on individual café pages | Missing rich result eligibility (star ratings, hours, map pins in SERPs) |

---

## Priority Ranking: What to Fix Next

```
1. 🔴 CRITICAL  — Add <SEO> component inside CafeDetailModal
                   with per-café title, description & Restaurant JSON-LD
                   → This alone unlocks 49 individually rankable pages

2. 🟠 HIGH      — Add FAQBlock to cuisine & neighborhood pages
                   → Quick win for featured snippet / People Also Ask

3. 🟡 MEDIUM    — Add ModuleSummary text under the InteractiveMap
                   → Makes map content crawlable as text

4. 🟢 LOW       — Submit sitemap to Google Search Console
                   → No code needed, 5-minute task
```

---

## The One Thing to Do Today

Open `src/components/CafeDetailModal.tsx` and add a `<SEO>` call at the top of the rendered JSX, like this:

```tsx
import SEO from './SEO';
import { buildCafeSchema } from '../utils/cafeSchema'; // (to be created)

// Inside the modal component, before the visible UI:
<SEO
  title={`${cafe.name} — Café in ${cafe.district}, Shillong`}
  description={`${cafe.name} is located in ${cafe.district}, Shillong. ${
    cafe.tagline || cafe.description?.slice(0, 110)
  }`}
  canonical={`https://shillongcafemap.in/cafe/${cafe.slug}`}
  image={`https://shillongcafemap.in/cafe-photos/${cafe.slug}/hero-0.jpg`}
  breadcrumbs={[
    { name: 'Home', url: 'https://shillongcafemap.in/' },
    { name: 'Cafés', url: 'https://shillongcafemap.in/?tab=cafes' },
    { name: cafe.name, url: `https://shillongcafemap.in/cafe/${cafe.slug}` }
  ]}
  schema={buildCafeSchema(cafe)}
/>
```

Your `SEO.tsx` already handles everything else — you just need to call it with café-specific data.

---

## Next Step: Create `src/utils/cafeSchema.ts`

This utility should build a `Restaurant` JSON-LD object from each café's data:

```ts
export function buildCafeSchema(cafe: Cafe) {
  return {
    '@context': 'https://schema.org',
    '@type': 'CafeOrCoffeeShop',
    name: cafe.name,
    description: cafe.description,
    url: `https://shillongcafemap.in/cafe/${cafe.slug}`,
    image: `https://shillongcafemap.in/cafe-photos/${cafe.slug}/hero-0.jpg`,
    address: {
      '@type': 'PostalAddress',
      addressLocality: cafe.district,
      addressRegion: 'Meghalaya',
      addressCountry: 'IN'
    },
    geo: cafe.lat && cafe.lng ? {
      '@type': 'GeoCoordinates',
      latitude: cafe.lat,
      longitude: cafe.lng
    } : undefined,
    openingHours: cafe.hours || undefined,
    aggregateRating: cafe.rating ? {
      '@type': 'AggregateRating',
      ratingValue: cafe.rating,
      bestRating: 5,
      ratingCount: cafe.reviewCount || 1
    } : undefined
  };
}
```
