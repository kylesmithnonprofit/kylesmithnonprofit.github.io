---
title: "Tracing Private Foundation Grants to Their Recipients"
date: 2026-11-29
permalink: /notes/tracing-foundation-grants/
excerpt: "BY FAR the decision that most perplexes me in how Form 990 and 990-PF are written is not requiring the recipient’s EIN for grants."
tags:
  - private foundations
  - Form 990
  - data
---

In my dissertation, I wanted to split the traditional donations measure we use in the literature (often called direct donations – Part VIII Line 1f) into donation revenue from private foundations and individual donors. Unfortunately, this is not a very simple task. Soapbox time!

*BY FAR* the decision that most perplexes me in how Form 990 and 990-PF are written is not requiring the recipient’s EIN for grants. Here is an example 990-PF Part XIV:

<figure class="note-screenshot">
  <a href="{{ site.baseurl }}/images/notes/tracing-foundation-grants/990-pf-part-xiv.png"><img src="{{ site.baseurl }}/images/notes/tracing-foundation-grants/990-pf-part-xiv.png" alt="Form 990-PF (2024) Part XIV grants list: each grant shows only the recipient's name and address, foundation status, purpose, and amount, with no EIN column" width="942" height="319" loading="lazy"></a>
</figure>

All we get is the name and address of the recipient! Pairing these grant disclosures to the organization using names and addresses is messy and inexact – many organizations share names, and foundations will sometimes use acronyms (e.g., YMCA). This was a big pain in my dissertation. Here is the sample selection table from the current version, where I trace private foundation grants to recipients:

<p class="note-table-title"><strong>Table 1</strong><br><strong>Sample Selection</strong><br><strong>Panel A: Private Foundation Grants Data</strong></p>

|  | Grants | Grant $ (Millions) |
|:--|--:|--:|
| NCCS 990-PF E-File Grants Paid (Part XV/XIV) | 16,899,811 | 854,678 |
| &emsp;Dropped for AmazonSmile Foundation | (1,410,808) | (390) |
| &emsp;Dropped for superseded (amended) return | (307,600) | (18,541) |
| &emsp;Dropped for same grantee-grantor-year | (1,256,501) | – |
| &emsp;Dropped for known non-501(c)(3) recipient | (2,266,492) | (120,051) |
| &emsp;Dropped for name matching more than one EIN | (486,801) | (32,882) |
| &emsp;Dropped for no name match | (3,675,338) | (297,221) |
| **Total Private Foundation Grants to Nonprofits** | **7,496,271** | **385,594** |
{: .note-table}

<p class="note-table-note"><em>Note: Tax years 2009–2024. Grant $ are in millions of dollars. Combining same grantee-grantor-year rows sums their amounts, so that step drops no dollars.</em></p>

Now, this table has some stuff not very relevant to this note (AmazonSmile makes many tiny donations from customers, so they are removed from my study’s sample). Of 16.9 million grants, ~3.67 million I am unable to match to a recipient. For ~486k grants, the name matches more than one organization, so I need to throw them out of the sample. In total, around 4.1 million grants are unable to be reliably traced (comprising 46% of the remaining grant dollars) and thus must be thrown out. That’s after removing known non-501(c)(3) recipients (mostly individuals – identified as the recipient is just a name). While surely some of these 4 million grants are not going to 501(c)(3) organizations, a considerable number of valid grants are lost from my sample.

Foundations report the recipient’s name and address, but not the EIN. They spend a whole box on just conflicts of interest for individual recipients! The EIN of recipients is readily available and easy to disclose, and foundations generally confirm a grantee’s charity status before paying it anyway. Disclosing the EIN would allow for efficiently and effectively tracking grant money from foundations to nonprofit organizations, useful for research as well as descriptive studies on grantmaking activity. Adding insult to injury, Form 990 Schedule I (where Form 990 filers report grants and other assistance to other organizations) does require the recipient’s EIN for any recipient that received more than $5,000, so I can see no reason why the 990-PF can’t require the same.

<figure class="note-screenshot">
  <a href="{{ site.baseurl }}/images/notes/tracing-foundation-grants/schedule-i-part-ii.png"><img src="{{ site.baseurl }}/images/notes/tracing-foundation-grants/schedule-i-part-ii.png" alt="Form 990 Schedule I (Rev. December 2024) Part II, where column (b) asks for the EIN of each organization that received more than $5,000" width="1329" height="393" loading="lazy"></a>
</figure>

To be fair, much of the suffering I went through as a Ph.D. student working on this (fuzzy matching, edge cases, figuring out how many damn YMCAs there are in this country [~800], hand-checking matches, etc.) can now be completed with Claude pretty reasonably. But an LLM can only take you so far – a grant with a name and address that does not match the BMF or matches several organizations cannot be traced. The EIN is still the only exact key.

IRS, please add EIN as an additional column in Part XIV.

## If you are going to trace these grants, here are some recommendations for you (and your LLM of choice)

*Know your coverage.* Structured grant lists exist only for e-filed returns, and e-filing the 990-PF became mandatory for tax years ending July 31, 2020 and later, so earlier years are incomplete. The grants schedule is Part XV through tax year 2020 and Part XIV from 2021 on; in the XML it sits under SupplementaryInformationGrp/<wbr>GrantOrContributionPdDurYrGrp.

*Clean before you match.* Keep only the latest return for each foundation-year and use grants paid during the year rather than grants approved for future payment.

*Use the columns you do get.* The foundation-status column isn’t standardized, but together with recipients listed only by a person’s name, it flags many grants to individuals and non-charities before you try to match them.

*Match on name and place.* Build your candidate list from the IRS Exempt Organizations Business Master File, including older extracts, since recipients rename, merge, and dissolve. Standardize names (case, punctuation, “Inc.,” “The,” “&” versus “and”), then require agreement on state and ZIP code or city. Location is what separates the many local YMCAs, Boys & Girls Clubs, and Habitat for Humanity affiliates that share a name.

*Fuzzy match, then validate.* Within the same state or ZIP code, string-similarity tools (stringdist or fastLink in R; rapidfuzz or Splink in Python) recover misspellings and abbreviations, and an LLM can help adjudicate the hardest cases among the top few candidates. Hand-check a random sample of matches to set your thresholds and report a false-match rate.

*Report what you lose, in dollars as well as counts.* Unmatched grants aren’t random. In Table 1, the ambiguous and unmatched grants make up about 36% of the grants left after cleaning but 46% of the dollars, so they skew larger than the grants that matched. Compare matched and unmatched grants on size, funder, and recipient state before drawing conclusions.
