[Jazzhr Jobs Search](https://apify.com/jobo.world/jazzhr-jobs-search?fpr=data)

# JazzHR Jobs Scraper & API | Extract Jobs from JazzHR ATS

Scrape and search job listings directly from **JazzHR ATS** - the affordable recruiting software used by **small and medium businesses** across all industries.

**Search across 8,000+ SMBs with tens of thousands of jobs from diverse industries.**

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-blue)](https://apify.com/jobo.world/jazzhr-jobs-search)

---

## ⚡ Why Use This Actor?

- **8,000+ Companies Indexed**: Diverse SMB job database across industries
- **Tens of Thousands of Jobs**: Real positions from real employers
- **All Industries**: Not just tech—healthcare, retail, services, manufacturing
- **Zero Ghost Jobs**: Daily verification removes expired listings
- **US Focus**: Strong coverage of American SMBs

---

## 🏢 Why JazzHR Companies?

JazzHR serves diverse industries:

| Industry | Examples |
| --- | --- |
| **Healthcare** | Clinics, Dental, Medical Practices |
| **Retail** | Local Stores, Regional Chains |
| **Manufacturing** | Factories, Industrial |
| **Professional Services** | Legal, Accounting, Consulting |
| **Hospitality** | Hotels, Restaurants |
| **Construction** | Contractors, Trade Services |
| **Technology** | Local IT, Software SMBs |

---

## 📋 Input Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `queries` | Array | `[]` | Job titles or keywords |
| `locations` | Array | `[]` | Cities, regions, countries |
| `is_remote` | Boolean | `false` | Filter for remote positions only |
| `posted_after` | String | - | ISO 8601 date filter |
| `page` | Integer | `1` | Page number (max: 100) |
| `page_size` | Integer | `50` | Results per page (max: 100) |

---

## 📤 Output Schema

```
{
  "id": "a1b2c3d4-5678-90ab-cdef-1234567890ab",
  "title": "Office Manager",
  "company": {
    "name": "Local Healthcare Co",
    "logo_url": "https://..."
  },
  "locations": [
    {
      "city": "Chicago",
      "state": "Illinois",
      "country": "United States"
    }
  ],
  "listing_url": "https://company.applytojob.com/apply/abc123",
  "source": "jazzhr",
  "date_posted": "2025-01-15T10:30:00Z"
}
```

---

## 🚀 Quick Start Examples

### Healthcare Jobs

```
{
  "queries": ["Medical Assistant", "Dental Hygienist"],
  "page_size": 50
}
```

### Midwest Positions

```
{
  "queries": ["Manager", "Coordinator"],
  "locations": ["Chicago", "Indianapolis", "Columbus"]
}
```

---

## ❓ Frequently Asked Questions

### How many JazzHR companies do you cover?

We index **8,000+ SMBs** using JazzHR across healthcare, retail, services, and manufacturing.

### What industries use JazzHR?

Unlike tech-focused ATS platforms, JazzHR serves all industries: healthcare, retail, services, manufacturing.

---

## 🔗 Related Actors

| Actor | Best For |
| --- | --- |
| **[ATS Jobs Search](https://apify.com/jobo.world/ats-jobs-search)** | Search all 13 ATS platforms at once |
| **[ATS Jobs Feed](https://apify.com/jobo.world/ats-jobs-feed)** | Bulk download for data pipelines |
| **[AI Deep Job Search](https://apify.com/jobo.world/ai-deep-job-search)** | AI-powered relevance scoring |
| **[BambooHR Jobs Search](https://apify.com/jobo.world/bamboohr-jobs-search)** | More SMB jobs |

---

## 🏢 About Jobo

- **Website**: [jobo.world](https://jobo.world)
- **Enterprise API**: [jobo.world/enterprise](https://jobo.world/enterprise)
- **Support**: [enrico@jobo.world](mailto:enrico@jobo.world)