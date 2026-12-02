# Personal Website — Jaehong Kim

## Project

Academic personal website for Jaehong Kim, Ph.D. candidate at KAIST.
Hosted on GitHub Pages: jaehong-k.github.io

---

## Design

Linear-style: clean, minimal, professional. Inspired by linear.app.
Full design token reference → see DESIGN.md.

- Font: -apple-system / Apple SD Gothic Neo (system font, no external dependency)
- Background: #F5F3F0 (Cloud Dancer — Pantone Color of the Year 2026, warm soft white)
- Text: #0A0A0A — Secondary: #6b6860 (warm gray, not cool) — Body: #374151 — Border: #E2DDD8
- Accent: #4f46e5 (indigo) — Accent bg: #eef2ff
- Layout: single-column, centered, max-width 720px
- Hover transitions only (no scroll animations, no page transitions)
- Fully responsive, mobile-first (breakpoint: 580px)
  - Under 580px: the nav hides the name and centers the five links (all five must fit at 320px); the profile stacks with the photo (140px) above the name and bio.
- No heavy JS frameworks — pure HTML/CSS/JS

Writing style in all copy: plain, direct English. No LLM-style words (notably, furthermore, crucially, etc.). No excessive em dashes.

---

## Tech Stack

- Pure HTML/CSS/JS
- No build tools, no framework, no CDN
- Static files only — compatible with GitHub Pages as-is

---

## Page Structure

Single-page layout with sections in this order:

1. Profile
2. News
3. Research
4. Selected Publications (nav label stays "Publications")
5. Ongoing Work
6. Education

Note: News is second (right after Profile) so recent activity is visible immediately.

---

## Content

### Profile

- Name: Jaehong Kim
- Role: Ph.D. Candidate, KAIST (Korea Advanced Institute of Science and Technology)
- Advisor: Wonjae Lee (sociologist) — https://sociology.kaist.ac.kr/
- Internships: Two stints at Max Planck Institute for Security and Privacy (MPI-SP)
  - Sep 2024 – Nov 2024
  - Sep 2025 – Feb 2026
  - Supervised by computational social scientist Meeyoung Cha — https://www.mpi-sp.org/cha
  - Ongoing collaboration with Cha after internships
- Funding: Hyundai Motor Chung Mong-Koo Foundation
- Media/impact (last line of bio): "Beyond academia, my research on foreign-linked influence operations has received national media coverage, including an SBS News report (https://www.youtube.com/watch?v=gKBfYfSll04) with over 1.2 million views, and has contributed to policy discussions among lawmakers." View count is as of Sep 2026; wording matches the CV.
- Profile photo: `Jaehong_profile_indoor.jpg` (indoor shot against a brick wall; made from `Indoor.JPG` by trimming the left and right edges and resizing to 800px wide)

Bio wording: "I am a Ph.D. candidate at the Korea Advanced Institute of Science and Technology (KAIST) ... I completed two research internships at the Max Planck Institute for Security and Privacy (MPI-SP), supervised by computational social scientist Meeyoung Cha, with whom I continue to collaborate."

Institution naming: spell the institution out on first mention in the bio and put the abbreviation in parentheses. Later mentions (News, Education) use the abbreviation alone.

Tagline (below name, above bio): `Moral Emotion · Attention Economy · Machine Behavior`

TODO: Confirm official English full name (middle name, etc.)

### Links / Social

- Email: luke.4.18@kaist.ac.kr — render via JS obfuscation only (see Email Anti-Spam section)
- Google Scholar: https://scholar.google.com/citations?user=aMHLQmEAAAAJ&hl=en
- LinkedIn: https://www.linkedin.com/in/jaehong-kim-1b3601202/
- CV: the site links `cv/industry/JaehongKim_CV.pdf` (2-page version for industry research labs, e.g., OpenAI and Microsoft Research). `cv/academia/JaehongKim_CV.pdf` is the full 3-page CV with every publication, including KCI papers.
  - Industry version: SELECTED PUBLICATIONS (Peer-Reviewed, then Under Review & Working Papers), no KCI papers, one-line fellowships, no blank lines between TA entries. Keep it at 2 pages without shrinking font or margins.
  - Edit the .docx in each folder, export to PDF from Word with the same name, then commit the PDF (the .docx stays local).
- GitHub: TODO — add personal GitHub link if applicable

### Research

Opening line: "My research examines how moral emotions shape human and machine behavior."

Two threads:

**Human Behavior.** Multimodal frameworks detecting moral emotions in English and Korean text and images. Moral outrage (anger at perceived wrongdoing) most strongly predicts committed user participation and is disproportionately used by suspected foreign-linked trolls (USENIX Security 2026).

**Machine Behavior.** How LLMs internally represent moral outrage; steering these representations causally shifts punishment judgments, leading models to recommend harsher sentences for identical offenses (paper under review). Keep claims no stronger than the paper.

### Publications

Section heading is "Selected Publications" (KCI papers are left out, same as the industry CV). Entries are grouped by theme, matching the two Research threads:

- Human Behavior (`h3.pub-group`)
  - Moral emotions in the attention economy (`h4.pub-subgroup`): USENIX Security 2026, WWW 2026, ACL 2024
  - Communities on the dark web: IMC 2026, EMNLP 2025 (both study communities on Dread: sense of community, and how the forum is organized and governed)
- Machine Behavior: under-review paper (title and italic "Under review", no authors), ACL 2026

Subgroup labels are the same size as the group heading (15px), regular weight, with a round bullet (•) in front. News acceptance lines all use the same form, "Paper accepted to VENUE. FLAG See you in CITY!" (the eCrime line too, by Jaehong's choice, although a co-author presented it). The eCrime 2026 paper is in News only, not in this list.
Font sizes sitewide: 24 / 15 / 13 / 12px only (see DESIGN.md).

Within a group, first-author and co-first-author papers come first. Show the venue line, paper link, and classifier link where available. A paper without a link yet shows `.link-soon` "To appear".
Entry order inside each `.pub-item`: title, authors, venue line (`.pub-meta`), link buttons. There are no divider lines between entries; spacing (24px) separates them.
Venue line: the venue is plain italic text in `.venue` (13px, primary color), written `CONFERENCE YEAR (Findings)` for findings and `CONFERENCE YEAR` for main track. No box or colored badge. The under-review paper shows italic "Under review" in the same place.
After the venue, `.venue-full` (13px, secondary, joined with a middle dot) gives the acceptance rate and Google Scholar rank, copied from the CV so the two stay aligned. Where it fits (IMC) it also carries the venue's full name; the full name is always in the span's `title` tooltip. An award (EMNLP: "Best Resource Paper Nominated") is plain amber text in `.pub-award` right after the paper title, with no box.
Classifier link label: "Korean & English Moral Emotion Classifier + Tutorial"
Authors: each entry has a `.pub-authors` line (13px, secondary) between the title and the links, with full names in paper order. Jaehong Kim is in `<strong>` (weight 500, primary text color). `*` marks equal contribution, explained once by `.pub-note` right next to the "Selected Publications" heading (inside `.section-head`), so readers see it before the list. The same row ends with "Full list: Google Scholar" (`.pub-full`, right-aligned, linked to the Scholar profile), matching the CV.

---

**Nothing to Dread: A Measurement Study of a Dark Web Social Forum**
IMC 2026
Paper: https://dl.acm.org/doi/10.1145/3777912.3839814
Dataset: https://zenodo.org/records/22093003

---

**Cross-National Information Attacks: A Two-Decade Analysis of Troll Behavior in Korea**
USENIX Security 2026
Paper: https://www.usenix.org/conference/usenixsecurity26/presentation/kim-jaehong
Dataset: https://zenodo.org/records/20257086
Media: SBS 12시뉴스 — https://www.youtube.com/watch?v=gKBfYfSll04

---

**Machine Behavior in Relational Moral Dilemmas: Moral Rightness, Predicted Human Behavior, and Model Decisions**
ACL 2026 (Findings)
Paper: https://arxiv.org/pdf/2604.21871

---

**Moral Outrage Shapes Commitments Beyond Attention: Multimodal Moral Emotions on YouTube in Korea and the US**
WWW 2026
Paper: https://dl.acm.org/doi/10.1145/3774904.3792728
Classifier: https://github.com/Paul-scpark/Multimodal-Moral-Emotion

---

**Parallel Communities Across the Surface Web and the Dark Web**
EMNLP 2025 (Findings) — Best Resource Paper Nominated
Paper: https://aclanthology.org/2025.findings-emnlp.987/

---

**How Do Moral Emotions Shape Political Participation? A Cross-Cultural Analysis of Online Petitions Using Language Models**
ACL 2024 (Findings)
Paper: https://aclanthology.org/2024.findings-acl.963/
Classifier: https://github.com/Paul-scpark/Moral-Emotion

### News

Date format: `Mon YYYY` — no brackets, no dashes. Use flag emoji for country transitions.
Show most recent first.

Paper acceptance entries carry a second line (`.news-paper`, italic, 13px, secondary) with the full paper title, linked to the paper when a URL exists.

```
Nov 2026    Paper accepted to eCrime 2026. 🇵🇹 See you in Lisbon!
              Praise Attracts, Blame Echoes: Suspected Foreign Influence in Korean News Discussions on YouTube
Aug 2026    Paper accepted to IMC 2026. 🇩🇪 See you in Karlsruhe!
              Nothing to Dread: A Measurement Study of a Dark Web Social Forum
Jun 2026    Paper accepted to USENIX Security 2026. 🇺🇸 See you in Baltimore!
              Cross-National Information Attacks: A Two-Decade Analysis of Troll Behavior in Korea
Apr 2026    Paper accepted to ACL 2026 (Findings)
              Machine Behavior in Relational Moral Dilemmas: Moral Rightness, Predicted Human Behavior, and Model Decisions
Feb 2026    🇰🇷 Returned to KAIST after internship at MPI-SP
Jan 2026    Paper accepted to WWW 2026
              Moral Outrage Shapes Commitments Beyond Attention: Multimodal Moral Emotions on YouTube in Korea and the US
Sep 2025    Paper accepted to EMNLP 2025 (Findings)
              Parallel Communities Across the Surface Web and the Dark Web
Sep 2025    🇩🇪 Started internship at MPI-SP
Nov 2024    🇰🇷 Returned to KAIST after internship at MPI-SP
Sep 2024    🇩🇪 Started internship at MPI-SP
Apr 2024    Paper accepted to ACL 2024 (Findings)
              How Do Moral Emotions Shape Political Participation? A Cross-Cultural Analysis of Online Petitions Using Language Models
```

### Education

List in reverse chronological order.

- Ph.D. Candidate, Culture Technology — KAIST (Expected Aug 2027)

- M.S., Culture Technology — KAIST · Social Computing Lab (2023)
  Note: "Bridging social psychology theory and AI methodology"

- B.A., Communication & Psychology · Minor in ICT Convergence · Cum Laude — Handong Global University · Data Analysis Lab (2021)
  Note: "Learning is meant to be shared"

---

## Active Nav Behavior

**Implementation:** Click-lock + fixed 68px threshold scroll detection.

- On nav link click: immediately set that link active, lock scroll detection for 900ms (covers smooth scroll duration)
- On scroll: last section whose `getBoundingClientRect().top <= 68px` becomes active
- Near-bottom fallback (within 80px of page end): last linked section visible in viewport becomes active
- `scroll-padding-top: 64px` ensures any clicked section lands at ~64px from top → within 68px threshold

**Why this approach:** Viewport-ratio thresholds (e.g., 65% of innerHeight) caused adjacent sections to activate on large screens. Fixed 68px is viewport-independent and aligns with scroll-padding-top.

**Known limitation:** Manually scrolling into short sections (Ongoing, Education) without clicking nav may not trigger active state — only clicking does. Acceptable for academic site usage patterns.

---

## Email Anti-Spam

Do not write the email as plain text anywhere in the HTML source. Construct it entirely in JavaScript at runtime so naive crawlers cannot harvest it.

```html
<a id="email-link"></a>

<script>
  const u = 'luke.4.18';
  const d = 'kaist.ac.kr';
  const el = document.getElementById('email-link');
  el.href = 'mailto:' + u + '@' + d;
  el.textContent = u + '@' + d;
</script>
```

---

## Flag Emoji Usage

In the News section, use flag emojis to mark country transitions:
- 🇩🇪 on Germany arrival (MPI-SP internship start)
- 🇰🇷 on Korea return (MPI-SP internship end)

Only at transition points, not on every entry.

---

## Badge System

| Type | Color | Usage |
|---|---|---|
| Ongoing | Gray (--text-secondary on #f3f4f6) | Ongoing Work |
| Award | Amber text (#b45309), no box | Next to the paper title |
| Cum Laude | Amber italic, inline | Degree line |

---

## Footer

```
© 2026 Jaehong Kim
Aspiring to be a researcher who loves God and our neighbors (Luke 4:18).
```

Both lines: 12px, `--text-secondary`. Second line has 4px top margin.

---

## TODOs

- [ ] Add personal GitHub link (if public)
- [ ] Confirm official English full name
