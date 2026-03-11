# Next.js SEO Implementation Guide

Production-ready code patterns for implementing SEO in Next.js App Router projects.

## Table of Contents
1. [Metadata API](#metadata-api)
2. [JSON-LD Structured Data](#json-ld)
3. [Sitemap Generation](#sitemap)
4. [robots.txt](#robots)
5. [Open Graph & Twitter Cards](#og-twitter)
6. [Dynamic OG Images](#dynamic-og)
7. [Core Web Vitals](#cwv)
8. [Mobile & Responsive Design](#mobile)
9. [Redirects & Content Migration](#redirects)
10. [Performance Monitoring](#monitoring)
11. [Canonical URLs](#canonical)
12. [International SEO](#i18n)

---

## 1. Metadata API <a name="metadata-api"></a>

### Root Layout (Site-Wide Defaults)

```tsx
// app/layout.tsx
import type { Metadata } from 'next'

export const metadata: Metadata = {
  metadataBase: new URL('https://yourdomain.com'),
  title: {
    template: '%s | YourBrand',
    default: 'YourBrand - One-line value prop',
  },
  description: 'Your 150-160 char meta description with a call-to-action.',
  keywords: ['primary keyword', 'secondary keyword', 'brand name'],
  authors: [{ name: 'Author Name', url: 'https://yourdomain.com' }],
  creator: 'YourBrand',
  publisher: 'YourBrand',
  formatDetection: {
    email: false,
    address: false,
    telephone: false,
  },
  openGraph: {
    title: 'YourBrand - One-line value prop',
    description: 'Your OG description (can differ from meta description)',
    url: 'https://yourdomain.com',
    siteName: 'YourBrand',
    images: [{ url: '/og-default.png', width: 1200, height: 630, alt: 'YourBrand' }],
    locale: 'en_US',
    type: 'website',
  },
  twitter: {
    card: 'summary_large_image',
    title: 'YourBrand',
    description: 'Your Twitter card description',
    creator: '@yourhandle',
    images: ['/og-default.png'],
  },
  robots: {
    index: true,
    follow: true,
    googleBot: {
      index: true,
      follow: true,
      'max-video-preview': -1,
      'max-image-preview': 'large',
      'max-snippet': -1,
    },
  },
  alternates: {
    canonical: '/',
  },
}
```

### Dynamic Page Metadata

```tsx
// app/blog/[slug]/page.tsx
import type { Metadata, ResolvingMetadata } from 'next'

type Props = {
  params: Promise<{ slug: string }>
}

export async function generateMetadata(
  { params }: Props,
  parent: ResolvingMetadata
): Promise<Metadata> {
  const { slug } = await params
  const post = await getPost(slug)

  return {
    title: post.title,  // uses template: "Post Title | YourBrand"
    description: post.excerpt,
    authors: [{ name: post.author.name }],
    openGraph: {
      title: post.title,
      description: post.excerpt,
      type: 'article',
      publishedTime: post.publishedAt,
      modifiedTime: post.updatedAt,
      authors: [post.author.name],
      images: [{ url: post.coverImage, width: 1200, height: 630, alt: post.title }],
    },
    twitter: {
      card: 'summary_large_image',
      title: post.title,
      description: post.excerpt,
      images: [post.coverImage],
    },
    alternates: {
      canonical: `/blog/${slug}`,
    },
  }
}
```

### Noindex Pages (Admin, Dashboard, Search Results)

```tsx
// app/dashboard/layout.tsx
export const metadata: Metadata = {
  robots: {
    index: false,
    follow: false,
  },
}
```

---

## 2. JSON-LD Structured Data <a name="json-ld"></a>

### Reusable JSON-LD Component

```tsx
// components/JsonLd.tsx
interface JsonLdProps {
  data: Record<string, unknown>
}

export function JsonLd({ data }: JsonLdProps) {
  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{
        __html: JSON.stringify(data).replace(/</g, '\\u003c'),
      }}
    />
  )
}
```

### Usage with Type Safety

```bash
npm install schema-dts
```

```tsx
// app/page.tsx
import { JsonLd } from '@/components/JsonLd'
import type { Organization, WebSite, WithContext } from 'schema-dts'

export default function HomePage() {
  const orgSchema: WithContext<Organization> = {
    '@context': 'https://schema.org',
    '@type': 'Organization',
    name: 'YourBrand',
    url: 'https://yourdomain.com',
    logo: 'https://yourdomain.com/logo.png',
    description: 'What your company does',
    sameAs: [
      'https://twitter.com/yourhandle',
      'https://linkedin.com/company/yourcompany',
      'https://github.com/yourcompany',
    ],
    contactPoint: {
      '@type': 'ContactPoint',
      email: 'support@yourdomain.com',
      contactType: 'customer support',
    },
  }

  const websiteSchema: WithContext<WebSite> = {
    '@context': 'https://schema.org',
    '@type': 'WebSite',
    name: 'YourBrand',
    url: 'https://yourdomain.com',
    potentialAction: {
      '@type': 'SearchAction',
      target: {
        '@type': 'EntryPoint',
        urlTemplate: 'https://yourdomain.com/search?q={search_term_string}',
      },
      'query-input': 'required name=search_term_string',
    } as any,
  }

  return (
    <>
      <JsonLd data={orgSchema} />
      <JsonLd data={websiteSchema} />
      {/* Page content */}
    </>
  )
}
```

See `schema-templates.md` for complete JSON-LD templates for every page type.

---

## 3. Sitemap Generation <a name="sitemap"></a>

### Dynamic Sitemap

```ts
// app/sitemap.ts
import type { MetadataRoute } from 'next'

const BASE_URL = 'https://yourdomain.com'

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  // Static pages
  const staticPages: MetadataRoute.Sitemap = [
    { url: BASE_URL, lastModified: new Date(), changeFrequency: 'weekly', priority: 1.0 },
    { url: `${BASE_URL}/pricing`, lastModified: new Date(), changeFrequency: 'monthly', priority: 0.9 },
    { url: `${BASE_URL}/about`, lastModified: new Date(), changeFrequency: 'monthly', priority: 0.7 },
    { url: `${BASE_URL}/contact`, lastModified: new Date(), changeFrequency: 'yearly', priority: 0.5 },
  ]

  // Dynamic pages (e.g., blog posts)
  const posts = await getAllPosts()
  const blogPages: MetadataRoute.Sitemap = posts.map((post) => ({
    url: `${BASE_URL}/blog/${post.slug}`,
    lastModified: new Date(post.updatedAt),
    changeFrequency: 'monthly' as const,
    priority: 0.6,
  }))

  return [...staticPages, ...blogPages]
}
```

### Multiple Sitemaps (Large Sites, 50k+ URLs)

```ts
// app/blog/sitemap.ts
import type { MetadataRoute } from 'next'

export async function generateSitemaps() {
  const totalPosts = await getPostCount()
  const sitemapCount = Math.ceil(totalPosts / 50000)
  return Array.from({ length: sitemapCount }, (_, i) => ({ id: i }))
}

export default async function sitemap(
  props: { id: Promise<string> }
): Promise<MetadataRoute.Sitemap> {
  const id = Number(await props.id)
  const start = id * 50000
  const posts = await getPosts({ offset: start, limit: 50000 })

  return posts.map((post) => ({
    url: `https://yourdomain.com/blog/${post.slug}`,
    lastModified: new Date(post.updatedAt),
  }))
}
```

---

## 4. robots.txt <a name="robots"></a>

### Dynamic robots.txt with AI Crawler Support

```ts
// app/robots.ts
import type { MetadataRoute } from 'next'

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      {
        userAgent: '*',
        allow: '/',
        disallow: ['/api/', '/admin/', '/dashboard/', '/private/'],
      },
      // Explicitly allow AI crawlers (overrides any blanket blocks)
      { userAgent: 'GPTBot', allow: '/' },
      { userAgent: 'OAI-SearchBot', allow: '/' },
      { userAgent: 'ClaudeBot', allow: '/' },
      { userAgent: 'Claude-SearchBot', allow: '/' },
      { userAgent: 'PerplexityBot', allow: '/' },
      { userAgent: 'GoogleExtended', allow: '/' },
    ],
    sitemap: 'https://yourdomain.com/sitemap.xml',
  }
}
```

---

## 5. Open Graph & Twitter Cards <a name="og-twitter"></a>

### File-Based OG Images (Static)

Place image files directly in route folders:
```
app/
  opengraph-image.png      → Default OG image (1200x630)
  twitter-image.png         → Default Twitter image
  blog/
    [slug]/
      opengraph-image.tsx   → Dynamic per-post OG image
```

### Per-Page OG Configuration

OG and Twitter metadata do NOT inherit from parent title/description. Always set them explicitly in `generateMetadata` or static `metadata` exports. See the dynamic metadata example in section 1.

---

## 6. Dynamic OG Image Generation <a name="dynamic-og"></a>

```tsx
// app/blog/[slug]/opengraph-image.tsx
import { ImageResponse } from 'next/og'

export const alt = 'Blog post preview'
export const size = { width: 1200, height: 630 }
export const contentType = 'image/png'

export default async function Image({ params }: { params: { slug: string } }) {
  const post = await getPost(params.slug)

  return new ImageResponse(
    (
      <div
        style={{
          height: '100%',
          width: '100%',
          display: 'flex',
          flexDirection: 'column',
          alignItems: 'flex-start',
          justifyContent: 'center',
          backgroundColor: '#0a0a0a',
          padding: '60px 80px',
        }}
      >
        <div style={{ fontSize: 24, color: '#00d4aa', marginBottom: 16 }}>
          yourdomain.com
        </div>
        <div style={{ fontSize: 56, fontWeight: 700, color: '#ffffff', lineHeight: 1.2 }}>
          {post.title}
        </div>
        <div style={{ fontSize: 24, color: '#a0a0a0', marginTop: 24 }}>
          {post.author.name} · {new Date(post.publishedAt).toLocaleDateString()}
        </div>
      </div>
    ),
    { ...size }
  )
}
```

---

## 7. Core Web Vitals <a name="cwv"></a>

### LCP Optimization

```tsx
// Always use next/image with priority for hero images
import Image from 'next/image'

<Image src="/hero.jpg" alt="Hero" width={1200} height={600} priority sizes="100vw" />
```

```tsx
// Use next/font to eliminate font layout shift
import { Inter, JetBrains_Mono } from 'next/font/google'

const inter = Inter({ subsets: ['latin'], display: 'swap', variable: '--font-sans' })
const jetbrainsMono = JetBrains_Mono({ subsets: ['latin'], display: 'swap', variable: '--font-mono' })

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={`${inter.variable} ${jetbrainsMono.variable}`}>
      <body>{children}</body>
    </html>
  )
}
```

### INP Optimization

```tsx
// Lazy-load heavy client components
import dynamic from 'next/dynamic'

const HeavyChart = dynamic(() => import('@/components/HeavyChart'), {
  loading: () => <div className="h-64 animate-pulse bg-gray-100 rounded" />,
  ssr: false,
})
```

### CLS Prevention

```tsx
// Always specify dimensions for media
<Image src="/photo.jpg" alt="..." width={800} height={450} />

// Use aspect-ratio for dynamic containers
<div style={{ aspectRatio: '16/9' }}>{/* video embed */}</div>
```

### Streaming with Suspense

```tsx
import { Suspense } from 'react'

export default function Page() {
  return (
    <main>
      <h1>Dashboard</h1>
      <Suspense fallback={<div className="h-32 animate-pulse" />}>
        <SlowDataComponent />
      </Suspense>
    </main>
  )
}
```

---

## 8. Mobile & Responsive Design <a name="mobile"></a>

### Viewport Configuration

Next.js sets the viewport meta tag automatically, but you can customize it:

```tsx
// app/layout.tsx
import type { Viewport } from 'next'

export const viewport: Viewport = {
  width: 'device-width',
  initialScale: 1,
  maximumScale: 5,        // allow zoom for accessibility (never set to 1)
  themeColor: [
    { media: '(prefers-color-scheme: light)', color: '#ffffff' },
    { media: '(prefers-color-scheme: dark)', color: '#0a0a0a' },
  ],
}
```

### Touch Target Sizing

```css
/* Minimum 44x44px for all interactive elements (WCAG 2.5.5) */
button, a, input, select, textarea {
  min-height: 44px;
  min-width: 44px;
}

/* For inline links in body text, increase line-height instead */
article a {
  min-height: auto;
  min-width: auto;
  padding-block: 4px;      /* increase tap area without layout shift */
}
```

### Responsive Images

```tsx
// Hero image: full-width on mobile, constrained on desktop
<Image
  src="/hero.jpg"
  alt="Descriptive alt text"
  width={1200}
  height={600}
  priority
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 80vw, 1200px"
  className="w-full h-auto"
/>

// Card image: responsive grid
<Image
  src="/card.jpg"
  alt="Card description"
  width={400}
  height={300}
  sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 33vw"
/>
```

### Mobile Navigation Pattern

```tsx
// components/MobileNav.tsx
'use client'
import { useState } from 'react'

export function MobileNav() {
  const [isOpen, setIsOpen] = useState(false)

  return (
    <>
      <button
        onClick={() => setIsOpen(!isOpen)}
        aria-expanded={isOpen}
        aria-controls="mobile-menu"
        aria-label={isOpen ? 'Close menu' : 'Open menu'}
        className="md:hidden min-h-[44px] min-w-[44px]"
      >
        {/* hamburger icon */}
      </button>
      <nav
        id="mobile-menu"
        aria-label="Mobile navigation"
        className={`${isOpen ? 'block' : 'hidden'} md:hidden`}
        role="navigation"
      >
        {/* nav links */}
      </nav>
    </>
  )
}
```

### Accessible FAQ Accordion

```tsx
// components/Accordion.tsx -- keyboard accessible, SEO-friendly
'use client'
import { useState } from 'react'

interface AccordionItem {
  question: string
  answer: string
}

export function Accordion({ items }: { items: AccordionItem[] }) {
  const [openIndex, setOpenIndex] = useState<number | null>(null)

  return (
    <div role="region" aria-label="Frequently Asked Questions">
      {items.map((item, i) => (
        <div key={i}>
          <h3>
            <button
              aria-expanded={openIndex === i}
              aria-controls={`faq-panel-${i}`}
              id={`faq-heading-${i}`}
              onClick={() => setOpenIndex(openIndex === i ? null : i)}
              onKeyDown={(e) => {
                if (e.key === 'ArrowDown') {
                  e.preventDefault()
                  const next = document.getElementById(`faq-heading-${i + 1}`)
                  next?.focus()
                } else if (e.key === 'ArrowUp') {
                  e.preventDefault()
                  const prev = document.getElementById(`faq-heading-${i - 1}`)
                  prev?.focus()
                }
              }}
              className="w-full text-left min-h-[44px] p-4"
            >
              {item.question}
            </button>
          </h3>
          <div
            id={`faq-panel-${i}`}
            role="region"
            aria-labelledby={`faq-heading-${i}`}
            hidden={openIndex !== i}
          >
            <p className="p-4">{item.answer}</p>
          </div>
        </div>
      ))}
    </div>
  )
}
```

### Skip Navigation

```tsx
// app/layout.tsx -- add as first element inside <body>
<a
  href="#main-content"
  className="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-black focus:rounded"
>
  Skip to main content
</a>
{/* ... nav, header ... */}
<main id="main-content">
  {children}
</main>
```

### Motion Safety

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

---

## 9. Redirects & Content Migration <a name="redirects"></a>

### Next.js Redirects Configuration

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  async redirects() {
    return [
      // Permanent redirect (301) -- for changed URLs
      {
        source: '/old-slug',
        destination: '/new-slug',
        permanent: true,
      },
      // Wildcard redirect -- for restructured sections
      {
        source: '/blog/category/:slug',
        destination: '/blog/:slug',
        permanent: true,
      },
      // Regex redirect -- for pattern-based migrations
      {
        source: '/posts/:slug(\\d{4}-\\d{2}-.*)',
        destination: '/blog/:slug',
        permanent: true,
      },
    ]
  },
}

export default nextConfig
```

### Middleware-Based Redirects (Dynamic)

```ts
// middleware.ts (add to existing middleware)
const REDIRECT_MAP: Record<string, string> = {
  '/old-pricing': '/pricing',
  '/features': '/product',
}

export function middleware(request: NextRequest) {
  const redirect = REDIRECT_MAP[request.nextUrl.pathname]
  if (redirect) {
    return NextResponse.redirect(new URL(redirect, request.url), 301)
  }
}
```

### Custom 404 and 410 Pages

```tsx
// app/not-found.tsx -- handles 404s
export default function NotFound() {
  return (
    <main>
      <h1>Page not found</h1>
      <p>The page you're looking for doesn't exist or has been moved.</p>
      <a href="/">Go to homepage</a>
    </main>
  )
}
```

```tsx
// For 410 Gone (permanently deleted content), return from a Server Component:
import { notFound } from 'next/navigation'

export default async function Page({ params }: Props) {
  const { slug } = await params
  const post = await getPost(slug)

  if (post?.deleted) {
    // Return 410 Gone via custom response
    return new Response('This content has been permanently removed.', { status: 410 })
  }
  if (!post) notFound()

  return <article>{/* content */}</article>
}
```

---

## 10. Performance Monitoring <a name="monitoring"></a>

### Core Web Vitals Reporting

```tsx
// app/layout.tsx -- report CWV to analytics
import { Analytics } from '@/components/Analytics'

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  )
}
```

```tsx
// components/Analytics.tsx
'use client'
import { useReportWebVitals } from 'next/web-vitals'

export function Analytics() {
  useReportWebVitals((metric) => {
    // Send to your analytics endpoint
    const body = JSON.stringify({
      name: metric.name,       // CLS, FID, FCP, INP, LCP, TTFB
      value: metric.value,
      rating: metric.rating,   // 'good', 'needs-improvement', 'poor'
      id: metric.id,
      page: window.location.pathname,
    })

    // Use sendBeacon for reliability (fires even on page unload)
    if (navigator.sendBeacon) {
      navigator.sendBeacon('/api/analytics', body)
    }
  })

  return null
}
```

### SEO Validation Checklist (CI/Build Time)

```ts
// scripts/validate-seo.ts -- run in CI to catch regressions
import { readFileSync, existsSync } from 'fs'

const checks = [
  { file: 'public/robots.txt', test: (c: string) => c.includes('Sitemap:'), msg: 'robots.txt must reference sitemap' },
  { file: 'public/robots.txt', test: (c: string) => c.includes('GPTBot'), msg: 'robots.txt should allow GPTBot' },
  { file: 'app/layout.tsx', test: (c: string) => c.includes('metadataBase'), msg: 'Root layout must set metadataBase' },
  { file: 'app/sitemap.ts', test: (_: string) => true, msg: 'sitemap.ts must exist' },
]

let failed = false
for (const check of checks) {
  if (!existsSync(check.file)) {
    console.error(`FAIL: ${check.msg} (${check.file} not found)`)
    failed = true
    continue
  }
  const content = readFileSync(check.file, 'utf-8')
  if (!check.test(content)) {
    console.error(`FAIL: ${check.msg}`)
    failed = true
  }
}

if (failed) process.exit(1)
console.log('All SEO checks passed.')
```

### Recommended Monitoring Tools

| Tool | Purpose | Cost |
|------|---------|------|
| **Google Search Console** | Index coverage, CWV, search performance | Free |
| **Bing Webmaster Tools** | Bing index (feeds ChatGPT/Copilot) | Free |
| **PageSpeed Insights** | Lab + field CWV data | Free |
| **Google Lighthouse CI** | Automated CWV regression testing in CI | Free |
| **Sentry** | Client-side error monitoring + CWV | Free tier |
| **Peec AI** | Share of Model tracking across AI platforms | Paid |
| **Profound** | AI crawler log analysis | Paid |

---

## 11. Canonical URLs <a name="canonical"></a>

### Per-Page Canonical

```tsx
// Always set canonical on dynamic routes
export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { slug } = await params
  return {
    alternates: {
      canonical: `/blog/${slug}`,  // resolved against metadataBase
    },
  }
}
```

### Canonical with Language Alternates

```tsx
export const metadata: Metadata = {
  alternates: {
    canonical: '/pricing',
    languages: {
      'en-US': '/en/pricing',
      'de-DE': '/de/pricing',
      'x-default': '/en/pricing',
    },
  },
}
```

---

## 12. International SEO <a name="i18n"></a>

### Folder Structure

```
app/
  [locale]/
    layout.tsx
    page.tsx
    blog/[slug]/page.tsx
middleware.ts
```

### Middleware for Locale Detection

```ts
// middleware.ts
import { NextRequest, NextResponse } from 'next/server'

const locales = ['en', 'de', 'es']
const defaultLocale = 'en'

function getLocale(request: NextRequest): string {
  const acceptLanguage = request.headers.get('accept-language') || ''
  for (const locale of locales) {
    if (acceptLanguage.includes(locale)) return locale
  }
  return defaultLocale
}

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl
  const pathnameHasLocale = locales.some(
    (locale) => pathname.startsWith(`/${locale}/`) || pathname === `/${locale}`
  )
  if (pathnameHasLocale) return

  const locale = getLocale(request)
  request.nextUrl.pathname = `/${locale}${pathname}`
  return NextResponse.redirect(request.nextUrl)
}

export const config = {
  matcher: ['/((?!_next|api|favicon.ico|icons|images).*)'],
}
```

### Localized Sitemap with hreflang

```ts
// app/sitemap.ts
import type { MetadataRoute } from 'next'

const BASE_URL = 'https://yourdomain.com'
const locales = ['en', 'de', 'es']

export default function sitemap(): MetadataRoute.Sitemap {
  const routes = ['', '/pricing', '/about', '/blog']

  return routes.flatMap((route) =>
    locales.map((locale) => ({
      url: `${BASE_URL}/${locale}${route}`,
      lastModified: new Date(),
      alternates: {
        languages: Object.fromEntries(
          locales.map((l) => [l, `${BASE_URL}/${l}${route}`])
        ),
      },
    }))
  )
}
```

### Per-Page hreflang Metadata

```tsx
// app/[locale]/page.tsx
export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { locale } = await params
  return {
    alternates: {
      canonical: `https://yourdomain.com/${locale}`,
      languages: {
        en: 'https://yourdomain.com/en',
        de: 'https://yourdomain.com/de',
        es: 'https://yourdomain.com/es',
        'x-default': 'https://yourdomain.com/en',
      },
    },
  }
}
```
