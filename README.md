# Creator & Freelancer Net-Profit & Fee Calculator

**Know what you actually keep — before you price anything.**

A free, single-file, zero-dependency web tool for creators and freelancers. No signup, no cookies, no tracking, no server — it runs entirely in your browser and works offline.

**▶ Live tool (EN): https://94cube-sys.github.io/creator-profit-calculator/**
**▶ 한국어판 (KRW): https://94cube-sys.github.io/creator-profit-calculator/ko.html**

![Creator & Freelancer Net-Profit & Fee Calculator](preview.png)

## Three tools in one page

### 1. Platform Fee & Payout Comparator
Enter a sale price and monthly volume and see your real net payout, take-home %, full fee breakdown, monthly net, and "the price to charge so you net $X" across:

| Platform | Default fees modelled |
|---|---|
| Gumroad — Direct | 10% + $0.50 + card processing 2.9% + $0.30 (auto 5% + $0.50 above $20k/mo) |
| Gumroad — Discover | 30% flat, processing included |
| Etsy | 6.5% transaction + payment processing by seller country (US/UK/KR/EU/AU/CA) + $0.20 listing |
| Kmong (크몽) | tiered 16.4% / 9.4% / 4.4% + 3.3% PG + 10% VAT → 21.67% effective |
| Latpeed (래피드) | 1.6% + 2.9% PG + 10% VAT → 4.95% effective |
| Freelance invoice | 0% platform + Stripe domestic / Stripe international / PayPal / Wise |

Plus a global currency-conversion field and an editable "Customize platform fees" rate table.

### 2. Freelance Hourly & Project Rate Calculator
Work backwards from the take-home you want (tax, expenses, buffer, billable hours) to your minimum hourly rate, day/week/month rates, tax set-aside, a "true hourly" figure across all hours, and a 3-tier project quote (Floor / Quote / Anchor).

### 3. YouTube Shorts / AdSense RPM Estimator
Monthly engaged views × RPM (country presets: US $0.328, KR $0.185, UK $0.166, and more) → monthly and annual revenue, per-video pay, break-even views against your costs, and views needed for a target monthly income.

Across all three: dark/light/auto theme, instant live calculation, shareable URL state (`#s=…`), print-ready PDF summary, and a mobile layout.

## Optional 2027 bundle

If you want to track this every month, there is **The 2027 Freelancer Bundle — Money + Sprint**, **$19 one-time** (two Excel / Google Sheets workbooks + free updates for the 2027 editions):

- **Freelancer Income & Tax Planner 2027** — 5 tabs: income, invoices and tax reserve
- **12-Week Sprint Tracker 2027** — 3 tabs + guide, three goals in twelve weeks

Save $7 vs. buying them separately; 30-day money-back guarantee.

**https://cube941.gumroad.com/l/2027-freelancer-bundle**

The calculator itself is free forever.

## 한국어판 — ko.html

`ko.html` is a separate Korean page built for the domestic market, not a translation of the fee list:

- **Currency:** KRW only, no USD conversion field.
- **Platforms compared:** 크몽 (tiered 16.4 / 9.4 / 4.4% + 3.3% PG + 10% VAT on fees), 탈잉 (ebook·VOD 20%, one-day 15%, multi-session 14%, membership 11% + 세금과공과 1/11 + 3.3% withholding), 클래스101 (payout ratio by service plan, PLUS·LITE 50% / PRO 30% / PREMIUM·BASIC 20%, minus 1/11 and withholding), 래트피드 (1.6% + 2.9% PG + VAT = 4.95%), and 직접 판매 (3.3% withholding, or VAT-inclusive/exclusive for registered businesses).
- **Extras:** an inverse "charge this much to net X" figure per platform, an editable rate table (15 rates), freelance hourly rate in KRW (rounded to ₩100), and a Shorts estimator that converts USD RPM to KRW with an editable exchange rate.
- **Links:** `EN / KO` switch in the top bar of both pages, `hreflang` alternates, and `ko.html` in `sitemap.xml`.

Sources for every Korean rate are in the page's "요율과 출처" section (kmong expert centre, 탈잉 tutor guide, 클래스101 creator help, 래트피드 terms).

## Notes

- Fee rates were checked in **December 2026** against each platform's published pricing (links are in the tool's "Rates & sources" section). Platforms change their pricing — every rate is editable in the tool.
- Estimates are for planning only, not tax, legal or financial advice.
- Platform names are used as factual references only; no affiliation.

## Run it locally

Download `index.html` (or `ko.html`) and open it in any browser — that is the whole app. Or serve the folder:

```bash
python3 -m http.server 8000
```

## License

Free to use, share and link. The HTML file may be redistributed unmodified with attribution.
