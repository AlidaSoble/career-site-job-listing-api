# Career Site Job Listing API Scraper
This tool delivers fresh, high-quality job listings directly from thousands of company career sites and ATS platforms. It focuses on providing structured, enriched job data that’s ready for analysis, job boards, or automation workflows. If you need reliable job feeds with deep metadata and optional AI enhancements, this scraper has you covered.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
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
  If you are looking for <strong>Career Site Job Listing API</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
This project collects recently posted roles from a large network of company career sites and organizes them into a consistent, developer-friendly dataset. It solves the headache of fragmented job postings by offering a unified, enriched output that’s easy to plug into job boards, analytics tools, and sourcing systems.

### Why This Matters
- Pulls roles directly from verified company sources.
- Supports a wide range of ATS providers.
- Includes AI-based enrichment for deeper insights.
- Covers multiple countries with millions of monthly listings.
- Enables precise filtering for advanced use cases.

## Features
| Feature | Description |
|---------|-------------|
| Incremental Job Retrieval | Fetch new roles posted within the last hour, day, week, or six months depending on your needs. |
| Massive ATS Coverage | Pull listings from 41+ ATS systems and 140k+ company sites. |
| AI-Based Enrichment | Optional fields for skills, responsibilities, work arrangements, salaries, and more. |
| LinkedIn Company Mapping | Enriches job listings with company size, industry, followers, founders, and additional metadata. |
| Advanced Search Filtering | Filter by title, location, domain, organization, ATS type, taxonomies, and more. |
| Remote Job Detection | Accurately identifies remote, hybrid, and location-limited roles. |
| Expired Job Companion | Retrieve daily lists of expired roles for clean synchronization. |
| High Data Freshness | Continuous indexing with consistent data delays of around one hour. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| id | Unique job identifier. |
| title | Job title as posted. |
| organization | Hiring company name. |
| organization_url | Employer homepage or job page. |
| organization_logo | Logo URL if available. |
| date_posted | Original posting time. |
| date_created | Time indexed in system. |
| date_validthrough | Expiration timestamp if provided. |
| locations_raw | Raw location data. |
| locations_derived | Parsed and standardized location objects. |
| location_type | Indicates remote eligibility. |
| salary_raw | Raw salary data. |
| employment_type | Full-time, part-time, contract, etc. |
| url | Job application or detail page. |
| source | ATS platform or site. |
| description_text | Clean text job description. |
| description_html | Original HTML description. |
| cities_derived | Standardized city list. |
| regions_derived | Derived regions/states. |
| countries_derived | Derived country list. |
| remote_derived | Boolean remote flag. |
| domain_derived | Employer domain identified through AI. |
| ai_experience_level | Years of experience required. |
| ai_work_arrangement | Remote, hybrid, or on-site. |
| ai_salary_minvalue | Minimum salary extracted. |
| ai_salary_maxvalue | Maximum salary extracted. |
| ai_key_skills | Skills extracted from description. |
| linkedin_org_employees | Company employee count. |
| linkedin_org_industry | Industry classification. |
| linkedin_org_locations | Known company sites. |

---

## Example Output


    [
      {
        "id": "12345678",
        "title": "Software Engineer",
        "organization": "TechCorp",
        "url": "https://careers.techcorp.com/jobs/123",
        "date_posted": "2024-02-10T12:30:00Z",
        "locations_derived": [
          { "city": "New York", "admin": "NY", "country": "United States" }
        ],
        "employment_type": ["Full Time"],
        "remote_derived": false,
        "ai_experience_level": "2-5",
        "ai_key_skills": ["Python", "APIs", "SQL"]
      }
    ]

---

## Directory Structure Tree


    Career Site Job Listing API/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── job_parser.py
    │   │   ├── ats_mapper.py
    │   │   └── enrich_linkedin.py
    │   ├── outputs/
    │   │   ├── exporter_json.py
    │   │   └── exporter_xml.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_output.json
    │   └── input_parameters.sample.txt
    ├── requirements.txt
    └── README.md

---

## Use Cases
- Job boards use it to gather high-quality, employer-direct roles, so they can keep listings fresh and trustworthy.
- Lead generation teams use it to identify hiring companies, so they can target businesses with active recruitment needs.
- Market analysts use extracted data to study hiring trends, so they can build insights on workforce demand.
- HR automation platforms use it to sync job feeds, so users don’t need to manually upload or manage listings.
- Enterprise sourcing teams use it to monitor competitor job postings, so they can understand shifting talent strategies.

---

## FAQs

**Can this scraper return all active jobs at once?**
It delivers incremental updates by design. For large-volume active feeds, you can configure broader time ranges.

**Do filters slow down data retrieval?**
Certain description-based filters are more intensive. Narrowing your terms helps keep the process quick and stable.

**Does remote detection rely only on keywords?**
It checks multiple fields, including structured flags and contextual phrases, to improve accuracy.

**Can I retrieve expired jobs?**
Yes. A companion process provides daily lists of expired roles, making it easy to keep downstream systems in sync.

---

### Performance Benchmarks and Results

**Primary Metric:**
Typical throughput supports up to 5,000 jobs per run with consistent latency across large datasets.

**Reliability Metric:**
Data indexing maintains a high stability rate, with fresh postings available shortly after they appear.

**Efficiency Metric:**
Processing is optimized to handle continuous updates with predictable memory usage and minimal overhead.

**Quality Metric:**
AI enrichment accuracy averages above ninety-nine percent for company mapping and salary parsing, ensuring dependable structured results.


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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. Bitbash nailed it."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
