# 🐄 حاسبات بيطرية | Vet Calculators

موقع ثابت ثنائي اللغة (عربي/إنجليزي) يضم حاسبات بيطرية ومزرعة مجانية مع مقالات
شرح لكل أداة، مهيأ للنشر على GitHub Pages مع دومين خاص، وللتقديم على Google AdSense.

A bilingual (Arabic/English) static website of free veterinary & farm
calculators, each with an explanatory article. Built to deploy on GitHub Pages
with a custom domain and to apply for Google AdSense.

## الأدوات — Tools

| الأداة | Arabic | English |
|---|---|---|
| حاسبة حمل الماشية | `gestation.html` | `en/gestation.html` |
| حاسبة جرعات الأدوية | `dosage.html` | `en/dosage.html` |
| متتبع فقاسة البيض | `incubation.html` | `en/incubation.html` |
| حاسبة عمر الحيوان | `age.html` | `en/age.html` |
| حاسبة تكلفة العلف والربح | `feed.html` | `en/feed.html` |

Plus home, About, Privacy and Contact pages in both languages (18 pages total).

## البنية — Structure

```
vet-calculators-site/
├── index.html            Arabic home (RTL)
├── gestation.html        ┐
├── dosage.html           │ Arabic tool pages
├── incubation.html       │
├── age.html              │
├── feed.html             ┘
├── about.html  privacy.html  contact.html
├── en/                   English mirror (LTR): index + 5 tools + about/privacy/contact
├── assets/style.css      shared stylesheet (system fonts, no CDNs)
├── sitemap.xml
└── robots.txt
```

- Pure HTML/CSS/vanilla JS. No build step, no external requests.
- User data (saved animals, drugs, batches) stays in `localStorage` on the device.
- Ad placeholders are marked with `<!-- AdSense slot -->` comments.

## النشر — Deploy steps

### 1) GitHub Pages
1. Create a GitHub repository (e.g. `vet-calculators`) and push this folder's contents to the `main` branch.
2. Repo → **Settings → Pages** → Source: *Deploy from a branch* → `main` / `(root)` → Save.
3. The site goes live at `https://<username>.github.io/vet-calculators/` within a few minutes.

### 2) Custom domain (required for AdSense — a `github.io` subdomain is usually rejected)
1. Buy a domain (~$10–15/year, e.g. from Cloudflare Registrar, Porkbun or Namecheap).
2. At the registrar, add DNS records pointing to GitHub Pages:
   - `A` records for the apex domain → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` for `www` → `<username>.github.io`
3. Repo → Settings → Pages → Custom domain: enter the domain → Save (this creates a `CNAME` file in the repo).
4. Wait for DNS, then tick **Enforce HTTPS**.
5. Replace `example.com` in `sitemap.xml`, `robots.txt` and every page's
   `hreflang` links with the real domain. Replace `hello@example.com` in the
   contact pages with a real email address.

### 3) Google Search Console
1. Add the domain as a property at search.google.com/search-console (DNS TXT verification).
2. Submit `sitemap.xml`.
3. Check that pages get indexed (Coverage/Pages report) over the following days.

### 4) Google AdSense application checklist
- [ ] Applicant is 18+ with a Google account; one AdSense account per person.
- [ ] Site live on the **custom domain** with HTTPS (not the `github.io` subdomain).
- [ ] Original content in place: 5 tool pages with full articles + About/Privacy/Contact in both languages (already done in this repo). More tools/articles over time help approval and traffic.
- [ ] Privacy page mentions cookies + Google third-party advertising cookies (already written).
- [ ] Apply at google.com/adsense → add the site → paste the AdSense code snippet into the `<head>` of every page (or use Auto ads) → request review. Review typically takes a few days to 2–4 weeks.
- [ ] After approval: create ad units and paste each unit's code where the
      `<!-- AdSense slot -->` placeholders are; add an `ads.txt` file at the
      site root with the line AdSense gives you
      (`google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0`).
- [ ] Identity verification in AdSense; address PIN arrives by post (~3 weeks)
      once earnings reach the verification threshold.
- [ ] Payout (Egypt): bank **wire transfer**; payment threshold **EGP 5,000**
      (~$100); paid between the 21st–26th of the month after reaching it.
      Needs a bank account with SWIFT details.

### Growing traffic (the part that actually makes money)
- Earnings ≈ pageviews × RPM ÷ 1000. Arabic/Egypt traffic RPM is roughly
  $0.5–3; English/US traffic is far higher — hence the bilingual site.
- Add a new calculator + article regularly; each tool targets searches with
  little Arabic competition (e.g. «حاسبة حمل البقرة», «مدة حمل الجاموسة»).
- Share tools in farmer/vet-student groups; make short videos demoing each tool.

## تنبيه — Disclaimer

أدوات تعليمية؛ التواريخ والجرعات تقريبية ويجب التحقق منها والمتابعة مع طبيب
بيطري قبل أي استخدام عملي. Educational tools only — always verify and consult
a veterinarian.

## الرخصة — License

MIT
