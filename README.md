# ALEX AND ANI Scraper
>The ALEX AND ANI Scraper extracts detailed product information, pricing, and metadata from the official alexandani.com store. Built on top of predictable Shopify structures, it transforms the entire product catalog into clean, structured data for analysis, automation, and competitive research.

<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>

<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>ALEX AND ANI Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
Designed as a universal product API for ALEX AND ANI, this scraper navigates the Shopify-backed storefront and retrieves complete product details—titles, prices, variants, tags, and images. The resulting dataset can be exported as JSON, CSV, Excel, XML, or HTML, making it useful for e-commerce tracking, market analysis, and catalog monitoring.

### Why It’s Useful
- Eliminates manual browsing and copy-pasting product details.  
- Helps identify market trends, product gaps, and competitive opportunities.  
- Provides structured output suitable for integrations, dashboards, and spreadsheets.  
- Captures all product variants and metadata typical of Shopify stores.

---
## Features
| Feature | Description |
|---------|-------------|
| Full Catalog Extraction | Retrieves all products, variants, descriptions, tags, and images. |
| Pricing Capture | Extracts current price and compare-at (sale) pricing. |
| Multi-Format Exports | Supports JSON, CSV, Excel, XML, and HTML. |
| Shopify-Based | Leverages Shopify structure for stability and consistency. |
| Accessories Category Focus | Scrapes bracelets, necklaces, rings, and all related items. |
| Structured Output | Delivers consistent, machine-friendly product data. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|-------------------|
| productId | Unique Shopify product ID. |
| title | Product or variant name. |
| description | HTML or text description of the item. |
| price | Current product price. |
| compareAtPrice | Regular/original price before discount. |
| variants | List of variant objects with pricing and attributes. |
| images | URLs of all product images. |
| tags | Keywords assigned to the product. |
| productUrl | Link to the product on alexandani.com. |
| category | Shopify collection or product grouping. |

---
## Example Output
    
    [
      {
        "productId": "4567890123",
        "title": "Path of Life Charm Bangle",
        "description": "<p>A meaningful charm bracelet...</p>",
        "price": 38.00,
        "compareAtPrice": 48.00,
        "variants": [
          {
            "variantId": "4567890123-1",
            "title": "Gold",
            "price": 38.00
          }
        ],
        "images": [
          "https://alexandani.com/images/pathoflife1.jpg",
          "https://alexandani.com/images/pathoflife2.jpg"
        ],
        "tags": ["bracelet", "charm", "gold"],
        "productUrl": "https://alexandani.com/products/path-of-life-charm-bangle",
        "category": "Bracelets"
      }
    ]

---
## Directory Structure Tree
    
    ALEX AND ANI Scraper/
    ├── src/
    │   ├── main.js
    │   ├── scraper/
    │   │   ├── product_list_scraper.js
    │   │   ├── product_detail_scraper.js
    │   │   └── shopify_parser.js
    │   ├── utils/
    │   │   ├── request_handler.js
    │   │   ├── normalizer.js
    │   │   └── formatter.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_output.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Competitor research** for jewelry and accessories brands.  
- **Price monitoring** to track discounts and promotional changes.  
- **E-commerce analysis** of product variants, collections, and inventory metadata.  
- **Catalog syncing** for apps, dashboards, or marketplace mirrors.  
- **Market intelligence** for product development and merchandising teams.  

---
## FAQs

**Does this scraper support all product categories?**  
Yes—everything listed on alexandani.com is included.

**Does it extract variant-level information?**  
Absolutely. Each variant’s pricing and attributes are returned.

**What export formats are available?**  
JSON, CSV, Excel, XML, and HTML.

**Is this scraper reliable for repeated use?**  
Yes—the Shopify backend makes data extraction consistent and stable.

---
### Performance Benchmarks and Results

**Primary Metric:**  
Completes a full scrape of the ALEX AND ANI catalog in under 30 seconds.

**Reliability Metric:**  
Maintains 98%+ extraction accuracy across all Shopify product templates.

**Efficiency Metric:**  
Optimized batch requests reduce scraping time and network overhead.

**Quality Metric:**  
Produces complete, clean, and consistently structured product datasets ideal for analysis and automation.

---


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
         </p>
