# Schema Templates (JSON-LD)

Replace `[bracketed]` values (and `{tokens}` from profile.md). Remove fields you can't fill truthfully. Blocks are HTML: the JSON inside `<script type="application/ld+json">` is what validators check.

## Organization + Person + WebSite (homepage)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://{your-site}/#org",
      "name": "{your company}",
      "url": "https://{your-site}/",
      "logo": "[LOGO URL]",
      "email": "{your-email}",
      "founder": { "@id": "https://{your-site}/#founder" },
      "areaServed": "US",
      "knowsAbout": ["Restoration SEO", "Local SEO", "Google Local Services Ads", "Generative Engine Optimization"],
      "sameAs": ["[LinkedIn company URL]", "[other profiles]"]
    },
    {
      "@type": "Person",
      "@id": "https://{your-site}/#founder",
      "name": "{your name}",
      "jobTitle": "Founder",
      "worksFor": { "@id": "https://{your-site}/#org" },
      "sameAs": ["[Founder LinkedIn URL]"]
    },
    {
      "@type": "WebSite",
      "@id": "https://{your-site}/#website",
      "url": "https://{your-site}/",
      "name": "{your company}",
      "publisher": { "@id": "https://{your-site}/#org" }
    }
  ]
}
</script>
```

## Service (agency)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "[Water Damage Restoration SEO]",
  "serviceType": "Search engine optimization",
  "provider": { "@id": "https://{your-site}/#org" },
  "areaServed": "US",
  "audience": { "@type": "BusinessAudience", "audienceType": "Restoration contractors" },
  "url": "[PAGE URL]",
  "description": "[1–2 sentence description matching on-page copy]"
}
</script>
```

## BlogPosting
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "[H1]",
  "description": "[meta description]",
  "image": "[featured image URL]",
  "author": { "@id": "https://{your-site}/#founder" },
  "publisher": { "@id": "https://{your-site}/#org" },
  "datePublished": "[YYYY-MM-DD]",
  "dateModified": "[YYYY-MM-DD]",
  "mainEntityOfPage": "[PAGE URL]"
}
</script>
```

## FAQPage (only for FAQs visible on the page)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "[Question exactly as on page]",
      "acceptedAnswer": { "@type": "Answer", "text": "[Answer exactly as on page]" }
    }
  ]
}
</script>
```

## LocalBusiness (restoration contractors)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "HomeAndConstructionBusiness",
  "@id": "https://[site]/#business",
  "name": "[Company name]",
  "url": "[https://example.com/]",
  "telephone": "[+1-555-555-5555]",
  "image": "[photo URL]",
  "address": { "@type": "PostalAddress", "streetAddress": "[street]", "addressLocality": "[city]", "addressRegion": "[ST]", "postalCode": "[zip]", "addressCountry": "US" },
  "areaServed": ["[City 1]", "[City 2]"],
  "openingHours": "Mo-Su 00:00-23:59",
  "sameAs": ["[Google Business Profile URL]", "[Facebook]", "[Yelp]"]
}
</script>
```
Name, address and phone must match the Google Business Profile exactly. Use areaServed (and omit address) for service-area businesses that hide their address.

## Service (contractor)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "[Water damage restoration in City]",
  "serviceType": "[Water damage restoration]",
  "provider": { "@id": "https://[site]/#business" },
  "areaServed": { "@type": "City", "name": "[City, ST]" },
  "url": "[PAGE URL]"
}
</script>
```
Put the LocalBusiness, Service and FAQPage in one `@graph` array on the page when they appear together.
