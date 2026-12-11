# Jim Wallace's CV

LaTeX CV in the University of Waterloo Faculty of Health format. The repo has two halves:

- **The template** (`template/`): the Faculty of Health format and the APR highlighting
  (`uwhealthcv.sty`, `aprcv.sty`, the formatting and page-break files, the ACM biblatex style,
  badge images) plus a fictional example CV. No personal data. It is a copy of a release of
  its own repository, github.com/JimWallace/waterloo-health-cv-template (`cv.toml`
  [template] names the release). **Never edit `template/` here.** Format changes and
  features go to the template repository (its `CLAUDE.md` says how; attach it with push
  access), get released as a tag, and come back here with
  `sh scripts/update_template.sh <tag>` or the weekly "Template update" workflow's PR. Its
  `README.md` documents the interface `main.tex` relies on.
- **My CV** (everything else): content and my settings. `latexmkrc` puts `template/` on TeX's
  search path, so `main.tex` just says `\usepackage{uwhealthcv}`.

One source, two PDFs (and a review copy):

- `main.tex` compiles to the plain Faculty of Health CV.
- `apr.tex` compiles `main.tex` with the `apr` option: adds the "A Note on…" sections and colours
  review-period items (see the header of `template/aprcv.sty`). Never put content in `apr.tex`.
- `scholar.bib` holds publications, talks and software. `main.tex` decides which heading each
  entry prints under with `\addtocategory{<category>}{key, key, …}` near the top.
- `grants.bib` holds grants (`@grant`), `supervision.bib` my students (`@supervision`) and
  `awards.bib` the ACADEMIC AWARDS AND DISTINCTIONS list (`@award`) and
  `service.bib` the SERVICE lists and `activities.bib` the SCHOLARLY AND PROFESSIONAL
  ACTIVITIES lists (both `@service`) and `courses.bib` the COURSES TAUGHT table (`@course`)
  and `committees.bib` the thesis committees I sit on (`@committee`).
  The fields are described in `template/uwhealthcv.dbx`. They print sorted, and the APR
  colours come from their dates, so there are no years to keep in step by hand.
- `gaps.tex` compiles the APR version as a review copy for me only: missing data is marked
  in orange (the template's `gaps` mode; a colour no APR highlight uses) so I can fill it in
  before the CV goes out. CI builds it as `Wallace-CV-gaps.pdf` (PR artifact and
  `cv-preview`, never `cv-latest`) and lists the gaps in the job summary. Never submit it,
  and never put content in `gaps.tex`.
- `cover-letter.tex` is the APR's executive summary as a letter on SPHS letterhead, which I
  sign and put on top of the APR packet (Jim, 2026-11-24: a standard part of every APR). It
  is a separate document (letter class, `letterhead/format.tex` and the two letterhead PDFs,
  from github.com/JimWallace/UWaterloo-Letterhead), not part of the CV; CI builds it as
  `Wallace-APR-cover-letter.pdf` (PR artifact and `cv-preview`). Its text is rewritten each
  review cycle; counts that grow with the record use `\cvnumber`.
- **The letters' text lives in `letters/`** (`cover.tex`, `process.tex`, `salary-anomaly.tex`),
  written in the `aprletter` environment (`letters/aprletter.tex`). The standalone
  `cover-letter.tex`, `external-input-letter.tex` and `salary-anomaly-letter.tex` only wrap
  them; edit the text in `letters/`. The APR version (`apr.tex`) includes the cover letter
  before the CV, on the same letterhead (300 dpi images in `letterhead/*.png`, so the CV
  stays PDF/A), and after the CV the supporting documents as raw PDFs from `appendix/`
  (`nfrf-letter.pdf`, `cross-appointment-form.pdf`, then `blandford2018-seven-lessons.pdf`, an open-access CC BY reading), so `apr.pdf` is the
  whole packet. The process letter is not part of the packet (Jim, 2026-11-25). The salary
  letter is not part of the APR. Letters use plain `itemize`/`enumerate`, not the CV markup.
- `external-input-letter.tex` is a second signed letter on the same letterhead, to the
  Director and the APR Committee, setting out process issues in SPHS reviews (committee size,
  expert opinion, ratings against the descriptors, feedback, disagreements, salary anomalies), each with the
  rule it rests on and a proposal, asking the Committee to discuss them, and asking for
  expert opinion on my file (Jim, 2026-11-24). It documents process, not people: it names no one and quotes only
  public instruments (the Addendum, the MoA, the School Constitution). CI builds it as
  `Wallace-APR-external-input-letter.pdf`.
- `salary-anomaly-letter.tex` is a third letter on the same letterhead, to the Dean, asking
  that I be considered for an anomaly adjustment (MoA 13.3.3(d)); the Director referred my
  case to the Dean (Jim, 2026-11-24). Its figures come from my own analysis of the public
  salary disclosures (8 October 2026), as that report states them. CI does not build it
  (Jim, 2026-11-25); compile it locally when it is needed.
- `apr-formatting.tex` holds my settings for the APR version (highlight strength and style).
- My trainees are everyone in `supervision.bib` plus `data/trainees.yaml`, which adds the other
  trainees (undergraduates, RAs) and extra spellings. The checker flags a supervised student
  whose name is spelled differently in the two.
- `2pages.tex` / `8pages.tex` are older NSERC-format variants; leave them alone unless asked.

The repo is mirrored to Overleaf (see `.github/workflows/overleaf-sync.yml`). GitHub `main` is
the source of truth; never force-push `main`.

## Hard rules

1. **Never invent or "fill in" bibliographic facts.** Every author list, title, venue, year,
   pages and DOI must come from a record you retrieved this run (DOI landing page, Crossref,
   DBLP, OpenAlex, ACM DL, publisher page) or from something I wrote in an issue. If a fact
   can't be confirmed, leave it out and say so in the PR.
2. **Never delete or rewrite existing CV content** (entries, table rows, narrative) unless the
   task is explicitly to correct it and the correction is supported by a retrieved record or
   by me. Corrections to existing entries always go in their own commit.
3. **Do not edit the narrative sections** ("A Note on …", inside `\ifAPR … \fi`) in automated
   runs. Suggest changes in the PR description instead.
4. **Trainee marks are my call.** Add `*` only for my trainees (`supervision.bib` or
   `data/trainees.yaml`). Never add a person to either file yourself; ask in the PR ("Is X your trainee?") and label it
   `needs-review`.
5. Keep diffs minimal: no reformatting, re-sorting or whitespace churn in files you touch.

## Conventions

**Canadian English everywhere** (Jim, 2026-11-25) in everything I write: narratives,
letters, notes, award, service and activity titles. That means -our and -re (honour,
behaviour, centre), defence, licence (noun), practise (verb), doubled l (modelling,
labelled, travelled), enrolment, and -ize / -yze (recognize, analyze), as Canadian Oxford
and Canadian Press have it. Titles of published works, theses, journals, conferences and
grants, and text quoted from a document, keep their owners' spelling. `check_cv.py` warns
W-spelling on an American spelling in main.tex, letters/, data/impact.tex and the fields I
write (notes; award, service and activity titles and roles; students' positions); it skips
comments, URLs, `\emph{…}` titles and ``quotations''. A name that keeps its own spelling in
prose goes in its `SPELLING_ALLOW` list (my call). It can't tell practice from practise or
licence from license, so those stay with the reviewers.

**Bib entries** (`scholar.bib`)
- Key: `familyYYYYfirstword` in lower case, e.g. `wong2026ipvprevention`. Keys must be unique:
  `python3 scripts/check_cv.py` fails on duplicates (biber silently drops the second copy).
- My name is always `\textbf{James R. Wallace}`.
- Trainee: `*` straight after the family name — `Wong*, Veen` or `Veen Wong*`. Not on the given
  name (`Homaeian, L.*` loses the mark under `giveninits`).
- Presenter of a talk or paper: `{\dag}` after the name (after `*` if both): `Gauthier*{\dag}, Robert P`.
- A paper or talk that won an award: `icon = {award}` (the rosette in the margin; in the APR
  version it is filled pink when the entry is in the review period), the award in bold in
  `note`, e.g. `note = {\textbf{Best Paper Honourable Mention Award}}`, and an `@award` in
  `awards.bib` with `work = {<that key>}`. The checker fails if either half is missing. If a
  trainee won it, add the award's key to `apralsoteaching` too.
- Each field once per entry (`check_cv.py` fails on a repeat, E-dupfield: biber prints only one
  copy), and no `url` that is just the DOI's doi.org link (W-doiurl: the DOI would print twice).
- One work, one publication entry: `check_cv.py` warns (W-sametitle) when two entries with the
  same title both print as publications (journal, conference, abstracts, technical reports,
  other, patent). A talk or software release of a paper is fine. Separate works that share a
  title go in `data/same-title.yaml`; only I add groups there.
- Include `doi` whenever one exists; ACM entries use `@inproceedings` (conference proceedings)
  or `@article` (PACM / journals) as the ACM DL export does.
- Accepted-but-unpublished work: add `note = {In press}` (the Faculty of Health format's term) and no DOI; the weekly run backfills
  the DOI when it appears.
- Refereed work that has no DOI at all (a poster or abstract with no archival proceedings):
  `nodoi = {<reason>}`. It does not print; it tells `check_cv.py` not to ask for a DOI. Only I
  decide that a work has none.

**Entry detail** (Jim, 2026-11-22). Each entry carries the one or two facts a reader needs
to judge it, and every entry of a kind carries the same ones, so a missing fact never reads
as a weakness. The facts answer "so what?": how selective, how large, Jim's role, what came
of it. Not effort (hours, process), and nothing that changes no judgment; the CV is long
enough. Each fact comes from a source the PR names (a record, a public page, Jim, his
email), as the source states it ("about 230"); never estimate.
- Papers: DOI, pages, and the acceptance rate for the paper's track or the JIF (below). A
  paper award is the award alone (the rosette and its bold `note`), with no tier: "Top x%"
  is reserved for the SciVal citation figures (Jim, 2026-11-24).
- Workshops and meetups Jim co-organizes: the acceptance rate and how many took part
  (`111 participants in person and 75 online`).
- Chairing a conference or track (a chair or convener `role`, level `organizing`): the
  attendance (`About 230 attendees in person.`); general, program, papers and technical
  program chairs also the submissions (`Almost 300 submissions, from which 52 full papers
  were accepted.`). Once the event has happened.
- Editorial and associate-chair roles: the load (`12 submissions`).
- Grants, students, committees and courses: the fields their conventions below name.
`scripts/gaps.py` checks these (rules in its header) for the review period, and the review
copy (`gaps.tex`) marks what is missing in orange; the weekly run fills what a source
states and asks Jim for the rest (`automation/weekly-update.md`, step k). A fact that can't
be had goes in `data/gaps.yaml` (Jim only). Review-period entries and the strongest work
come first.

**Software stats** (`data/software.yaml`, both PDFs): software the lab started gets a line
under its entry ("Developed …: N releases, N commits, N lines of code and N lines of
tests"), generated by `python3 scripts/software_stats.py` into `data/software-stats.tex`
(`\setentrydetail`, from the template). Never edit it by hand. Forks are left out (most of their history is someone else's); Curio and PASS
(git.uwaterloo.ca, login required) are not measured yet. Adding a repository is my call.

**Citation impact** (`data/citation-impact.yaml`, both PDFs): papers in the top 10% of
field-weighted citations (SciVal's "Field-Weighted Outputs in Top Citation Percentiles"),
published before the export's year (as in "A Note on Research Contributions"), get a line
under the entry ("**Top 3% most cited in its field** (field-weighted citation impact 5.93;
SciVal, November 2026)") and a "Top 3%" tag in the margin beside it (`\setentrytag`, from
the template: under the APR dots when there are any, else level with the label). `python3 scripts/citation_impact.py <SciVal export.csv>` imports a
new export (matched to `scholar.bib` by DOI, else title and year) and writes `data/citation-impact.tex`; never edit
either file by hand, and don't commit the raw export. It is a citation metric, not an award: no
`icon`, no `awards.bib` entry, no extra APR colour. Only I supply exports or change the threshold.

**Generated text and counts** (`python3 scripts/generate.py`; design in
`docs/generated-content.md`). Run it after every edit and commit what it rewrites with the
change; `check_cv.py` warns W-generated until you do. Never edit its output by hand:
- `data/venue-profile.tex` (both PDFs): the line under the Google Scholar figures on how
  many journal articles are in health, HCI and multidisciplinary journals, naming the health
  and multidisciplinary ones (the APR adds the review period), so a health reader need not
  work out which venues are health research. From the `journal` category and
  `data/venues.yaml`, which also tags the proceedings series of `conference` and
  `abstracts` (for the counts only; the printed line is journals).
- `data/funders.tex` (APR): the sentence after the bold lead-in on health research
  agencies in the funding note, from the funded grants in `grants.bib` whose agency
  `data/funders.yaml` tags `health`.
- `data/cv-numbers.tex`: the counts the narratives quote, printed with `\cvnumber{name}`
  (`python3 scripts/cv_numbers.py --list` names them): review-period output and how much
  trainees led, the SciVal totals, venue and funder counts. `check_cv.py` fails on an
  undefined name and warns (W-numbers) when a narrative hard-codes one of these counts. A
  count worth a name is one that changes as the record grows; fixed facts (an acceptance
  rate, a grant's amount) and figures the repo doesn't hold (SciVal topic totals) stay typed.
- `data/citation-impact.tex`, from `data/citation-impact.yaml` (below).
- `data/gaps.tex`: what each entry is missing (`scripts/gaps.py` has the rules: DOI, pages,
  acceptance rate or JIF, in-press details; students' program, start year, thesis title,
  position; defended committees' titles; courses' enrolment and SCP), printed only in the
  review copy (`gaps.tex`, above). A gap I accept as unfillable goes in `data/gaps.yaml`; only I add lines.
A venue or agency missing from `data/venues.yaml` or `data/funders.yaml` stops its generator
(W-venues, W-funders): add it with its `field` or `sector` and a `source`, from the evidence
`automation/weekly-update.md` step f3 sets out, in the same commit as the entry that needs it;
ask in the PR when the evidence is not enough. A funder's sector is who funds the work, not
its topic. Changing an existing tag is a correction. Not generated: the software stats
(`scripts/software_stats.py`, network) and a new SciVal import (Jim's export).

**Deployment impact** (`data/impact.tex`, both PDFs): work used beyond its paper (a game
in a touring exhibition, a classroom resource) gets a line under its entry, written by hand with
a `% Source:` comment naming a public page from the organization that deployed it, an issue I
wrote, or my email. Never a reach figure (players, downloads, schools) without a source that
states it. The weekly job searches the `% Search:` names (`automation/weekly-update.md`, 2i)
and looks for new works to track (2j); it adds a new one only in a `needs-review` PR, because
which works are tracked is my call. `check_cv.py` fails on a key with no bib entry or one that
another detail file already covers.

**Google Scholar figures** (the line at the top of PUBLICATIONS, both PDFs; the APR adds a
sentence on reading them in HCI): from Jim's own profile (a screenshot or his message), with
the date. Google Scholar can't be queried automatically, so only Jim supplies them; when the
date is more than a year old, or an APR is due, ask him for new figures in the PR.

**Acceptance rates and impact factors** (in the entry's `note`, after any text already there,
joined with ". ")
- What prints (Jim, 2026-11-25): Journal Impact Factors never print, and an acceptance
  rate prints only when it is under 30%. Record every figure in `note` as below anyway: a
  source map in `main.tex` drops the rest from the printed entry, and `scripts/gaps.py`
  reads the record.
- Conference papers and PACM articles (CSCW, CHI PLAY, GROUP, ISS):
  `Acceptance rate: 25.6\% (64/250)`. Give the counts when the source states them, otherwise
  just the percentage. Use the rate for the paper's own track (full papers, notes, Late-Breaking
  Work, Provocations & WiP…), never the main-track rate for another track.
- Journal articles: `Journal Impact Factor (2025): 4.4`, the latest JCR year. A journal that
  publishes a journal-wide acceptance rate (PLOS ONE) may have both.
- Sources, best first: the decision letter or program chairs' email; the proceedings front
  matter or issue editorial; the conference or publisher site (JMIR, Springer, Elsevier, ACM
  journal pages for JIFs); then my own CVs. Third-party compilations and JIF aggregator sites
  only when nothing better exists and two of them agree; say so in the PR.
- Extended abstracts, posters, demos, workshop papers and companion items usually have no
  rate: record that in `data/metrics.yaml` (`none`) instead of borrowing a rate. When a rate
  or JIF probably exists but can't be found, record it there as `unresolved` with the date.
  `python3 scripts/missing_metrics.py` lists entries with neither (reporting only, not CI).

**Which heading** (`\addtocategory` in `main.tex`; each printed entry in exactly one of these)
- `journal`: journal articles, including Proceedings of the ACM (PACM HCI, CSCW, CHI PLAY,
  GROUP, ISS) and JMIR etc.
- `conference`: full and short papers (notes included) in a conference's main proceedings
  (CHI, DIS, GI, UIST, ISS, workshop papers published as full papers). Prints as "Refereed
  Conference Proceedings (Full and Short Papers)", prefix C.
- `abstracts`: refereed work in extended abstracts, companion or adjunct proceedings, and
  anything the venue calls a poster, demo, late-breaking work, work in progress,
  interactivity, workshop proposal or meetup (CHI EA, DIS Companion, CSCW Companion, UbiComp
  Adjunct, an ISS demo). Prints as "Refereed Conference Proceedings (Extended Abstracts,
  Posters, Demos and Workshops)", prefix A. Peers' CVs keep abstracts apart from papers, and
  so does this one (Jim, 2026-11-22). When a record could be either, ask in the PR.
- `presentations`: self-initiated talks/posters without archival proceedings. `invited`: invited talks.
  My students' MMath and PhD seminars go here too (Jim, 2026-11-25), under the name the
  School announces them by (CS: "Master's Thesis Presentation", "PhD Seminar"):
  `@inproceedings`, `author` = the student (`*{\dag}`) and me, `title` as announced,
  `booktitle = {Master's Thesis Presentation, David R. Cheriton School of Computer
  Science}`, `address`, `month`, `year`, `nodoi = {Departmental seminar}`, and a
  `% Source:` line with the event page (like `sharma2025details`); in the review period,
  key in `apralsoteaching`. Only once it has happened; the weekly job finds them
  (`automation/weekly-update.md` step 2c). Seminars where I am only the reader or a
  committee member are not my presentations.
- `technicalreports`, `other`, `patent`, `software` as named.
- `unprinted`: entries I keep in `scholar.bib` but do not print. Listing a key here records
  that decision, so `check_cv.py` stops warning that it does not appear. Only I add keys.

**APR colours** (`main.tex`, block after the categories; rules in `template/aprcv.sty`)
- Bib entries in the review period (`\setreviewperiod`) are research-green automatically.
  `aprinclude` treats an entry as in the period (e.g. a 2027 paper accepted during it);
  `aprnone` turns highlighting off for one entry. Only I add keys to either.
- If any author is my trainee (`*`) or a trainee presented (`\dag`), also add the key to
  `apralsoteaching`, unless I've listed it in `aprnoteaching` (counted in the period but not as
  teaching, e.g. old trainee work; read only by `check_cv.py`). Only I add keys there.
- Grants are highlighted when their `date` range overlaps the period; students when they are
  `status = {In progress}` or their `date` is in the period. Nothing to add by hand.
- Awards are highlighted when their year is in the period. Other non-bib items use `\hlteaching[years]{…}`, `\hlresearch`, `\hlservice`, `\hlaward`.
  Always give `[years]`.

**Where non-publication items go**
- Reviewing, PCs, editorial roles, organizing → a `@service` entry in `activities.bib` with `level`
  editorial, panel, grantreferee, journal, organizing, programcommittee or referee (the SCHOLARLY
  AND PROFESSIONAL ACTIVITIES lists). `editorial`: editor, associate editor, guest editor or
  editorial board ("Editorial Responsibilities", listed first). `panel`: a seat on a review
  panel or committee (NFRF, an NSERC evaluation group, a CIHR committee) or an expert,
  advisory or Delphi panel ("Review Panels and Expert Committees"); ad hoc reviewing stays
  grantreferee, journal or referee. A load goes in the entry's `note` ("12 submissions";
  "38 reviews in 2025--26"). A chair role that is also scholarship stays in `service.bib` with
  `level = {discipline, organizing}`, so it prints in both sections. Only the ACM membership
  line of that section is still hand-written in `main.tex`.
- Awards → an `@award` in `awards.bib` (`title` as it should print, `date` = the year,
  `count` for "3 ×" lines, and `level`, which picks the list it prints in). Order within a
  year follows the file. Levels (`\printawards[level]` in `main.tex`; `check_cv.py` fails on
  an award with no printed level):
  `research` (awards for Jim's work, paper awards included), `teaching` (teaching and
  supervision awards, and nominations for them), `recognition` (review and service
  recognitions), `trainee` (an award a student won for work Jim supervised; prints under
  GRADUATE STUDENT SUPERVISION → Trainee Awards, key also in `apralsoteaching`). A
  nomination is listed once it has been submitted, as "(nominee)" or "(nominated by …)" in
  the title, and only with Jim's confirmation. A student's scholarship (CGS, OGS, Vanier) is
  not an `@award`: it goes in that student's `@supervision` `note` ("Held an NSERC Canada
  Graduate Scholarship, 2025--2026").
- Service → a `@service` entry in `service.bib`: `title` as it prints, `level` (one of the
  `\printservice{…}` lists in `main.tex`: school, faculty, university, discipline) and
  `date = {2023/2025}` for the years served (`2021/` for an ongoing role: "2021 -- Present",
  sorted first). A `level` may name several lists, comma-separated. Optional `years` prints instead of the range
  ("2017, 2019 -- 2021"); optional `role` prints after the years ("General Chair"). The lists
  sort newest first and are highlighted from the dates; a leadership role that is also
  scholarship goes in `apralsoresearch`.
- Grants → a `@grant` entry in `grants.bib`, which is also **the record of every grant
  application I make, funded or not: the ground truth for my reporting** (Jim, 2026-11-22;
  declines are recorded in full, in public, by his decision). List investigators in the order
  given, with `\me` for me and `role` for my role; `amount` is digits only (awarded if funded,
  requested otherwise); `date = {2026/2028}` is the tenure (awarded, or applied for). Every
  application from 2025 on has `submitted` (when it went in: YYYY, YYYY-MM or YYYY-MM-DD), and
  once decided, `decided`. Order in the file doesn't matter; applications sit at its end.
  - Awaiting a decision: `status = {Submitted}`, with whatever is known so far; it prints
    under "Submitted" (`\printgrants[Submitted]`), with blank cells for the details still to
    come (Jim, 2026-11-22). If it went in during the review period,
    its key goes in `aprinclude`. The SPHS guidelines allow listing a grant "in submission"
    one year and as funded the next.
  - Funded: drop `status`, set the awarded amount and tenure from the notice of award, add
    `decided`.
  - Not funded: `status = {Rejected}` (or `{Withdrawn}`) and `decided`. These never print.
  Each pending application also has an open issue labelled `grant-application` where Jim
  gives the details; close it when the decision is recorded. `python3 scripts/grant_report.py`
  reports on the record (`--period 2025 2026` for an APR, `--missing` for details still to
  collect); `check_cv.py` checks statuses and dates. A change to an existing grant
  (extension, top-up, new end date) is a correction: its own commit, from the agency's letter.
- Supervision → a `@supervision` entry in `supervision.bib`: `author = {Family, Given}`,
  `degree` (one of the `\printsupervision{…}` lists in `main.tex`), and `status = {In progress}`
  until they finish, then `date`, `title` and, when I know it, `position`. `program` is
  the student's graduate program (Computer Science), printed after the name. `started` is
  the year they began (printed "2019 -- 2022" or "In progress (since 2023)"), from Jim or an
  official record only. Scholarships the student held go in `note` (see Awards). External
  examining stays as lines in `main.tex`.
- Mentoring outside formal supervision (an early-career workshop, a mentoring program) → a
  `@service` record with `mentorship` among its levels; it prints under GRADUATE STUDENT
  SUPERVISION → Other Mentorship (and in its other lists).
- Kinds that have no list yet (media and external reviews have one now). The first time one arrives, add its heading to `main.tex` where
  given here (with `\keepwithnext`), in the same commit, and say so in the PR:
  - Session chair, moderator, panelist, discussant → `activities.bib`, level `sessionchair`,
    "Session Chair, Moderator and Panelist:" after "Conference Organizing Committee:".
    Service to the profession, research second (`apralsoresearch`), as for program committees.
    Peers list these as a sign of standing; the SPHS guidelines count them as service.
  - External tenure, promotion and program reviews → `activities.bib`, level `externalreview`,
    "External Tenure, Promotion and Program Reviews:" after "Review Panels and Expert
    Committees:". Institution and year only, never the candidate's name.
  - Media interviews and coverage → a `scholar.bib` `@misc` entry like
    `uwnews2021symptomcheckers` (`author` = the outlet or publisher in double braces,
    `title`, `year`, `month`, `howpublished` = "Outlet, date. \url{…}", and what it covers or
    Jim's role in `note`, e.g. "Interviewed"), category `media` ("Media and Public
    Engagement", the last part of PRESENTATION TO SCHOLARLY GROUPS); in the review period, key
    in `aprservice` (public service). Only pieces that have been published.
  - Professional development and training (EDI, teaching, research ethics, supervision
    courses) → `service.bib`, level `training`, under a new `\cvsection{PROFESSIONAL
    DEVELOPMENT AND TRAINING}` before AREAS OF TEACHING EXPERTISE. The SPHS guidelines invite
    faculty to note EDI training.
  - Leaves (sabbatical, parental, medical) → a row in the EMPLOYMENT HISTORY table, e.g.
    "2025 -- 2026 & Sabbatical leave & University of Waterloo", with dates from Jim only.
- Committees (students I don't supervise) → a `@committee` entry in `committees.bib`:
  `author = {Family, Given}`, `degree` (MASc and MMath count with MSc), `program`, `date` = the
  years served (`2024/2026`, or `2025/` while ongoing), `note` (`defended 2026`, `in progress`),
  `title` when I know it, and `role` for a chair. The "As Committee Member" year lines are
  counted from these (each committee in every year of its date), so never edit a count by
  hand. Years before the named records have count-only records (`degree`, `date = {2019}`,
  `count`), which give that year's number for that degree; add names to a year only once all
  of its committees are known, then delete its count records in the same commit.
- Courses → a `@course` entry in `courses.bib`, one per offering: `course` (HLTH 454/629),
  `title`, `date` = the month the term starts (`2026-01` Winter, `-05` Spring, `-09` Fall),
  optional `level`, `enrolment` and `responses` (digits), `note`, and Student Course Perceptions scores as
  `scp = {Implementation=4.5, Design=4.6}` with the SPHS averages in `scpaverage`. The scores
  print only in the APR version. Copy numbers from the SCP report itself; never estimate.

**Teaching, research or service** (the APR colour) follows the Faculty of Health Performance
Review Guidelines and the SPHS addendum to them (the SPHS guidelines for APRs). Jim has both
documents; neither is in this public repo.
- The review window: tenured members are reviewed every two years, in odd years, on the two
  calendar years before (the 2027 review covers 2025–2026: `\setreviewperiod{2025}{2026}`).
  Teaching and service are judged on those years, scholarship on a two-year window; two
  earlier years are context. Files are due the last working day of December.
- Thesis and comprehensive-exam committees for students I don't supervise are teaching
  ("Teaching and mentorship includes … committees of students (thesis committees,
  comprehensive exams)"), whatever the student's department: a `@committee` record, which is
  teaching automatically, counted in the year lines and named in "Committees in the review
  period".
- Chairing a student's exam (oral comprehensive or defence) is a committee role *and* service
  (the guidelines list the university pool of defence chairs as service): a `@committee`
  record with `role = {chair, oral comprehensive examination}`, counted like any committee,
  and its key in `apralsoservice` for the second colour.
- External examining is teaching and service (`\hlboth`), under External Examiner. (The
  Faculty lists "project and oral and thesis examinations/supervision" as teaching.)
- Supervision (graduate, undergraduate thesis, practicum, postdoc) is teaching, but papers and
  grants with trainees are research (with the key in `apralsoteaching` as above).
- Reviewing manuscripts and grants, PCs, societies and organizing are service to the
  profession (`activities.bib`). The Faculty also counts refereeing for journals and granting
  councils, keynotes, society awards and government or professional committees as evidence
  of scholarship, and says a service role such as chairing a curriculum committee or editing
  a journal "may also provide indirect evidence for scholarship or teaching". Jim's standing
  decision: every `activities.bib` entry with level editorial, panel, grantreferee, journal,
  programcommittee, referee or sessionchair also goes in `apralsoresearch` (the second list in `main.tex`); add new ones there
  in the same commit. Other second colours are Jim's call.
- Workshops and meetups I co-organize at a conference (CHI EA proposals with a DOI) print
  under `abstracts`; don't also add an `activities.bib` organizing entry,
  which would list the same work twice. Jim's standing decision on their colours: a
  workshop proposal is scholarship with service second (its key in `apralsoservice`); a
  meetup is service, with teaching (mentorship) and research (its key in `aprservice`,
  `apralsoteaching` and `apralsoresearch`). Add new ones to those lists in `main.tex` in the same commit.
  Mark them in the entry's `note`, which `check_cv.py` uses to check the colours (W-organized):
  it starts `Workshop proposal.` or `Meetup.`, then the acceptance rate for that track
  (`note = {Meetup. Acceptance rate: 53.3\%}`). In a CHI EA record, a meetup's title starts
  "Meetup:" and a workshop's abstract describes "this workshop" (goals, participants,
  activities); Jim co-organizes both with others. When a CHI EA record could be either, or
  a paper, ask in the PR and label it `needs-review`.
  An entry in two `apralso…` lists has three colours (template v0.5.0): the dots style
  fills all three dots; the other styles show only the main colour and the later list.
- Community service related to my scholarship is service to the University; the Faculty also
  counts training such as student mental health training as voluntary service.
- Don't count a work twice across review periods (the guidelines' "reporting integrity"
  rule): a paper counted early through `aprinclude` would be highlighted again by its year in
  the next APR. When the review period moves, list such keys in the PR for Jim to move to
  `aprnone`. Grants may move from "in submission" to "funded".

**Markup** comes from the template (`template/uwhealthcv.sty`): headings are `\cvsection{…}`,
labels over a list `\cvsubheading{…:}`, list items `\cvitem …` inside `cvlist`, lettered parts
`\cvpart{…}` inside `cvparts` (letters are automatic), students `\item …` inside
`\begin{cvdegree}{PhD}`, bibliography headings `\printcategory[J]{journal}`. Copy the
neighbouring entry; don't write raw `itemize`/`\setlength` blocks.

**Page breaks** are set in `template/cv-layout.tex`. Put `\keepwithnext` before a new heading
that is followed by a list; never use `\newpage` (use `\sectionbreak`).

## Checks

- `python3 scripts/check_cv.py` — deterministic checks; errors fail CI. Run it after every edit.
  Warnings fail too unless `scripts/warnings-baseline.txt` lists them, and a listed warning
  that no longer occurs fails until its line is deleted (`--prune-baseline`). Fix a new warning
  rather than adding it to the baseline: a PR that adds baseline lines cannot auto-merge.
- `python3 scripts/check_cv.py --keys k1,k2` — the same, reporting only on the keys you touched.
- `python3 scripts/generate.py` — rewrites every generated file (`--check` only reports);
  `check_cv.py` runs the check.
- `latexmk main.tex && latexmk apr.tex` (LuaLaTeX, set in `latexmkrc`) — if TeX is installed; CI compiles both anyway.
  Then `python3 scripts/warning_ratchet.py main apr` applies the same baseline to the LaTeX and
  biber warnings (CI does this too, on TeX Live 2026 like Overleaf, and reports what changed in
  the PDF text). A local TeX Live 2023 (Debian) can differ slightly; CI is the reference.
- CI also builds `template/example/` (`example.tex`, `example-apr.tex`), and fails if
  `template/` mentions me (other than the template repository's own URL and `CITATION.cff`).
- Verifier sub-agents in `.claude/agents/` check changes independently. The `cv-verify` skill
  says how to run them.
- `chizen-figures` (`.claude/agents/`) reviews figures with the CHI-Zen plugin's figure
  reviewer and style guide (github.com/JimWallace/CHI-Zen, `plugins/chizen`), plus the CV's
  own overrides. It loads the installed plugin (`.claude/settings.json` enables it for local
  sessions) or clones CHI-Zen in cloud sessions, which don't install plugins. It is one of
  the verifiers: run it whenever a change touches a figure or its data. Data figures are
  pgfplots reading `data/*.csv`. Tables are not reviewed: their layout (underlined headings,
  alignment) is required by the Faculty of Health (AHS) format.
- `consistency-reviewer` and `repetition-reviewer` (`.claude/agents/`) read the rendered
  text of `apr.pdf` and the letters (or the sources, without TeX). The first checks that a
  fact reads the same everywhere (entries, narratives, letters, generated lines) and that
  new items follow the house form; the second finds things said twice (a work under two
  headings or in two files, narratives restating each other, letters copying the CV).
  Both are verifiers in `cv-verify`. Only what a PR adds counts toward their verdict;
  untouched content goes under "Elsewhere" and never blocks. They propose; removing or
  rewriting content stays my call (hard rules 2 and 3). A kind of finding that recurs and
  is mechanical belongs in `check_cv.py` instead.
- **The verifiers run in the submitter's session, not in CI** (Jim, 2026-11-25). The agent
  definitions live in `.claude/agents/`; whoever opens or updates a PR (a chat session, the
  weekly job) runs `cv-verify` before every push, and the PR body gives each verifier's
  verdict. CI runs only the deterministic checks and the builds. Before an APR goes in, run
  `cv-verify full` (every verifier over the whole CV and the letters).

## Pull requests

- The weekly scheduled job follows `automation/weekly-update.md`, works on a branch
  `cv/weekly-YYYY-MM-DD`, and labels its PR either `auto-merge` (every check and verifier
  passed, no open questions) or `needs-review` (plus a "Questions for Jim" section).
  `cv/` PRs merge only with the `auto-merge` label. When unsure, choose `needs-review`.
- Any other PR opened under Jim's GitHub account — including one you open for him in a
  chat — merges automatically once CI passes. Open it as a draft, or label it
  `needs-review`, if he should look first.
- Every PR body has a table of the changes (what, where, source), and one line per verifier
  with its verdict from the `cv-verify` run on the pushed commit (see Checks).
- `gh pr create` and other GraphQL-based `gh` commands can be blocked in Claude sessions;
  use the REST API (`gh api repos/JimWallace/APR---Waterloo-Health-CV/pulls …`).
- The repo is public: never put email text, rejections (other than grant decisions, which
  `grants.bib` records by Jim's decision), or private details in commits,
  PRs or issues.

## Sources I use

- DBLP person id: `65/4889`
- OpenAlex author id: resolved by name each run; pin it as the repo variable `OPENALEX_AUTHOR_ID`
- ORCID: `0000-0002-5162-0256` (on my Crossref records; the "CV sources" workflow searches Crossref by it,
  which matters when DBLP blocks automated access)
- Google Scholar can't be queried automatically; don't try.
- Slack (Games Institute workspace): leads only, never facts, through a user token in the
  cloud environment (`automation/weekly-update.md`, step 2d2). Nothing from it goes in the repo.
- iCloud documents folder (on Jim's Mac): official documents, read in place and read-only by
  the Mac task (`automation/documents-update.md`). Cited by kind, issuer and date only.
- The "CV sources" workflow saves DBLP/Crossref records on the `cv-sources` branch weekly
  (`git fetch origin cv-sources`); use them when your session can't reach those sites.
