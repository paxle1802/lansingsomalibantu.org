# lansingsomalibantu.org

Static site for the **Lansing Somali Bantu Organization** — a 501(c)(3) nonprofit in Lansing, Michigan.
**EIN 90-0421235** · IRS ruling 2008-08 · NTEE P84 · principal officer **Abdalla Mukoma**.

Built at the organisation's request. The domain and this repository are handed to the organisation once its Claude for Nonprofits application resolves.

## Stack

Plain HTML + CSS, one small JS file for the mobile menu. No build step, no dependencies. Deploys to GitHub Pages.

```
index.html        Home — services first
programs.html     ESL, after-school, interpretation, employment help
about.html        History of the org and the Somali Bantu community; mission
leadership.html   Board and staff (10 named people)
contact.html      Address, hours, phones, email, EIN
assets/css/       styles.css — palette taken from the org's printed brochure
assets/js/        main.js — mobile nav toggle only
images/           lsbbroch_21.jpg — the org's own programs brochure
```

## Where the content came from

Every line is first-party. Nothing was invented.

| Content | Source |
|---|---|
| Mission (quoted verbatim on About) | the organisation's own printed brochure, `images/lsbbroch_21.jpg` |
| Program names, days and times | same brochure |
| Board and staff, 10 names and roles | same brochure |
| History, Somali Bantu background, education section | the organisation's previous website, archived 2013–2019 at `web.archive.org/web/*/lansingsomalibantu.org` |
| Interpretation languages (Bantu, Chizigua, Swahili, Somali, Burundi) | previous website, Programs page |
| Phone numbers | brochure **and** previous website — they agree |
| EIN, legal name, ruling year, officer | IRS Business Master File + Form 990-N FY2025 |

## ⚠️ Blocking before launch

1. **Confirm the office address with Abdalla Mukoma.** Three exist in the organisation's own records and they disagree:
   - `3135 Pennsylvania Ave, Lansing MI 48910` — the brochure. **Currently published on `contact.html`.**
   - `2722 E. Michigan Ave Ste. 25, Lansing MI 48912` — the previous website, c. 2016
   - `1216 W Ottawa St` — Form 990-N FY2025, possibly a mailing address rather than the office

   A wrong address sends families to the wrong door. See the HTML comment in `contact.html`.
2. **Confirm current board and roles.** The brochure is undated; people may have changed.
3. **Set up `info@lansingsomalibantu.org`** — MX records must exist before the address is printed as live.
4. **Ask whether the organisation wants photographs of its own programs.** The site currently carries only the brochure image.

## Deploy

```
apex A     -> 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
www CNAME  -> <account>.github.io
MX         -> mail provider for info@lansingsomalibantu.org
```

`CNAME`, `.nojekyll`, `robots.txt` and `sitemap.xml` are in place. Register the domain for **2 years**; do not transfer it before the nonprofit application resolves.

## Handoff

Domain, this repository, registrar login, expiry date, renewal cost, EPP code, full DNS record set and the auto-renew decision all go to the organisation once the application resolves. Owner of record at the organisation: to be named.
