# Scheme data verification

Checked on **2026-11-29** against `backend/schemes.json` (second pass). No scheme rules, amounts or links were corrected.

## Result

**Not all of the data could be verified.** No entry has had every field (rules, benefits, documents and link) confirmed, so none should be marked `"rules_verified": true` yet.

| Status | Entries | Meaning |
|---|---|---|
| Main points checked | 15 | At least some main points were read on an official page or document. See the limits for each |
| Not found | 1 | `early_intervention` was not on the National Trust scheme list or menu |
| Not verified | 5 | `nhfdc_loan`, `swavlamban_insurance`, `rci_training`, `nrhm_rehab`, `state_disability_pension` |

"Official" includes government web pages, guideline documents, press releases and the myScheme portal. Press releases and portal summaries are weaker than current guidelines. PDF text was extracted by machine.

## All 21 entries

| App id | Checked | What is wrong in the app | Still open |
|---|---|---|---|
| udid_card | Yes, partial | Lists 10 disability types (there are 21). Residence proof matches "proof of address" | Whether 40% is shown anywhere as a condition: the FAQ says any citizen with full or partial disability may apply |
| adip_scheme | Yes | Income limit too low; intellectual disability missing | Whether the scheme continues after 31 March 2026 |
| pre_matric_scholarship | Yes | Mental illness missing; age limit; amounts | Document list |
| post_matric_scholarship | Yes | Mental illness missing; age limit; amounts | Document list |
| top_class_education | Yes | Mental illness missing; age limit; amounts | Notified institutes, document list |
| national_fellowship | Yes | Rates out of date; age limit | HRA, current application window |
| niramaya | Yes, partial | 35% minimum not found; premium and OPD wording | Current fees and the date of the new benefit chart |
| disha_scheme | Yes, partial | It is a centre-based scheme run through registered organisations; 35% and income certificate not found | Fees, transport benefit, current sanctions |
| early_intervention | Not found | No scheme of this name | Ask the National Trust |
| pm_awas_pwd | Yes, partial | Income and age rules wrong; rural only | Ground-floor claim, how a household applies |
| igndps | Yes, partial | Rupee income limit not found; poverty-line condition | State top-ups, documents |
| state_disability_pension | No | One national rule cannot cover all states | Choose a state |
| ayushman_bharat | Yes, partial | Income limit wrong | Current household list rules, hospitalisation days, documents |
| swavlamban_insurance | No | May be discontinued | Official confirmation |
| nrhm_rehab | No | No scheme of this description found | Source |
| ddrs | Yes | It funds NGOs, not individuals | Nothing for individual eligibility |
| nhfdc_loan | No | Possibly state-specific rules | Official corporation site |
| nsti_skill_training | Yes, for the national plan only | Age, income and types differ from the plan | Which programme the app means |
| rci_training | No | May not be a disability benefit | Course admission rules |
| railway_pass | Yes, older source | Only four categories; 75% is not universal | Current Railway Board circular |
| alimco | Role only | An ADIP implementing agency, listed as if a separate scheme | Any separate sales terms |

## Findings

### Scholarships and fellowship

Source: full guideline of 25 September 2024 [S1] and revision of 4 September 2025 [S2].

- All components are open to benchmark disability, 40% or more, **as defined in the RPwD Act 2016**. The app leaves mental illness out of pre-matric, post-matric and top class. That the Act's list includes mental illness is general knowledge; the Act was not opened.
- **No age limit was found** for pre-matric, post-matric, top class or the National Fellowship. The one "Age" section found (13.3, below 35) belongs to the National Overseas Scholarship, which is not in the app.
- Parental income: pre-matric and post-matric ₹2.5 lakh, top class ₹8 lakh (all match). The fellowship has no income ceiling (matches).
- Applicants need a disability certificate, Aadhaar, and UDID or enrolment. The app has no UDID document.
- Not more than two children with disabilities of the same parents can benefit, and a holder cannot take another scholarship. The app mentions neither.

| Scheme | Official current amounts |
|---|---|
| Pre-matric (classes IX–X) | Maintenance ₹800 a month hostellers, ₹500 day scholars; books ₹1,000 a year; disability allowance ₹4,000 (visual or intellectual) or ₹2,000 (others) |
| Post-matric (class XI to postgraduate) | Admission and tuition up to ₹1.40 lakh a year; other fees up to ₹10,000; maintenance ₹1,200 or ₹650 a month; books ₹1,500; disability allowance as above |
| Top class | Tuition up to ₹1.90 lakh a year; other fees up to ₹10,000; maintenance ₹3,000 or ₹1,500 a month; special allowance ₹2,000 a month; books ₹5,000 a year; computer ₹45,000 once; aids ₹30,000 once |
| National Fellowship | **₹37,000 a month for 2 years, then ₹42,000** for up to 3 more, at par with UGC rates (the app shows ₹31,000 and ₹35,000, which match an older 2021 notice [S3]). Contingency ₹10,000 then ₹20,500; for science and engineering ₹12,000 then ₹25,000. 200 slots, selected through UGC-NET or CSIR-NET JRF |

### ADIP (assistive devices)

Source: revision dated 26 September 2024 [S4].

- Any age; 40% or more; UDID or enrolment with a disability certificate; Aadhaar.
- Monthly income up to ₹30,000 (₹3.6 lakh a year): full cost up to ₹22,500, 50% from ₹22,501 to ₹30,000. The app stops at ₹2.4 lakh a year.
- No help for the same purpose in the previous 3 years; shorter for some items for children under 18, with exceptions.
- Includes provision for people with intellectual and developmental disabilities, which the app's types leave out.
- Motorised tricycle or wheelchair: 80% or more, age 16 or older, subsidy ₹50,000, once in 5 years, with exclusions including severe cognitive impairment. Some students may qualify at 40% under ADIP-SSA.
- A text search found no mention of two-wheelers, scooters, side wheels or retrofitting. The separate list of approved devices was not read.
- **The scheme is approved only to 31 March 2026** [S4] [S5]. No extension or replacement was found.
- DEPwD says individuals can apply on the ARJUN portal [S5]. The app's link redirects to the DEPwD home page.

### UDID

Sources: [S6] [S7].

- Any Indian citizen with full or partial disability can apply.
- Documents: photo, Aadhaar (mandatory), proof of address, and a disability certificate if the person already has one.
- The card recognises 21 disability types under the RPwD Act 2016.

### National Trust: Niramaya and DISHA

The National Trust's current pages are on **nationaltrust.nic.in** [S8] [S9]. The app links to the older site, which asked for a login on its home page.

- Niramaya: people with a National Trust Act disability, a valid certificate and UDID or enrolment. Cover up to ₹1 lakh, reimbursement only.
- **Correction to the first version of this report:** the current page shows an **OPD limit of ₹19,000**, not ₹14,500 (the older guideline [S10]). It also shows hospitalisation ₹55,000, therapies ₹20,000, AYUSH ₹4,000 and transport ₹2,000. The page shows no date.
- Fees come only from the older guideline [S10]: ₹250 for BPL and family income up to ₹15,000 a month, ₹500 above that.
- DISHA: ages 0–10, National Trust Act disabilities, delivered through Disha day-care centres run by registered organisations.

### PM Awas Yojana (Gramin)

Sources: [S11] [S12].

- A **rural** housing scheme. Households with a pucca roof or wall, or more than 2 rooms, are filtered out.
- Further automatic exclusions include any family member earning over ₹15,000 a month, income or professional tax payers, a government employee in the household, a motorised three- or four-wheeler, and certain land, credit and business conditions. The app's ₹3 lakh yearly limit and age 18–80 do not appear.
- States aim, where possible, for 5% of beneficiaries to be people with disabilities.
- ₹1.20 lakh in plains and ₹1.30 lakh in hill areas (matches).

### Disability pension (IGNDPS)

- Ages 18–79, severe or multiple disabilities, family below the poverty line, ₹300 a month central assistance [S13].
- The myScheme summary says 80% or more and below the poverty line [S14].
- Neither shows the app's ₹60,000 income limit.

### Ayushman Bharat PM-JAY

Sources: [S15] [S16].

- **Everyone aged 70 or older is eligible, whatever their income.**
- The base scheme covers identified poor and vulnerable families, ₹5 lakh per family a year for secondary and tertiary hospital care. These releases show no ₹1 lakh income test.

### Railway concession

Source: Ministry of Railways release, **3 December 2019** [S17]. A current circular could not be opened, so check this before changing data.

| Category | Single-journey concession |
|---|---|
| Orthopaedically disabled or paraplegic who cannot travel without an escort | 75% in second, sleeper, first class, AC chair car and AC 3-tier; 50% in AC 2-tier and AC first; 25% in some Rajdhani and Shatabdi classes |
| Intellectual disability (the release uses an older term), cannot travel without an escort | Grouped with the row above in the release |
| Total loss of sight | Grouped with the rows above |
| Total hearing **and** speech impairment together | 50% in second, sleeper and first class |

One escort receives the same concession.

### DDRS

A grant to NGOs; the pages read show no way for individuals to apply [S18].

### Skill training

The DEPwD National Action Plan: ages 15–59, 40% or more, UDID or enrolment, Aadhaar; no income limit found in the trainee clause [S19]. The app calls its entry "NSTI / MSDE". No official NSTI rule specific to this entry was found.

### Early intervention and ALIMCO

- "Home-Based Early Intervention" was not on the older National Trust list [S20] or in the scheme menu seen on the new site [S8]. This does not prove it never existed.
- DEPwD lists ALIMCO as an ADIP implementing agency [S5].

## Not verified

| Entry | What was found | Next step |
|---|---|---|
| nhfdc_loan | The corporation's site failed with a certificate error, which was not bypassed. DEPwD confirms the loan scheme but gives no terms [S21]. A search summary of the corporation's FAQ says age over 18, no upper age limit and no income test. A myScheme page with ages 18–55 and ₹50 lakh is **Haryana's** version | Get the current terms from NDFDC (helpline 1800 11 4515, from a search summary) |
| swavlamban_insurance | One search summary reported a March 2025 Rajya Sabha answer saying it was discontinued; the page could not be opened. A later search found no such confirmation | Ask DEPwD, or open the [answer](https://rsdebate.nic.in/bitstream/123456789/757954/1/PQ_267_12032025_U1572_p459_p459.pdf) |
| rci_training | No general admission rule found. Courses train rehabilitation professionals, and rules differ by course | Check each course notice; consider removing it |
| nrhm_rehab | Only related programmes found (child health screening, deafness prevention) | Hide until there is a source |
| state_disability_pension | Differs by state | Choose the first state, then check its rules |

## Application links

Tested once from one computer with an automated request. A successful response does not prove the page is the right one.

| Result | App ids |
|---|---|
| Address did not resolve | `pm_awas_pwd` (pmayg.nic.in), `igndps` and `state_disability_pension` (nsap.nic.in), `nhfdc_loan` (nhfdc.nic.in) |
| Not found (404) | `railway_pass` |
| Login page (403) | `early_intervention`, `disha_scheme` (older National Trust home page) |
| Timed out | `ayushman_bharat` (pmjay.gov.in) |
| Redirects to DEPwD home page, not a scheme page | `adip_scheme`, `ddrs`, `swavlamban_insurance` |
| Responded | The other 10. Of these, the contents of each linked page were not checked |

Some failures may be temporary or depend on the network.

## Suggested order for corrections

1. **Links:** replace broken ones with pages that open, such as the new National Trust pages and ARJUN for ADIP.
2. **Scholarships and fellowship:** best-sourced. Fix types, remove age limits, update amounts, add UDID.
3. **ADIP, UDID, Niramaya:** update, and show the open questions.
4. **Remove or relabel:** DDRS, early intervention, ALIMCO, NRHM, and Swavlamban once confirmed.
5. **Keep as "check on official site":** Ayushman Bharat, railway, housing and pensions, whose rules do not fit a simple age and income test.

## Not covered

- Most required-document lists and many individual benefit lines.
- Scheme descriptions.
- `backend/document_guidance.json` (document steps, time and cost).
- The chatbot's certificate and Aadhaar answers, and its generated replies.

## How the app handles this

The app makes no eligibility decision unless an entry has `"rules_verified": true`. No entry has it, so every scheme shows **"Check on official site"**. Stored descriptions, benefits, document lists and links are still displayed, including the errors above. Before setting the flag, check every rule in the entry and record the source and date.

## Sources

- **S1:** [Scholarship guidelines, 25 September 2024](https://cdnbbsr.s3waas.gov.in/s3e58aea67b01fa747687f038dfde066f6/uploads/2024/09/202409261656732428.pdf)
- **S2:** [Scholarship revision, 4 September 2025](https://cdnbbsr.s3waas.gov.in/s3e58aea67b01fa747687f038dfde066f6/uploads/2025/09/202509111852335844.pdf)
- **S3:** [UGC fellowship notice, December 2021](https://www.ugc.gov.in/pdfnews/1946303_Notification-NFPwD-2020-21-21-12-2021.pdf)
- **S4:** [ADIP revision, 26 September 2024](https://cdnbbsr.s3waas.gov.in/s3e58aea67b01fa747687f038dfde066f6/uploads/2024/09/202409271355861874.pdf)
- **S5:** [DEPwD: ADIP](https://depwd.gov.in/en/adip/)
- **S6:** [UDID FAQs](https://swavlambancard.gov.in/faqs)
- **S7:** [DEPwD: Unique Disability ID](https://depwd.gov.in/unique-disability-id-udid/)
- **S8:** [National Trust: DISHA](https://nationaltrust.nic.in/disha-scheme/)
- **S9:** [National Trust: about Niramaya](https://nationaltrust.nic.in/about-niramaya/)
- **S10:** [Older Niramaya guidelines](https://thenationaltrust.gov.in/upload/uploadfiles/files/niramaya_eng.pdf)
- **S11:** [PIB: PMAY-G exclusion criteria, 3 December 2024](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2080091&reg=48&lang=2)
- **S12:** [PIB: PMAY-G backgrounder, September 2025](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/sep/doc2025924644801.pdf)
- **S13:** [PIB: National Social Assistance Programme, November 2025](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc2025117686801.pdf)
- **S14:** [myScheme: IGNDPS](https://www.myscheme.gov.in/schemes/igndps)
- **S15:** [PIB: Cabinet approval for age 70+, 11 September 2024](https://www.pib.gov.in/Pressreleaseshare.aspx?PRID=2053883&reg=48&lang=2)
- **S16:** [PIB: Ayushman Bharat note, 12 September 2024](https://www.pib.gov.in/PressNoteDetails.aspx?NoteId=152133&ModuleId=3&reg=3&lang=1)
- **S17:** [PIB: railway facilities, 3 December 2019](https://www.pib.gov.in/PressReleasePage.aspx?PRID=1594758&reg=48&lang=2)
- **S18:** [DEPwD: DDRS](https://depwd.gov.in/ddrs)
- **S19:** [National Action Plan for Skill Development, from October 2023](https://cdnbbsr.s3waas.gov.in/s3e58aea67b01fa747687f038dfde066f6/uploads/2023/12/202405091949987763.pdf)
- **S20:** [National Trust: schemes at a glance (older site)](https://thenationaltrust.gov.in/content/innerpage/our-schemes-at-a-glance.php)
- **S21:** [DEPwD: NDFDC](https://depwd.gov.in/en/national-handicapped-finance-and-development-corporation/)
