# Bocasura Research data

Data snapshot · 2027-01-01

The [catalogue](index.json) describes 318 charts. 43 include downloadable values (359 observations). The remaining entries point to the original sources for further reading. All numbers are aggregate findings. No member records or individual survey responses are included.

## Make a chart

Download [all observations as CSV](observations.csv) or choose a [single dataset](datasets/). Each JSON file includes the sample, method, limitations, source rights and a ready-to-use citation.

Try this prompt with an AI agent that has access to the files.

> Read index.json and open student-payments-per-date.json in datasets. Make a chart using the “Overview” view. Keep the original units and population, explain the main limitation and include the full citation below the chart. Describe any calculations you make.

## Read the files

1. Filter charts by topics, places, period or audience. Look up each reference ID in the sources object. Charts marked **metadata_only** have no downloadable values in this collection.
2. For **included** entries, resolve json or csv relative to index.json. The slug is the stable chart identifier. The source_key groups charts based on the same work. It does not establish independence between studies.
3. Keep the same snapshot throughout an analysis. Verify downloaded files against SHA256SUMS. For a reproducible reference, record the Git commit as well as the snapshot date.

| Field | Meaning |
| --- | --- |
| view | One breakdown, response scale or subset of the chart. Different views may describe the same people. |
| measure | The question or statistic being measured. |
| group, series | Row and column labels. A unique observation uses slug, view, group and series together. |
| value, unit | Numeric value as displayed. A 5 in % means 5 percent. USD millions uses millions of dollars. Read the measure before comparing scores. |
| sample_n | Sample size for a group when explicitly available. Blank in CSV and null in JSON mean unspecified. |
| sample, method, notes | Population, design and caveats. Multiple responses, rounding and selected categories can produce totals other than 100%. |
| period, snapshot | Study or reference period and date of the data edition respectively. Some studies report publication years. |
| source, changes, citation | Original credit, source location, licence, transformation and suggested attribution. CSV repeats the credit and terms on every row. |

CSV uses UTF-8 with a header row and comma separators. Import labels as text to preserve ranges. The bulk CSV contains the same values as the individual files. Avoid adding counts from overlapping views or studies.

## Cite a chart

Use the citation field and note any changes you made. For example,

> Bocasura Research. “How much did US students report receiving per date?” (2026-12-11). https://www.bocasura.com/research/student-payments-per-date/ Based on Grishma Patel, Mirella Torresan, Shirley Eng, Nicole Acero, Anna Chessky and Veronica Ades (2023), Undergraduate Students Sugar Dating in the US Demonstrate Increased Financial Need and a History of Several Adverse Childhood Experiences. https://doi.org/10.21203/rs.3.rs-3171711/v1 Sugar dating practices · p. 6. CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Bocasura selected, relabelled and reformatted the source figures.

Source URLs lead to the original works. See [reuse terms](LICENSE.md) before sharing.

## Datasets

- How often did students agree on formal terms? · [CSV](datasets/agreements-in-sugar-dating.csv) · [JSON](datasets/agreements-in-sugar-dating.json)
- How did confidence and romance fraud losses vary by age? · [CSV](datasets/confidence-romance-losses-age.csv) · [JSON](datasets/confidence-romance-losses-age.json)
- Where have researchers studied sugar dating? · [CSV](datasets/countries-in-sugar-dating-research.csv) · [JSON](datasets/countries-in-sugar-dating-research.json)
- How many students were still sugar dating? · [CSV](datasets/current-and-former-student-sugar-daters.csv) · [JSON](datasets/current-and-former-student-sugar-daters.json)
- Which age group saw the biggest rise in online dating in Denmark? · [CSV](datasets/danish-online-dating-age-growth.csv) · [JSON](datasets/danish-online-dating-age-growth.json)
- Did the gender gap in online dating narrow in Denmark? · [CSV](datasets/danish-online-dating-gender-gap.csv) · [JSON](datasets/danish-online-dating-gender-gap.json)
- Who used online dating in Denmark by household type? · [CSV](datasets/denmark-dating-apps-household-type.csv) · [JSON](datasets/denmark-dating-apps-household-type.json)
- What education did each group report? · [CSV](datasets/education-by-sugar-dating-role.csv) · [JSON](datasets/education-by-sugar-dating-role.json)
- How many Swedish sponsors worked for themselves? · [CSV](datasets/employment-of-swedish-sugar-daddies.csv) · [JSON](datasets/employment-of-swedish-sugar-daddies.json)
- Which European regions had the most similar attitudes? · [CSV](datasets/europe-sugar-dating-regional-similarity.csv) · [JSON](datasets/europe-sugar-dating-regional-similarity.json)
- Where did romance scammers first make contact? · [CSV](datasets/first-contact-romance-scams.csv) · [JSON](datasets/first-contact-romance-scams.json)
- The geography of sugar dating · [CSV](datasets/geography.csv) · [JSON](datasets/geography.json)
- What did students spend the money on? · [CSV](datasets/how-students-used-sugar-money.csv) · [JSON](datasets/how-students-used-sugar-money.json)
- Did married couples share their bank accounts? · [CSV](datasets/joint-bank-accounts-by-marriage-year.csv) · [JSON](datasets/joint-bank-accounts-by-marriage-year.json)
- How much of the evidence appeared in peer-reviewed journals? · [CSV](datasets/journal-articles-and-theses.csv) · [JSON](datasets/journal-articles-and-theses.json)
- Were arrangements temporary or long term? · [CSV](datasets/lasting-sugar-relationships.csv) · [JSON](datasets/lasting-sugar-relationships.json)
- How long did students spend sugar dating? · [CSV](datasets/length-of-student-arrangements.csv) · [JSON](datasets/length-of-student-arrangements.json)
- How often did arrangements involve money or gift cards? · [CSV](datasets/money-and-gift-cards.csv) · [JSON](datasets/money-and-gift-cards.json)
- How many confidence and romance fraud complaints came from people aged 60 or older? · [CSV](datasets/older-adults-confidence-romance-complaints.csv) · [JSON](datasets/older-adults-confidence-romance-complaints.json)
- When did research on sugar dating appear? · [CSV](datasets/publication-years-sugar-dating-research.csv) · [JSON](datasets/publication-years-sugar-dating-research.json)
- How many sugar daddies were single? · [CSV](datasets/relationship-status-of-sponsors.csv) · [JSON](datasets/relationship-status-of-sponsors.json)
- How quickly did reported romance scam losses grow? · [CSV](datasets/reported-romance-scam-losses.csv) · [JSON](datasets/reported-romance-scam-losses.json)
- Which payment methods saw the biggest romance scam losses? · [CSV](datasets/romance-scam-losses-by-payment.csv) · [JSON](datasets/romance-scam-losses-by-payment.json)
- How long did scams go unreported? · [CSV](datasets/romance-scam-reporting-time.csv) · [JSON](datasets/romance-scam-reporting-time.json)
- What stories did romance scammers tell? · [CSV](datasets/romance-scam-stories.csv) · [JSON](datasets/romance-scam-stories.json)
- Which social platforms appeared in romance scam reports? · [CSV](datasets/social-platforms-romance-scams.csv) · [JSON](datasets/social-platforms-romance-scams.json)
- How many students received money? · [CSV](datasets/student-compensation.csv) · [JSON](datasets/student-compensation.json)
- How much debt did students expect to graduate with? · [CSV](datasets/student-debt-and-sugar-dating.csv) · [JSON](datasets/student-debt-and-sugar-dating.json)
- How much did US students report receiving per date? · [CSV](datasets/student-payments-per-date.csv) · [JSON](datasets/student-payments-per-date.json)
- What sugar daddies said they gained · [CSV](datasets/sugar-daddies.csv) · [JSON](datasets/sugar-daddies.json)
- When did women discuss an allowance? · [CSV](datasets/sugar-dating-allowance-timing.csv) · [JSON](datasets/sugar-dating-allowance-timing.json)
- Where did people disagree most about sugar dating? · [CSV](datasets/sugar-dating-attitudes-within-regions.csv) · [JSON](datasets/sugar-dating-attitudes-within-regions.json)
- What did women share with a sugar partner? · [CSV](datasets/sugar-dating-personal-details.csv) · [JSON](datasets/sugar-dating-personal-details.json)
- Where did attitudes toward the two sugar dating roles differ most? · [CSV](datasets/sugar-dating-role-preference-gaps.csv) · [JSON](datasets/sugar-dating-role-preference-gaps.json)
- Which regions contributed the most survey responses? · [CSV](datasets/sugar-dating-study-regional-sample.csv) · [JSON](datasets/sugar-dating-study-regional-sample.json)
- When did the average hide the middle response? · [CSV](datasets/sugar-dating-willingness-mean-median.csv) · [JSON](datasets/sugar-dating-willingness-mean-median.json)
- Did students report sugar dating without sex? · [CSV](datasets/sugar-dating-without-sex.csv) · [JSON](datasets/sugar-dating-without-sex.json)
- What income bands did Swedish sponsors report? · [CSV](datasets/swedish-sugar-daddy-income.csv) · [JSON](datasets/swedish-sugar-daddy-income.json)
- What did recipients say they gained beyond money? · [CSV](datasets/swedish-sugar-dating-benefits.csv) · [JSON](datasets/swedish-sugar-dating-benefits.json)
- How many participants were born outside Sweden? · [CSV](datasets/swedish-sugar-dating-country-of-birth.csv) · [JSON](datasets/swedish-sugar-dating-country-of-birth.json)
- Did most respondents live in big cities? · [CSV](datasets/urban-rural-sugar-dating.csv) · [JSON](datasets/urban-rural-sugar-dating.json)
- Where did students meet sugar partners? · [CSV](datasets/where-students-met-sugar-partners.csv) · [JSON](datasets/where-students-met-sugar-partners.json)
- What expenses led students to sugar dating? · [CSV](datasets/why-students-sugar-date.csv) · [JSON](datasets/why-students-sugar-date.json)
