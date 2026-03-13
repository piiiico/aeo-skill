# llms.txt Reference

`llms.txt` is an emerging standard for helping AI language models understand a website's content and structure. Published at `yourdomain.com/llms.txt`, it's the AI equivalent of robots.txt — but instead of controlling access, it provides understanding.

Reference: https://llmstxt.org/

---

## Why It Matters

AI systems that crawl the web (like Perplexity, ChatGPT Browse, and Bing) use `llms.txt` to:
- Quickly understand who/what the business is
- Find the most important pages without deep crawling
- Get machine-readable summaries of key content
- Understand what the business does, where it operates, and who it serves

Sites with `llms.txt` score higher on AEO audits. More importantly, they're more likely to be cited correctly.

---

## Format

`llms.txt` is a Markdown file with a specific structure:

```markdown
# [Business or Site Name]

> [One-sentence description of the site/business — this is the most important line]

[Optional: 1-3 paragraphs of additional context about the site]

## [Section 1 Name]

- [Title 1](URL): Description of the page/resource
- [Title 2](URL): Description of the page/resource

## [Section 2 Name]

- [Title 3](URL): Description
```

---

## Template for Local Service Business

```markdown
# Stavanger Dental

> Stavanger Dental is a dental clinic in Stavanger, Norway, offering general dentistry, Invisalign orthodontics, dental implants, and emergency dental care.

We serve patients in Stavanger and surrounding areas including Sandnes, Sola, and Randaberg. Our clinic is open Monday–Friday 08:00–17:00.

## Key Pages

- [Services](https://example.com/services): Overview of all dental services offered, including prices
- [Invisalign](https://example.com/invisalign): Invisalign treatment guide, process, and costs in Stavanger
- [Dental Implants](https://example.com/implants): Implant procedure, recovery, and pricing
- [Emergency Dentist](https://example.com/emergency): Emergency dental care availability and contact information
- [About Us](https://example.com/about): Information about our dentists and clinic history

## Contact & Location

- [Contact](https://example.com/contact): Phone, email, address, and booking information
- [Book Appointment](https://example.com/book): Online booking system

## Patient Resources

- [FAQ](https://example.com/faq): Answers to common questions about dental care and our services
- [Price List](https://example.com/prices): Complete price list for all services

## Optional

- [Our Blog](https://example.com/blog): Articles about dental health, treatments, and clinic news
```

---

## Template for E-commerce / SaaS

```markdown
# ProductName

> ProductName is a [category] tool that helps [target audience] [primary benefit].

[1-2 paragraphs about what the product does and who it's for]

## Docs

- [Getting Started](https://example.com/docs/start): Installation and first steps
- [API Reference](https://example.com/docs/api): Complete API documentation
- [Tutorials](https://example.com/docs/tutorials): Step-by-step guides for common use cases

## About

- [Pricing](https://example.com/pricing): Plan options and pricing details
- [Case Studies](https://example.com/cases): Real-world results from customers
- [Blog](https://example.com/blog): Product updates, tutorials, and industry insights

## Optional

- [Changelog](https://example.com/changelog): Recent product updates and releases
```

---

## Also Create llms-full.txt

For sites with extensive content, create a companion `llms-full.txt` that includes:
- The complete content of all major pages (not just links)
- Full text of FAQ answers
- Complete price lists
- Detailed service descriptions

This allows AI systems to get a complete understanding without crawling every page.

---

## Placement

1. Place at `/llms.txt` (root of domain): `https://yourdomain.com/llms.txt`
2. Optionally reference in `robots.txt`:
   ```
   # AI Model Information
   # llms.txt: https://yourdomain.com/llms.txt
   ```
3. Keep it under 2000 tokens for optimal AI processing (~1500 words)

---

## robots.txt: Allow AI Crawlers

Ensure your `robots.txt` allows AI crawler bots. Never block these:

```
# AI search crawlers — must be allowed for AEO
User-agent: GPTBot
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Googlebot
Allow: /

User-agent: bingbot
Allow: /
```

If blocking specific content from AI:
```
User-agent: GPTBot
Disallow: /private/
Disallow: /member-only/
Allow: /
```
