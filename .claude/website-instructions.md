# Smart Financial Planning LLC — website instructions

(Same content as CLAUDE.md in the site repo. Read this before any website work.)

## The business
- Owner: Rajesh (Raj) Otwani — Texas General Lines Agent, License #3217321, NPN #21291416. Licensed for Life, Accident & Health, and Property & Casualty in Texas.
- Business name: Smart Financial Planning LLC (always "LLC", never "Inc.")
- Market: Houston, TX area; families and pre-retirees.
- Products featured: Term Life, IUL, Annuities (MYGA, FIA, SPIA, DIA, QLAC, income riders), Final Expense. Also licensed for home/auto/business (P&C) — not yet on the site.
- Phone: (713) 231-6442 · Hours: Mon–Sat, 9am–10pm CST
- Email: raj.otwani@gmail.com (to be replaced by a business address on the domain)
- Facebook: https://www.facebook.com/profile.php?id=61590382359179
- Instant quote tool (main lead source): https://app.back9ins.com/apply/SmartFinancialPlan (BackNine)

## Website
- Live URL: https://www.smarterfinancialplan.com (NOT smartfinancialplan.com or smarterfinancialplanning.com — those belong to others)
- Local folder: C:\Users\jayot\Documents\GitHub\smart-financial-planning-website
- Repo: https://github.com/rajotwani/smart-financial-planning-website (GitHub Pages from main, Cloudflare in front)
- Plain static HTML + styles.css + menu.js. No build step. Push to main = live in ~1 minute.
- Header/footer are copied into every page — change all .html files together, including 404 and funnel pages.
- Pages: index, about, services (#term #iul #annuities #final-expense), annuities, contact; funnels life-quote and retirement-readiness with thank-you pages (noindex); 404.html uses absolute links.
- Forms post to FormSubmit (https://formsubmit.co/ajax/ea917fa2f663a855d8cccf80db20ca9c) from contact, life-quote, retirement-readiness. Never submit a live form to test without asking.

## Voice and compliance
- Plain English, warm, no jargon, no pressure.
- Never promise returns or "guaranteed growth"; don't call insurance/annuities an "investment".
- Annuity guarantees are backed by the issuing insurer's claims-paying ability; not FDIC-insured.
- Availability, pricing and features vary by state and carrier, subject to underwriting.
- Keep the license line and disclaimer in every footer. Don't claim states beyond those licensed.

## Before calling a change done
1. All internal links 200, anchors exist. 2. Check at 375px phone width and desktop; menu opens/closes, no sideways scroll. 3. No console errors. 4. Footer license + disclaimer intact. 5. Show Raj the change and ask before pushing to main.

## Open items (Nov 2026)
- Business email on the domain; then update every page and the FormSubmit key.
- Add home/auto/business section, or drop "property" from titles/footers.
- Add NY license to footer if/when active.
- Verify 404.html works after deploy.
