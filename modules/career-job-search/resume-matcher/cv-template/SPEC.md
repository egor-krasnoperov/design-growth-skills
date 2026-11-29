# CV template — design spec

CV template for Resume Matcher. The layout follows Egor's own CV as a style reference. Egor approved this layout as the CV style for Resume Matcher on 2026-11-25, including short link labels and the optional Tools section instead of hard and soft skill paragraphs. **No content from that CV is used here.** All names, companies and numbers in `cv-template.html` are fictional.

## Goal

One fixed, ATS-friendly CV layout that an agent fills with a person's confirmed CV content and exports to PDF. The text in the PDF must be real text that can be selected, copied and parsed by applicant tracking systems. It must never be outlined or rasterised.

## Page

- A4, one column. No sidebars, tables for layout, icons, photos or text in images.
- Page margins are about 5 mm at the top, 16 mm left and right and 12 mm at the bottom.
- Text colour black (#000). Secondary lines grey (#707070). No other colours.
- The font is Roboto Regular (400), Medium (500) and Bold (700). The template uses locally installed static Roboto first, then Roboto from Google Fonts, then Arial or Helvetica. Roboto is free under the SIL Open Font License, so it can be embedded in the PDF.
- Ligatures are off (`font-variant-ligatures: none`). Otherwise the PDF text stores "fi" and "fl" as single ligature characters, and an applicant tracking system may not recognise words such as "flows". The page looks the same either way (decided 2026-11-28).
- If only a variable Roboto is installed, Chrome may embed it as a Type 3 font, which applicant tracking systems read less reliably. Make static Regular, Medium and Bold instances from it, for example with fontTools, and pin the width axis at 100 as well as the weight (`wght=400 wdth=100` for Regular). The static copies keep the family name Roboto, so `local("Roboto")` may still pick the variable font. Put `url()` links to the static files first in the `src` of the `@font-face` rules and also hide the variable font from Chrome, for example with a fontconfig rule. If none of this is possible, use the Arial or Helvetica fallback. Check the fonts in the PDF again either way.

## Type scale (CSS px at 96 dpi)

| Element | Size / line height | Weight | Notes |
| --- | --- | --- | --- |
| Name | 37 / 40 | Medium | Uppercase, letter spacing −0.8 px |
| Headline (target role) | 16.5 / 21 | Bold | Directly under the name |
| Contacts | 12 / 17 | Bold label, Regular value | Two columns, about 69 % / 31 % |
| Section heading | 18.5 / 22 | Bold | Letter spacing −0.4 px, 1 px black rule underneath, full width |
| Body, bullets | 12 / 14 | Regular | |
| Role title and dates | 12 / 14 | Bold | Dates right-aligned on the same line |
| Company line and location | 12 / 14 | Regular, grey | `Company | Product type (Domain)`, location right-aligned |

The spacing is about 10 px between the headline and the contacts, about 6 px between a heading rule and its first line, about 8 px before a bullet list, about 16 px between roles and about 10 px before each section heading. Bullets use standard discs with a 24 px indent.

## Structure

1. **Header.** Name, headline, contacts. Contacts are `Label: value` pairs. Left column has portfolio, LinkedIn and email. Right column has phone and location.
2. **Summary.** One short paragraph.
3. **Tools** (optional). One line with the tools the person actually uses. The older "Hard skills / Soft skills" paragraphs are not used by default; many reviewers now see soft-skill lists as noise. Omit the section if the CV gives no tools.
4. **Professional Experience.** Each role has its title and dates, the company line and location, then bullets.
5. **Achievements** (optional). Bullets.
6. **Education.** Bullets.
7. **Languages** (optional). Bullets, `Language — Level`.

Leave out any section the person has no confirmed content for. Never add placeholder sections.

## Links

- Every URL is a real, clickable link in the PDF.
- Show short readable text instead of a long address. For a short domain, show it without `https://`, for example `alexexample.design`. For a long link, such as a Notion page, show a label like `Case studies (Notion)` and keep the full address inside the link.
- Some applicant tracking systems read only the visible text and ignore the hidden address. For the main portfolio, prefer a short visible domain when one exists.

## Filling rules

- Use only facts from the person's CV and their confirmed clarifications. Never invent roles, dates, numbers, tools or achievements.
- Keep the person's language and spelling unless they ask for a translation.
- Escape text before inserting it into the HTML.
- Keep each role on one page. A role that does not fit moves to the next page as a whole.

## Export

The reference CV was produced by printing an HTML page to PDF in Chrome, which keeps a real text layer and embeds the fonts. The template is plain HTML and CSS with no scripts, so any HTML-to-PDF engine or a browser's "Save as PDF" can produce it. Claude made the PDF in its own environment in three test runs on 28 November 2026, with a fictional CV. ChatGPT has not been tested.
