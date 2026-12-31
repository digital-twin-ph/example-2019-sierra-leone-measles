# Measles in Sierra Leone, 2019 to 2023: a semi-synthetic teaching file

A worked example for [Fieldwork](https://github.com/fieldwork-app/fieldwork): six workflows over the data (four in
its manual, plus the district-by-month heat map and laboratory specimen turnaround), a six-chapter Story Map with three
Explore stops, a six-figure Gallery, and an illustrative WHO-style Situation Report draft.

**This is not surveillance data, and no row is a person.** It is made from a measles line list that the Sierra Leone
Field Epidemiology Training Program (FETP) produced for training. Before anything was kept here it was de-identified
and made semi-synthetic by [scripts/make_semisynthetic.py](scripts/make_semisynthetic.py). The original is not in this
repository's files.

## What was done to it

| Step | Why |
| --- | --- |
| The four address columns are removed (places travelled to, and the addresses of contacts and of a pregnant contact) | They held street addresses and a name |
| Date of birth is removed, and age in months and days; age in years is kept | With sex and facility, an exact date of birth made 90% of rows unique |
| The travel and contact dates are removed, and "District where symptoms started" | Each date was filled for under twenty rows; the district was empty in every row |
| **Whole records are swapped**: age, sex, status, symptoms, lab result, doses, case definition and their dates move together to another record of the same residential district and month seen (widened to the quarter, year, country's month, then the whole file, until each group has two or more). No record keeps its own details where there is another to swap with | A row at a clinic and week carries another child's details |
| Each visit is moved by up to seven days either way, at random, with its other dates | "A measles case was seen at this clinic this week" is no longer true of whoever was there |
| Every date is the Monday that starts its week (ISO 8601) | Days are not needed for an epidemic curve by week |

The swaps and moves use a fixed seed, so the script gives the same file every time from the same original.

**Kept exactly:** the number of cases by residential district and by facility, and the totals of age, sex, lab results,
status and case definition over the whole file. **Approximate, by design:** counts by week. **Not true of any child:**
any one row's combination of details.

## How close it is to the original

![Weekly cases by date seen, original and semi-synthetic: the two lines track each other through a small rise in late 2021, a sharp wave in early 2022 and the largest wave in early 2023; the semi-synthetic peaks are lower and spread by about a week.](docs/epicurve-compare.svg)

| Comparison | Correlation | Cases in another period | Peak, original and semi-synthetic |
| --- | --- | --- | --- |
| Weekly, by date seen | 0.968 | 11.2% | 13 Feb 2023 (92); 6 Feb 2023 (81) |
| Weekly, four-week rolling mean | 0.996 | 4.4% | 6 Mar 2023 (80); 20 Feb 2023 (76) |
| Weekly, by onset | 0.956 | 12.5% | 30 Jan 2023 (75); 30 Jan 2023 (74) |
| Monthly | 0.983 | 6.5% | Mar 2023 (313); Feb 2023 (303) |
| District and month | 0.972 | 8.8% | Western Area Urban: Mar 2023 (138); Feb 2023 (120) |
| District, whole period | identical | 0% | |
| Facility and year | 1.000 | 0.9% | |
| Age band and year | 1.000 | 1.0% | |

The two waves keep their timing and size, and where cases were and who they were is kept. Weekly peaks are lower and
spread by about a week, which is the move doing its work: an exercise on the exact peak week or a weekly alert
threshold would answer differently from the original; one by onset or by month would not. The chart is drawn from
weekly counts only.

## The file

[data/measles-sierra-leone-semisynthetic.csv](data/measles-sierra-leone-semisynthetic.csv): 2,606 rows, 31 columns,
one per suspected measles case seen from January 2019 to December 2023, most of them in 2022 and 2023. The first,
**Case number** (SL-0001 to SL-2606), is added here, in an order drawn from its own seed, so two cases with the same
details can be told apart; it says nothing about where a record stood in the original. The rest are as the source's
export named them: an organisation unit (the facility, by name), residential district, age in years, sex,
dates of onset, being seen, specimen and result, symptoms, routine doses, lab result and whether the case met the
definition.

**What it says about itself, as found:** about 18% of rows have no residential district; most clinical fields are
empty for most rows (a lab result for 570 of 2,606); one age over 100 comes from a date of birth entered in 1904; one onset
falls before 2019, in 2017, and one after 2023: SL-1665's onset, 22 December 2025, is three years after it was seen, on 7
November 2022. Swapping and moving keep each record's dates at its own distances and move a visit by a week at most,
so a gap of three years came with the record; the original is not kept here to say more. Among the specimens, one is
dated 2012 and one 2018, and two results are released before their specimen was collected. These are kept as found,
to be named as data quality findings, not repaired.

**The districts, for rates and maps:**

- [data/districts-cod-ab.geojson](data/districts-cod-ab.geojson): Sierra Leone's 16 districts, as OCHA's Common
  Operational Dataset of administrative boundaries (COD-AB) publishes them, named in `adm2_name` and coded in
  `adm2_pcode`. OCHA writes Falaba as "Fabala". The names are as published, not corrected.
- [data/district-population.csv](data/district-population.csv): each district's people, by OCHA's name: WorldPop's
  modelled estimates for 2019 to 2023, summed over the district by
  [scripts/district_population.py](scripts/district_population.py), and the 2021 Mid-Term Population and Housing
  Census totals beside them for comparison. Across the country WorldPop's 2021 estimate is 5.8% above the census;
  by district, from 7.2% below (Western Area Urban) to 15.1% above (Koinadugu).

## Workflows

Open [fieldwork-project.json.gz](fieldwork-project.json.gz) in Fieldwork, or build it from an empty canvas by following
[manual.json](manual.json), which Fieldwork shows in its Manual tab. Each reads the line list from this repository at
a fixed commit. The manual covers the first four; the heat map and the laboratory's turnaround are not in it yet.
The turnaround is rebuilt from an empty canvas by Fieldwork's `tests/sierra-leone-time-to-event-from-scratch.browser.mjs`.

| Workflow | What it shows |
| --- | --- |
| How did the outbreak unfold, month by month? | Suspected cases by month of onset, 2019 to 2023: two waves, early 2022 and early 2023. Cases with no onset (389) or one outside the visits' span (2) are left out by Select rows, which says how many. By month, because five years of weeks is more than a chart here draws |
| Where were the cases seen? | The facility each case names, found in GRID3's register of Sierra Leone's health facilities (CC BY 4.0) by Find health facilities from a list. Facilities with fewer than ten cases are counted, not mapped; the rest are coloured by band, 10 to 49 or 50 or more. Seven names GRID3 holds under another type (MCHP or CHP where it writes CHP or CHC) are chosen in Find health facilities' Decisions, each the facility of that name in the case's district |
| Where were cases most frequent for the people living there? | Cases per 100,000 people by district, over Statistics Sierra Leone's 2021 Mid-Term Population and Housing Census, on OCHA's districts (WorldPop 2019–2023 estimates sit beside the census in `data/district-population.csv` for comparison). The line list writes "Bo District" and OCHA "Bo", and Falaba is "Fabala": Relate drops the word District and allows for spelling, and shows each match before it is applied. Cases with no residential district (464; 17.8%) are left out of the rates, and Relate says how many |
| Who were the cases? | Cases by sex, and by age band and sex in one panel per sex: 0 (under one year), 1 to 4, 5 to 9, 10 to 14, 15 and over, as Apply ruleset bands the age in whole years. By sex: 1,310 male, 1,291 female, 5 not recorded. By band: 546, 1,329, 458, 102 and 164; the 7 cases with no age get no band, and are shown as such |
| Which districts had cases, and when? | Suspected cases by residential district and month of onset, 2019 to 2023, as a heat map: one row per district, one column per month, darker where there were more. Cases with no residential district are a row of their own, "Residential District blank". Cases with no onset, or one outside 2019 to 2023, are left out by Select rows, which says how many |
| How long did a specimen wait for its result, and did it change by year? | Days from the specimen's collection to its result's release, for the 750 specimens collected in 2019 to 2023 (Select rows leaves out one dated 2012, one 2018 and one 2024). A result of Positive, Negative or Indeterminate is the event. The 239 specimens with no release date are followed to 8 April 2024, the file's last release, and censored there, so the third that never had a result stays in view: dropping them would make turnaround look about twice as fast. Time to event leaves out 4, and names them: 2 with a result and no release date, 2 released before they were collected. One Kaplan–Meier curve per year collected (Apply ruleset's year of a date), with the log-rank test. Median 21 days in 2019, 7 days in 2020 to 2022, 28 days in 2023, the second wave; chi-square 16.74 on 4 degrees of freedom, p = 0.002. Every date is the Monday of its week, so each interval is a whole number of weeks and may be up to 6 days off; the medians are weeks for that reason. Checked against lifelines on the same 746 specimens: counts, person-days, medians, the risks by days 7, 14 and 28 and the test agree; the intervals were not compared |

**Writing towards & draft outputs:** `fieldwork-project.json.gz` targets `sitrep-who` (*Situation report, WHO style*),
`gallery`, and `story-map`: all six workflows' visual outputs appear in the Gallery and as a six-chapter Story Map
(`2019-01-01` to `2023-12-31`, and to `2024-04-08` for specimen turnaround) alongside three Explore stops with bundled
diagrams (*One teaching line list, six surveillance questions*, *Lab turnaround slowed fourfold in the 2023 wave*, and
*What this semi-synthetic file does not say*), fourteen authored notes with structured references, and complete draft
copy across every WHO SitRep and Story Map slot. All prose is marked **Draft for practitioner review** and explicitly
notes that the line list is semi-synthetic and for teaching only.

**Not yet:** the case classification by WHO's definition, which waits on the FETP's data dictionary for one column.

## Use

For teaching: an epidemic curve, cases by district, the share meeting the case definition and with a lab result, and
whether facility names can be matched to an open facility list. Maps should show counts by district, or by facility
only where a count is large enough not to point at one child: **ten cases or more**, the practitioner's rule for this
file (2026-11-15), which the facility map follows.

## Source, terms and credit

**Original data:** a measles line list produced by the Sierra Leone Field Epidemiology Training Program (FETP).

**Terms:** used with the Sierra Leone FETP's agreement for the development of distributable training materials. **This
data set has been modified for use on a public teaching repository**: de-identified and made semi-synthetic, as
described above. Its use is for teaching and training; no row is a person and the file is not surveillance data.

**Credit.** This is a derived data set with two contributions:

| Contribution | By |
| --- | --- |
| The original line list | Sierra Leone Field Epidemiology Training Program |
| De-identification, and making it semi-synthetic (`scripts/make_semisynthetic.py`) | The Fieldwork project, [digital-twin-ph](https://github.com/digital-twin-ph) |

Cite both, as [CITATION.cff](CITATION.cff) lists them.

**The district files:**

| Data | Source | Terms |
| --- | --- | --- |
| District boundaries and names | OCHA, Sierra Leone Subnational Administrative Boundaries (COD-AB, `cod-ab-sle`), on the Humanitarian Data Exchange | CC BY-IGO |
| Population estimates, 2019 to 2023 | WorldPop, Global2 R2025A v1, constrained, 100 m population counts, [doi:10.5258/SOTON/WP00839](https://doi.org/10.5258/SOTON/WP00839). WorldPop calls R2025A an alpha version | CC BY 4.0 |
| 2021 census totals | Source: STATISTICS SIERRA LEONE. 2021 Mid-Term Population and Housing Census, final results tables by district | Statistics Sierra Leone's open terms, with this attribution |
