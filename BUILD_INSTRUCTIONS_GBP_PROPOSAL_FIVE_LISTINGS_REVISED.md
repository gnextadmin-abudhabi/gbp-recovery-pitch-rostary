# Build Instruction — Two-Option GBP Portfolio Recovery Proposal

## 1. Project goal

Build a polished, responsive, single-page HTML proposal for a UAE holding company that manages **five Google Business Profiles** across multiple brands and branches.

The final proposal must present **only two commercial options**:

1. **Option A — With Website**
2. **Option B — Without Website**

Do not create additional diagnostic, per-profile, starter, premium, or standalone packages. The initial audit and all sub-services must appear inside one of the two main options.

---

## 2. Reference design

Use the design language and content rhythm of:

`https://career-lab.gnext.space/`

The new proposal must feel like part of the same proposal family, but it should not be a direct copy.

### Key visual characteristics to reproduce

- High-end editorial proposal layout
- Large dark navy hero
- Oversized, tightly tracked headline
- Bright blue and pale cyan accents
- Warm off-white or cream page background
- Strong numbered sections such as:
  - `01 · Our Reading`
  - `02 · Profile Evidence`
  - `03 · Service Providers`
- Wide content container, approximately 1180px
- Thin borders and restrained shadows
- Squared or slightly rounded cards, not overly rounded SaaS-style cards
- Alternating dark and light sections
- Large pricing cards
- Strong footer with both brands, office address and contact details
- Responsive mobile layout
- Print-friendly styling

---

## 3. Brand palette

Use CSS custom properties.

```css
:root {
  --ink: #071426;
  --ink-2: #0d2038;
  --paper: #f5f1e8;
  --paper-2: #ebe4d6;
  --white: #ffffff;
  --blue: #2575ff;
  --cyan: #71d7ff;
  --lime: #bcff61;
  --text: #15243a;
  --muted: #627086;
  --line: #d9d2c5;
  --danger: #df4b55;
  --warning: #e59a18;
  --success: #159663;
}
```

### Color usage

- Dark navy: header, hero, provider cards and alternating timeline cards
- Warm cream: main page background
- White: cards and tables
- Electric blue: section accents, recommended option, numbers and borders
- Cyan: secondary brand highlight
- Lime: narrow announcement strip and selective callouts
- Red/amber: profile issue cards only

---

## 4. Typography

Use `Inter`, with Arial/Helvetica fallback.

### Headings

- Hero heading: `clamp(52px, 7.8vw, 104px)`
- Section H2: `clamp(38px, 5vw, 68px)`
- Strong negative letter spacing:
  - Hero: around `-0.065em`
  - H2: around `-0.05em`
- Headlines should feel editorial, not like a generic corporate template

### Body

- Base line-height: 1.65
- Lead copy: 18–20px
- Supporting copy: 14–16px
- Section labels: uppercase, 11–13px, wide letter spacing

---

## 5. Header

Create a sticky dark header.

### Left

`GNEXT × GXLOCATE`

- GNEXT in white
- “× GXLOCATE” in cyan

### Right navigation

- Our Reading
- Profile Issues
- About Us
- Two Options
- Process
- Terms

On mobile, hide the navigation links and retain the brand.

---

## 6. Hero section

### Eyebrow

`Proposal · Confidential · July 2026`

### Main headline

```text
Five suspended listings.
Two clear recovery options.
```

### Introduction

Explain that the proposal is for a UAE holding company managing five Google Business Profiles across multiple brands and branches.

### Four metrics

- 5 — Google Business Profiles
- 2 — Commercial options only
- 1 — Portfolio-wide strategy
- UAE — Local market expertise

### Announcement strip below hero

Use lime background and dark text:

```text
OPTION A — WITH WEBSITE & AUTHORITY BUILDING | OPTION B — WITHOUT WEBSITE
```

---

## 7. Section 01 — Our Reading

### Main message

This is a portfolio-level compliance issue, not five unrelated appeals.

Explain:

- Shared Google account or management structure
- Same-brand branches plus different brands
- Repeated corrections and rejections
- Possible problems with identity, evidence, ownership, location eligibility or account structure

### Three cards

1. Shared account exposure
2. Separate eligibility
3. Repeated rejection

---


## 8. Section 02 — Business Portfolio Information

Add a dedicated section immediately after “Our Reading.”

### Scope disclosure

The supplied ZIP contains two Google Business Profile Manager screenshots with **10 visible profile rows**, while the quotation is for **five selected listings**. State this clearly and request confirmation of the five profiles in the contracted scope before commencement.

### Business rows visible in the screenshots

| Business shown | Location shown | Status shown |
|---|---|---|
| SONAS ROASTERY BR-1 | CC6V+GGW, Ajman | Verified |
| SONAS ROASTERY — Branch 09 | 9FJC+3JP, Ajman | Verified |
| SONAS ROASTERY SHARJAH BR 2 | Al Dhaid, Sharjah | Verification required |
| ZAFRANI — Al Dhaid | 7VQP+533, Al Dhaid, Sharjah | Verification required |
| Zafrani-Al Dhaid | 7VQP+533, Al Dhaid, Sharjah | Verification required |
| Big Deal Mart | Sajaa Industrial Area, Sharjah | Suspended |
| SONAS ROASTERY BR-3 | 9FPP+G3W, Ajman | Verification required |
| SONAS ROASTERY BR-4 | 9FPP+G3W, Ajman | Verified |
| SONAS ROASTERY BR-6 | CHR2+5HP, Ajman | Verification required |
| ZAFRANI — AL JERF | CGJM+JG5, Ajman | Verification required |

### Portfolio observations

Mention carefully:

- Several Sonas Roastery branch profiles are visible.
- Two Zafrani entries appear at the same Al Dhaid plus-code location.
- Big Deal Mart is visibly marked suspended.
- The portfolio contains mixed statuses: verified, verification required and suspended.
- Brand relationships, duplicate-risk, branch eligibility, physical premises, signage and ownership must be validated before restructuring or appeal submission.

Do not claim the screenshots prove duplicate violations. Present duplication only as a risk that requires investigation.

Add this exact clarification:

> Pricing in Option A and Option B covers five confirmed listings only. Any additional profile beyond those five requires a written scope adjustment.

---

## 9. Section 03 — Profile Evidence

Use the screenshots supplied by the client as the factual basis.

### Visible issues to mention

1. **Authorisation was not demonstrated**
   - Google says the verification video did not show proof that the person recording was authorised to represent the business.

2. **Business name was not shown on legitimate assets**
   - Google expects the business name on permanent signage, branded vehicles, invoices or other genuine operational assets.

3. **The video did not clearly show the business**
   - The video failed to sufficiently connect premises, storefront, operations, equipment or staff to the profile.

4. **Mixed statuses across the portfolio**
   - Some profiles appear verified, others require verification and others are suspended.

### Evidence recommendation callout

Mention a separate checklist for every location:

- Permanent exterior signage
- Entrance and street context
- Interior and staff-only access
- Tools, equipment, stock or operational setup
- Branded business documents
- Proof of management authority
- Uninterrupted video route

Do not overstate or identify unclear business names from low-resolution screenshots.

---

## 10. Section 04 — Service Providers

Create two dark side-by-side cards.

### GNEXT LLC

Description:

> Full-service digital agency specialising in website development, brand strategy, software, automation and performance marketing for UAE businesses.

Role:

- Website design
- Content structure
- Hosting
- Technical setup
- Digital credibility foundation

### GXLOCATE

Description:

> Local SEO and Google Business Profile specialist supporting UAE companies with profile compliance, reinstatement, Maps optimisation and location authority.

Role:

- Portfolio audit
- Profile corrections
- Appeals
- Verification preparation
- Reinstatement handling
- Authority building

---

## 11. Section 05 — Exactly Two Options

This is the most important rule.

Do not show four options.

Do not present audit as a separate product.

Do not present per-profile recovery as a third option.

All line items are components of Option A or Option B.

### Option A — With Website

Mark as recommended.

#### Title

`Website, authority building and GBP recovery`

#### Total

`AED 9,950 + 5% VAT`

#### Pricing breakdown

| Item | Price |
|---|---:|
| Website design and development | AED 3,500 |
| Website content and keyword research | AED 500 |
| Technical and local SEO setup | Included |
| Domain, hosting and SSL — first year | AED 750 |
| GBP audit, compliance review, corrections and reinstatement handling — AED 800 × 5 | AED 4,000 |
| Authority building for all five locations | AED 1,200 |
| **Total** | **AED 9,950** |

#### Website scope

- Home
- About
- Brands
- Services
- Locations
- Contact
- Dedicated content for relevant brands and branches
- Mobile-responsive design
- Basic English content
- Service and location keywords
- Google Maps integration
- Contact forms
- Social links
- Client ownership of domain, hosting, content and admin access

#### Clarification

The website supports brand and location consistency but does not guarantee Google reinstatement.

---

### Option B — Without Website

#### Title

`Document-led GBP recovery for all five listings`

#### Total

`AED 6,750 + 5% VAT`

#### Pricing breakdown

| Item | Price |
|---|---:|
| Portfolio audit and account-structure review — all five listings | AED 1,250 |
| Document and evidence review | Included |
| Profile correction, appeal preparation and reinstatement handling — AED 1,100 × 5 | AED 5,500 |
| Eligible follow-up and escalation support | Included |
| **Total** | **AED 6,750** |

#### Included recovery scope

- Review all five profile statuses
- Review previous rejection history
- Assess account ownership and Business Group structure
- Check names, categories, addresses, phone numbers and websites
- Review all available evidence
- Create separate verification checklist per location
- Correct profiles where permitted
- Prepare and submit appeals
- Handle reinstatement follow-up
- Support video, email or live verification when requested

---

## 12. Section 06 — Comparison Table

Use only two columns for the options.

Rows:

- Portfolio and account-structure audit
- Profile correction and appeal handling
- Verification-video preparation
- New website
- Content and keyword research
- Authority building
- Year 1 domain, hosting and SSL
- Total before VAT

Totals:

- Option A: AED 9,950
- Option B: AED 6,750

---

## 13. Section 07 — Process

Use five phases:

1. Discovery — Days 1–3
2. Portfolio Audit — Days 3–7
3. Evidence & Corrections — Days 5–10
4. Appeals & Verification — From Day 8
5. Follow-up — Google-led

### Timeline disclosure

- Internal audit and preparation: approximately 5–10 working days after receiving complete information
- Website under Option A: approximately 15–20 working days
- Google review: several days to several weeks
- Profiles may receive decisions at different times
- Never promise an exact reinstatement date

---

## 14. Section 08 — Relevant Experience

Use three anonymised experience cards:

1. Repeated suspension recovery
2. Video and live verification support
3. Affiliation and ownership confirmation

Include this disclaimer:

> Client names are omitted for confidentiality. Previous outcomes demonstrate experience but do not guarantee the result of a new Google review.

---

## 15. Section 09 — Commercial Terms

### Option A payment

- 50% at confirmation
- 30% after website completion and profile corrections
- 20% after agreed appeals are submitted

### Option B payment

- 50% at confirmation
- 50% after corrections and appeal submission

### Failed reinstatement

- Review the new rejection reason
- Make eligible corrections
- One additional appeal or escalation attempt where Google permits
- No guarantee
- Fee is for professional work and is not refundable solely due to Google’s final decision

### Recurring charges

- No mandatory monthly GBP charge
- Option A hosting/domain renew from Year 2
- Website maintenance, SEO and ongoing GBP management are optional

### Ownership

- Client owns domain
- Client owns hosting account
- Client owns content
- Client receives full administrative access

---

## 16. Footer

Use a dark footer with three columns.

### Column 1

GNEXT × GXLOCATE description

### Column 2 — GNEXT

- Full-Service Digital Agency
- www.gnext.ae
- info@gnext.ae
- +971 55 611 5985
- +971 50 611 5911

### Column 3 — GXLOCATE

- Local SEO & GBP Specialist
- www.gxlocate.com
- info@gxlocate.com
- +971 58 556 8611

### Bottom line

```text
Mazyad Mall, Tower 1, Office 603, MBZ City, Abu Dhabi, UAE
© 2026 GNEXT LLC × GXLOCATE
Confidential proposal
All prices exclude 5% UAE VAT.
```

---

## 17. Technical requirements

- Single standalone HTML file
- Inline CSS preferred
- No JavaScript required
- Semantic HTML sections
- Anchor navigation
- Responsive under 900px
- Print-friendly CSS
- No external image dependency required
- No frameworks
- No stock-photo hero
- Avoid excessive gradients, glassmorphism and rounded SaaS cards
- Preserve high contrast and professional B2B tone

---

## 18. Acceptance checklist

Before finalising, verify:

- [ ] Exactly two options are displayed
- [ ] Option A total is AED 9,950
- [ ] Option B total is AED 6,750
- [ ] Authority building is AED 1,200 for all five locations
- [ ] Option A GBP handling is AED 800 × 5
- [ ] Option B GBP handling is AED 1,100 × 5
- [ ] The visible screenshot issues are included
- [ ] All 10 visible business rows are shown in a portfolio snapshot
- [ ] The proposal clearly states that pricing covers only five confirmed listings
- [ ] No reinstatement guarantee is made
- [ ] Google-controlled timelines are disclosed
- [ ] GNEXT and GXLOCATE appear in header and footer
- [ ] Domain and hosting ownership belongs to the client
- [ ] The visual pattern resembles the Career Lab proposal family


---

# Confirmed Five-Listing Commercial Revision

## Confirmed listings

1. **Big Deal Mart** — Sajaa Industrial Area, Sharjah  
   Status: Suspended  
   Service: Profile correction, appeal preparation and reinstatement handling

2. **Sonas Roastery BR-3** — Ajman  
   Status: Verification required  
   Service: Verification preparation and handling

3. **Sonas Roastery BR-4** — Ajman  
   Status: Verified and live  
   Service: One-time profile optimization only

4. **Sonas Roastery BR-6** — Ajman  
   Status: Verification required  
   Service: Verification preparation and handling

5. **Zafrani - Al Jerf** — Ajman  
   Status: Verification required  
   Service: Verification preparation and handling

## Revised commercial basis

- Recovery or verification handling applies to **four listings only**
- The already-live Sonas Roastery BR-4 listing receives **one-time optimization only**
- One-time optimization fee for the live profile: **AED 500**
- Authority building continues to cover **all five locations**

## Revised Option A — With Website

| Item | Price |
|---|---:|
| Website design and development | AED 3,500 |
| Website content and keyword research | AED 500 |
| Technical and local SEO setup | Included |
| Domain, hosting and SSL — first year | AED 750 |
| Verification/reinstatement handling — AED 800 × 4 | AED 3,200 |
| One-time optimization of Sonas Roastery BR-4 | AED 500 |
| Authority building for all five locations | AED 1,200 |
| **Total** | **AED 9,650 + VAT** |

## Revised Option B — Without Website

| Item | Price |
|---|---:|
| Portfolio audit and account-structure review | AED 1,250 |
| Document and evidence review | Included |
| Verification/reinstatement handling — AED 1,100 × 4 | AED 4,400 |
| One-time optimization of Sonas Roastery BR-4 | AED 500 |
| Follow-up and eligible escalation support | Included |
| **Total** | **AED 6,150 + VAT** |

## Live-profile optimization scope

For Sonas Roastery BR-4, include:

- Primary and secondary category review
- Business description optimization
- Services and products review
- Attributes and profile completeness check
- Opening hours and contact details review
- Website and map-link consistency check
- Photo and content recommendations
- Basic local SEO optimization recommendations

Do not include appeal or reinstatement language for this live profile.
