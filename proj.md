# Public website requirements

Updated: November 25, 2026. Public user-site: https://eonsjeon.github.io/ .
This repository is the English-only source export, not the editing workspace.

Maintain the existing Astro/TypeScript/Markdown site. Home order is About me,
Recent News, Education, Publications, Projects. About contains the current OCDM
focus, identifiable system-design/model-based estimation/MATLAB verification,
two past-topic bullets, direct3pageCVPDF, Research Interests and8TechStack items.
The sentence introducing past topics ends the research paragraph before the bullets.
Copy is plain body text without added bold/italics. Header has Sangeon Jeon/portrait
mark plus Home, Coursework, Blog; no language UI or Korean translation pages.
Home profile title is Ph.D. Candidate @ Georgia Tech, with Electrical and Computer
Engineering on a separate line beneath it; both stay English. Related copy/meta
uses candidate wording and retains the major. Profile has the smile portrait,
names, Atlanta label linking to Centergy One in Google Maps and five vertical icon-labelled contacts; Email copies
and shows Copied for1s.
Use compact, consistent location/contact row spacing without changing font/icon
sizes, order or visible labels; measure the full panel for sticky-height fallback.
Korean/Hanja secondary names must visually match glyph height, size and baseline
in actual desktop/narrow screenshots after fonts load. Allow per-script optical
font-size/baseline correction; equal computed font-size alone is insufficient.

Education groups three Georgia Tech degrees and separately KAIST, retaining
individual periods/advisors and the linked KAIST–Georgia Tech Dual B.S. Degree
Program. Home has no GPA or repeated academic-background paragraph. Publications
lists all7records with full authors, English titles and truthful statuses:
Conference before Journal,1acceptedDCC/2underreviewcommunications/3publishedjournals/1hemophilia
manuscript. No independent Research/paper explanation pages or Selected
Publications duplication. Use publication records and stable Home anchors.

News displays only the latest five registered events: DCC acceptance, TI-ADC and
OCDM submissions, AMD publication, and BRIC recognition. Retain older OCD/SMA
news in source data outside the visible window. Submission items have no hyperlink; published items link directly to the publisher article. Keep
the official BRIC feature link and its verified July registration month. Every
news link opens a new tab with noopener/noreferrer and an accessible new-tab notice.
Do not invent extra events or submission days. Preserve Home's existing
large-screen left profile / central body / right five-link TOC positions. Home PC
header and side panels stick below the actual header height plus 16–24px, through
Projects. Unstick any panel that exceeds available viewport height, so a too-tall
left panel scrolls with the central body on small laptops. Measure its full height
including the major line. No clipped contact labels, hidden items or independent
panel scrollers. Other-page headers unchanged.
Profile display starts around 195px (80% of 244px), same left edge and image bytes.
Keep right TOC at >=1440px; hide it when its rail cannot fit. No alternate TOC below
Tech Stack or contacts. TOC order is About me, Recent News, Education, Publications,
Projects; About me links to the introduction section at #about.
Projects uses four vertical rows in central-column width only, with existing
left text/right photos. Home-list thumbnails fill 4:3 boxes using CSS object-fit:
cover, with the main subject preserved through per-photo positioning. Keep widths
about 128px desktop, 80px or 88px narrow mobile. Original photo files and detail-page
media/display remain unchanged; no image-file crop, swap or enlargement. Profile
photo crop/file rules remain unchanged.
Preserve README-depth details/media, newest first: robotic tic-tac-toe,
When to Eat, Venus Flytrap, RoBACHtic Symphony. Coursework remains the course-list
board; do not expose the electronics lab course number or raw grades/transcripts.
Blog combines released writing/ideas with idea tags. Preserve canonical URLs and
canonical routes, absence of retired aliases, accessibility and 320/390/1440/1920px
layouts plus 200% enlargement without overflow/overlap. Check actual-height fallback
on 1280x720/1024x768 laptop windows and anchor landing below the header. Preserve
current mobile photos/natural wrapping rather than shrinking text.

Use only public English editorial entries (visibility:public; missing/private
excluded) and existing project/paper approval flags. The document allowlist
includes the approved3pageCV and the GRE email/phone-redacted report and original TOEIC certificate
listed in src/lib/public-documents.mjs. Only the specifically owner-approved TOEIC original may be published.
Retain only the used profileWebP; do not add unused portrait/source candidates.
Do not generate old About/Research/CV/section-index/proposals aliases or public
Korean routes/feeds.
No private references, unreviewed drafts, editable CV/Resume, jobs, instruction
pads, original source media or recovery histories may enter this repository.
Keep original public development history. Do not infer results/contributions,
unpublished methods, exact dates or acceptance from vague source language.

Use the existing self-hosted fonts/licenses, portrait/favicons and light design.
Footer remains English and truthfully credits Astro and the last update date.
Run npm run check. Deployment remains a separately authorized manual workflow.

The approved three-page public CV includes BRIC Hanbitsa Recognition (Jul 2026)
in Awards and Honors, with the official OCD-study feature link. Editable CV/Resume
sources remain private; the CV and approved score reports are the
only document downloads.

DCC 2027 accepted full paper: gjxl: A GPU-Accelerated JPEG XL Encoder. Authors
Yunho Cho, Sangeon Jeon in that order; no co-first mark or author links. Acceptance
decision November23,2026. Keep Accepted visible separately from Published and
Under review. No DOI or paper URL supplied; its title and news are plain text.
The approved CV lists this paper under Conference Papers and Submissions.

External HTTP(S) hyperlinks and the approved /files/sangeon-jeon-cv.pdf open a new
tab with target=_blank and rel=noopener noreferrer, in components and Markdown.
The CV is an explicit owner-approved exception. Other internal pages, same-origin
absolute URLs, files, fragments and mailto/tel retain their normal behavior.
Enforce this rule in rendered HTML middleware for private preview
and public static builds, without browser JavaScript. Preserve existing rel tokens
except opener; validate every built HTML page.

## Home Languages (December 13, 2026)

After Tech Stack, show Languages in English in both locales: Korean (Native),
English (Full Professional; GRE, TOEIC), Japanese (Intermediate). No Chinese item
or Hanja claim/link: owner withdrew this as the certificate is unavailable.
Do not restore explanatory lines beneath Languages. Test dates/expiry may remain
in link titles/accessible labels and the PDFs. Full Professional is self-reported.
Link the owner-approved original TOEIC PDF byte-for-byte, with all its contents.
GRE preserves both original pages and all information except the email and phone
VALUES, which are permanently blacked out; retain 'Email:' and 'Phone:' labels.
Owner expressly approved all remaining identifiers, photo and QR for display.
The exact allowlist is src/lib/public-documents.mjs; never allow arbitrary PDFs.
Downloads open in a new tab. No CV change or automatic coursework release.
