# Frontend Performance Audit (Anonymized Case)

## Overview
This repository contains an anonymized frontend performance audit of a real WordPress / WooCommerce website.

The audit focuses on Lighthouse-based performance analysis, comparison of mobile vs desktop behavior, and identification of root causes affecting Core Web Vitals.

All sensitive information (domain, brand, business details) has been removed.

---

## Scope
- Platform: WordPress + WooCommerce
- Pages analyzed:
  - Homepage
  - Category / Listing page
  - Product page
  - Events / Content page
- Devices:
  - Desktop
  - Mobile

---

## Tools Used
- Lighthouse (Chrome DevTools)
- PageSpeed Insights
- Chrome DevTools (Performance, Network, Layout Shifts)
- Excel (custom structured reporting)

---

## Key Findings
- Mobile performance is significantly worse than desktop
- JavaScript execution time is rarely the main bottleneck
- Major issues identified:
  - Late LCP on mobile
  - Severe CLS on listing and events pages
  - Render-blocking CSS and images
- Desktop product pages perform well; mobile versions require optimization

---

## Methodology
- Separate audits for mobile and desktop
- Lighthouse metric ranges (Good / Needs improvement / Poor)
- Root-cause analysis instead of generic recommendations
- Risk-based action plan (Low / Medium risk)

Details can be found in the `/methodology` folder.

---

## Deliverables
- Structured Lighthouse audit reports
- Core Web Vitals analysis
- Optimization roadmap
- Action plan with risk assessment

---

## Disclaimer
This is an anonymized case study based on a real project.
The original website and business details are not disclosed.
The content is provided for demonstration and portfolio purposes only.

---

GitHub: https://github.com/HuntGuter
LinkedIn: https://www.linkedin.com/in/huntguter/