# Schema Markup Reference for AEO

All schema markup should be added as JSON-LD inside `<script type="application/ld+json">` tags in the `<head>` section.

---

## LocalBusiness (and specific subtypes)

**Generic (use as fallback only):**
```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Business Name",
  "url": "https://example.com",
  "telephone": "+47 12 34 56 78",
  "email": "contact@example.com",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "123 Main Street",
    "addressLocality": "City",
    "postalCode": "4000",
    "addressCountry": "NO"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 58.97,
    "longitude": 5.73
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "08:00",
      "closes": "17:00"
    }
  ],
  "priceRange": "$$",
  "sameAs": [
    "https://www.google.com/maps/place/?q=place_id:YOUR_PLACE_ID",
    "https://www.facebook.com/yourpage",
    "https://www.linkedin.com/company/yourcompany"
  ]
}
```

**Specific types (always prefer over generic LocalBusiness):**

| Business Type | Schema @type |
|---------------|-------------|
| Dentist | `Dentist` |
| Doctor / Clinic | `Physician` or `MedicalClinic` |
| Lawyer | `LegalService` or `Attorney` |
| Accountant | `AccountingService` |
| Real estate agent | `RealEstateAgent` |
| Car mechanic | `AutoRepair` |
| Plumber | `Plumber` |
| Electrician | `Electrician` |
| Restaurant | `Restaurant` |
| Hair salon | `HairSalon` |
| Funeral home | `FuneralHome` |

Replace `"@type": "LocalBusiness"` with the specific type. All other fields remain the same.

---

## AggregateRating (Reviews)

Add inside the `LocalBusiness` block, or as a standalone object:

```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Business Name",
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "reviewCount": "127",
    "bestRating": "5",
    "worstRating": "1"
  }
}
```

---

## FAQPage

Use whenever there's FAQ content on the page. This is the highest-impact schema for direct AI answers.

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What services do you offer?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "We offer dental implants, Invisalign orthodontics, teeth whitening, and emergency dental care in Stavanger."
      }
    },
    {
      "@type": "Question",
      "name": "What are your opening hours?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "We are open Monday to Friday 8:00–16:00. Emergency appointments available on request."
      }
    },
    {
      "@type": "Question",
      "name": "What does a consultation cost?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "A standard consultation costs 650 NOK. We accept payment by card, Vipps, and insurance."
      }
    }
  ]
}
```

**Tips for FAQ content:**
- Answer the exact questions your customers type into AI
- Include specific numbers, prices, and locations in answers
- Keep answers under 300 characters for AI snippet optimization
- Add 5–10 questions per FAQ page

---

## HowTo Schema

Use for instructional content, guides, or step-by-step processes.

```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "How to Choose a Dentist in Stavanger",
  "description": "A guide to finding the right dentist for your needs in Stavanger.",
  "totalTime": "PT10M",
  "step": [
    {
      "@type": "HowToStep",
      "name": "Check qualifications",
      "text": "Verify the dentist is registered with Helsedirektoratet (Norwegian Directorate of Health)."
    },
    {
      "@type": "HowToStep",
      "name": "Check location and hours",
      "text": "Find a clinic near your home or workplace with hours that fit your schedule."
    },
    {
      "@type": "HowToStep",
      "name": "Read reviews",
      "text": "Check Google, Legelisten, and Finn.no for patient reviews and ratings."
    }
  ]
}
```

---

## Article / BlogPosting (with freshness signals)

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Guide to Invisalign in Stavanger: Cost, Process, and What to Expect",
  "datePublished": "2024-01-15",
  "dateModified": "2026-03-01",
  "author": {
    "@type": "Person",
    "name": "Dr. Kari Nordmann",
    "url": "https://example.com/team/kari-nordmann"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Stavanger Dental",
    "logo": {
      "@type": "ImageObject",
      "url": "https://example.com/logo.png"
    }
  },
  "description": "Complete guide to Invisalign treatment in Stavanger, including cost, timeline, and clinic recommendations."
}
```

---

## Organization with sameAs (Knowledge Graph)

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Business Name",
  "url": "https://example.com",
  "logo": "https://example.com/logo.png",
  "sameAs": [
    "https://www.google.com/maps/place/YOUR_PLACE",
    "https://www.facebook.com/yourpage",
    "https://www.linkedin.com/company/yourcompany",
    "https://www.instagram.com/yourhandle",
    "https://www.yelp.com/biz/yourpage",
    "https://no.wikipedia.org/wiki/Your_Article"
  ]
}
```

**Key sameAs targets by country/region:**
- Norway: Gule Sider, 1881, Finn.no, Proff.no, Brønnøysundregistrene
- Category-specific: Legelisten (medical), Advokatguiden (legal), Bilsmart (auto)
- Global: Wikipedia, Wikidata, Google Maps, Facebook, LinkedIn

---

## Validation

Test your schema at:
- https://validator.schema.org/ — checks structure and required fields
- https://search.google.com/test/rich-results — checks eligibility for Google rich results
- https://www.bing.com/webmaster/tools/markup-validator — Bing validation
