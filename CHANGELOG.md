# v2.8.1 — Public AI Studio (guest beta)

- Replaced private shared-code access with a guest session. Learners click Agree & enable AI, complete a Cloudflare Turnstile verification when required, and can refresh the same tab without re-entering private credentials. Guest tokens last at most two hours and are verified by the Worker; sessions may expire or reset if network changes.
- New F7 Lecture Tutor workspace, quick teaching prompts, in-conversation file attachment, streamed explanations, source references and whole-lecture queue. All local study features and browser-local progress remain.
- Public backend setup is required: Workers AI, D1 atomic request reservation, Cloudflare Turnstile and a server-only signing secret. Guest cap 20 requests per network/IP per UTC day, shared cap 60 AI requests per UTC day; provider limits also apply. These are conservative beta limits, not validated capacity guarantees. Shared Wi-Fi users may share their network cap. Longer lectures may need several days. Every attempted inference reserves one request even if it fails.
- The usage database contains only daily counters represented by hashed network identifiers and request reservation rows. No uploaded text, lecture content or raw network addresses are stored in D1. Guest session tokens are tab-scoped browser storage. Use End AI session on shared devices. The app does not persist documents or AI explanations; export before reload.
- Document text is sent to Workers AI only after consent. Use authorized, non-sensitive study materials. AI/Turnstile provider privacy terms apply. Educational only; verify explanations. Scanned/image-only pages still require searchable text.
- Tested locally with mocked Cloudflare model and guest verification; deployment and real mobile/AI testing are required.

---

# v2.8.0 — Cloud Intelligence (private beta)

- Add optional Cloud Tutor backed by a separately deployed Cloudflare Workers AI Worker, with streamed answers and no on-device model download.
- The full lecture view queues every extracted section in order, with per-section progress, pause/retry and export. It stops on quota or service errors instead of silently skipping sections. Explanations are kept in memory until reload.
- A private beta access code and explicit consent are required. The code is never embedded in the website or saved to local storage. Only the chosen Worker URL persists. A user who reconnects must enter the code again.
- The browser extracts text locally. Only relevant text excerpts and source labels are sent to the configured Worker during an AI request; no document files are sent. The Worker does not store the document. Never send identifiable patient information, personal data, confidential lecture content or materials you lack permission to process; cloud provider terms apply.
- PDF extraction: first 200 pages; PPTX: first 200 numbered slide files; Word: main document text; Excel: first 20 worksheets and 300 rows per sheet. Each file is limited to 15 MB, 400,000 extracted characters and 400 sections, up to six attachments. Image-only pages, diagrams, embedded media and scans are not interpreted; use searchable documents. Check original extracted text and warnings.
- Preserve local study guides, study cards, 245 built-in questions, 145 flashcards, anatomy, clinical simulations, learner feedback, F7 branding and prior progress.
- The cloud service is not deployed by this static website update. Setup is required separately; free-tier quotas and network/server conditions affect availability, speed and full-lecture completion. No claim of unlimited or clinically validated AI.
- Testing: syntax, simulated browser and Worker model responses, authorization, CORS, input limits, streamed answers, quota stop/retry, full-document queue and earlier learning-tool regression checks. Real cloud inference and cross-device performance must be tested after deployment.

---

# v2.7.1 — Lecture Tutor

This update replaces the old single-file lecture importer with a dedicated document learning workspace.

- Attach up to six documents at once (15 MB each) using the attachment button or desktop drag-and-drop. Supported: PDF, DOCX, PPTX, XLSX, TXT, MD, CSV, TSV and JSON.
- Browse the document outline, view an overview of all extracted sections, switch between original text and a source-based guide, and choose beginner or more detailed views.
- Source-based reading mode selects important excerpts, simplifies selected vocabulary, displays definitions when found in the source or F7 reference library, and provides recall prompts. It does not generate new expert explanations.
- Ask questions across all attached documents; the local search returns matching excerpts and source locations.
- Optional device AI (browser LanguageModel Prompt API) provides generated explanations and follow-up responses from selected/retrieved excerpts only on supported device/browser configurations. A local model download may be needed; it is not guaranteed available. No API key, server or cloud AI backend is included. AI answers may be wrong; verify against original materials and instructors.
- Create editable study cards from one section or the whole extracted lecture; save to an existing or new personal course. Saved decks use the existing local storage structure.
- Download a source-based study guide as a text file or copy a selected section as a study prompt for a separate AI chat.
- Documents and tutor conversation stay in browser memory until the page reloads or the workspace is cleared; only explicitly saved study cards persist. No automatic external document upload. Never attach patient/personal information or material you lack permission to use.
- Extraction is limited to the first 60 PDF pages, 100 numbered PPTX slide files, 20 worksheets and 300 rows per sheet (stored cells only), 220,000 characters and 180 sections per file. Legacy .doc/.ppt need conversion. No OCR or image/diagram interpretation. Word reads main-document text; speaker notes, footnotes and complex layout may not be retained. Select 'Original text' to check extraction.
- Preserves the v2.7.0 content, F7 branding, 245 questions, 145 flashcards, existing visual labs, clinical tools, bookmarking, mastery levels and browser-local progress.

Testing: simulated browser/VM regression checks and real DOCX/PPTX/XLSX ZIP files tested with an XML DOM adapter, plus PDF.js sample extraction in Node. Device AI integration exercised using a mock; the actual model and live Chrome/iOS layout need testing after deployment.

---

# v2.7.0 — Adaptive Learning Edition

This update responds to early learner feedback. It keeps the existing F7 visual identity, 2D/3D anatomy labs, clinical simulation, study tools and browser storage key.

- Previous-question navigation in standard practice and mock exams, retaining answers; mock-exam answers remain editable before submission.
- 245 built-in questions and 145 flashcards (45 additional of each, appended without changing original IDs).
- Anatomy essentials: 33 beginner-friendly entries, plus links to the visual labs.
- Pharmacology studio: 15 introductory concepts and drug classes.
- Health conditions library: 30 common conditions organized by system.
- Mastery paths: 3 distinct five-question sets for each of 13 subjects, with an 80% pass threshold; the sets are sequential rather than formally validated difficulty tiers.
- My courses: local custom subjects, editable flashcards and quizzes, mastery marks, and completed quiz counts.
- Lecture studio: text-based PDF (first 60 pages), PPTX (up to 100 slides), TXT/MD or pasted text, 12 MB file limit; up to 40 draft study items per import. Drafts must be reviewed and saved by learners. No OCR, image interpretation, remote AI or account sync. Questions are generated by simple text rules; distractors are other terms/answers, not instructor-validated. The original file is not retained. Never use patient or personal information.
- Educational content only; not clinically validated or an official exam resource. Consult instructors and course resources.

References: [OpenStax Anatomy & Physiology 2e](https://openstax.org/books/anatomy-and-physiology-2e/pages/1-introduction), [Open RN Nursing Pharmacology 2e](https://www.ncbi.nlm.nih.gov/books/NBK595000/), [MedlinePlus Health Topics](https://medlineplus.gov/healthtopics.html).

The local PDF reader bundles PDF.js 5.6.205 (Apache 2.0; see PDFJS-LICENSE.txt). Existing artwork and attribution remain in the repository. Keep all current assets and files in place when uploading this update.

---

# Changelog

Notable changes to F7 NursePrep Hub are recorded here. Release dates should reflect actual publication dates.

## 2.6.0 — Learning Studio

Prepared for release; use actual publication date.

- Implemented the selected combined dashboard design: academic editorial cards, emerald branding, midnight mode, accurate local progress metrics, grouped navigation and responsive layout.
- Added functional resource search and daily practice with one recorded submission per local day.
- Expanded 2D with 20 schematic plates, three fixed orientations per plate and 116 selectable entries shared with 3D. Added visible landmarks, accessible lists, isolation, zoom, label visibility, identification quizzes and cross-view navigation. Retained original 12 illustrated atlas views and quizzes.
- Kept the 3D performance patch, previous features, logo and backward-compatible local storage.
- Added an AI-generated decorative dashboard image; original licensed images retain their credits.
- Local automated tests do not replace live desktop, mobile, frame-rate and educator review. All anatomy models remain schematic.

## 2.5.2 — Smooth Anatomy

Prepared for release; use actual publication date.

- Introduced a graphics-accelerated 3D rendering pipeline with static cached vertex data and depth testing.
- Added adaptive detail in the software fallback: lighter geometry during motion, full original detail on release; coalesced pointer and wheel rendering.
- Preserved all anatomy entries, original features, progress and branding. No new external dependencies.
- Verified production shader compilation, regression tests, input handling and reduced fallback geometry. Actual browser and device smoothness must be checked after deployment.

## 2.5.1 — Anatomy Mastery

Prepared for release; use actual publication date.

- Expanded seven schematic 3D scenes to 20, with 116 selectable structure entries across body systems.
- Added body-system filters, searchable anatomy catalog, location and function explanations, nursing-learning connections and links to anatomy study references.
- Added learned and saved structures, function recall and isolated 3D identification questions, four guided anatomical pathways and local anatomy progress.
- Added placement study path shortcuts to the existing premium dashboard.
- Preserved the original local-storage key, question and flashcard IDs, branding and prior study features.
- Models remain approximate educational geometry rather than anatomically validated medical models. Local automated checks do not replace live browser, mobile and educator review.

## 2.5.0 — Anatomy Studio

Prepared for release; use actual publication date.

- Rebuilt the dashboard around a dark emerald and champagne editorial hero with a colourful rendered 3D anatomy preview, live goal and XP, real study history and a seven-day activity chart.
- Added seven original interactive schematic 3D anatomy scenes, rotation and tilt, zoom, labelled structure selection, isolation, reset and keyboard controls.
- Retained all prior 2D atlas, quiz, clinical simulation, local study progress and feedback features.
- No new external runtime dependency; 3D geometry and renderer are bundled in the existing HTML.
- Verified data preservation, 3D geometry/projection, controls and simulated Canvas rendering. Browser appearance and device performance remain to be tested after deployment.
- Models are simplified educational geometry, not clinical-quality or anatomically validated models.

## 2.4.1 — Visual Experience

Prepared for release; use actual GitHub publication date.

- Reworked dashboard with emerald and gold palette, responsive photographic hero, goal strip and visual learning panels.
- Interactive 2D anatomy atlas: 12 views, selectable landmarks, structure descriptions, zoom and separate knowledge checks.
- Four guided fictional bedside scenarios: 12 decisions, patient monitor and chart tabs, feedback and saved debrief scores.
- Preserved all previous content, existing logo, local progress, timers, bookmarks, feedback and dark mode.
- Added two licensed training photographs, credited in README and interface.
- Local JavaScript regression and state persistence checks passed. Browser rendering and live deployment remain to be checked. Atlas is not 3D; monitor is not live and scenarios are not clinical competency assessments.

## 2.4.0 — Immersive Learning

Prepared for release; use the actual GitHub publication date.

### Added
- Emerald premium dashboard with a personalized greeting, daily goal ring, exam countdown and immersive shortcuts.
- Twelve selectable atlas views representing eleven human body systems, 12 new knowledge checks and a locally bundled CC BY-SA anatomy image.
- Four fictional static patient monitors and charts, sample lab data, history, observation and practice-note tabs.
- Focus studio with persisted adjustable Pomodoro and break timer, daily goals, preferred name and exam date.
- Local spaced repetition scheduling on the original 100 flashcards, plus classic flashcards.
- Learning XP, levels and eight observable achievement criteria.
- Responsive navigation, compact sidebar and improved light/dark presentation.

### Preserved
- Existing 200 questions, 100 flashcards, 30 math exercises, 10 lab checklists, 20 clinical cases, skills examiner, SBAR, care plan, glossary, saved drafts, daily clinical challenges, bookmarks, local storage and F7 branding.

### Limitations
- The atlas is 2D, and patient monitor values are fictional static data. The learning material is not faculty validated or clinical decision support.
- XP is for motivation, not a grade or evidence of competency.
- Local JavaScript regression checks passed; verify the actual live layout and controls before public release.

## 2.3.0 — Clinical Intelligence

Prepared for release; use the actual GitHub release date.

### Added
- Twenty fictional patient scenarios with 40 original reasoning questions and answer feedback.
- Ten virtual skills knowledge-check stations, five-minute optional rehearsal timer and local self-reflection logs.
- Guided SBAR practice and care-plan builder with per-case draft saving and text export.
- Searchable glossary of 50 terms with review tracking.
- Daily case challenge, separate clinical performance history, and streak calculation.
- Fictional-only privacy reminder and learning references.

### Preserved
- Existing 200 questions, 100 flashcards, 30 arithmetic exercises, ten lab checklists, F7 branding, bookmarks, feedback, dark mode and planner.
- Existing local study data and corrected desktop sidebar behaviour.

### Limitations
- AI-assisted learning drafts require qualified review; no procedure certification, clinical decision support or real patient records.
- Clinical draft completion is not a clinical correctness score. The skills examiner does not observe actual technique.
- Simulated JavaScript regression checks passed; verify live browser layout and controls before announcing publication.

## 2.2.0 — Expanded Learning

Prepared for release; see GitHub Releases for the actual publication date.

### Added
- 144 original AI-assisted practice questions (200 total), plus 72 new flashcards (100 total).
- 20 additional fictional arithmetic exercises (30 total) and seven additional approved-rubric-based rehearsal prompts (10 checklists total).
- Three new study categories: infection prevention and patient safety, nutrition, fluids and electrolytes, and mental health nursing.
- Topic-level reference links in practice feedback and exam review.
- Bookmarks in quizzes and review screens, a saved-question practice list, and retry missed questions after a session.
- Dark mode, persistent display preference and improved mobile controls.

### Changed
- Mock exams now show updated category counts and offer up to 200 questions.
- Refocused the nutrition module on nursing assessment, intake and output, swallowing concerns, electrolyte fundamentals and patient safety rather than specialist dietetics.
- Updated documentation and educational-content limitations.

### Preserved
- All original 56 questions, 28 flashcards, 10 fictional math exercises, three rehearsal checklists, study planner and F7 branding.
- Google Forms feedback and three GitHub issue templates.
- Browser storage key, existing task, progress and flashcard IDs.

### Limitations
- New learning items are original AI-assisted educational drafts, not formal nursing exam items or faculty-validated content.
- Topic references are general study sources, not individual clinical validation.
- No medical treatment decisions, clinical guidance, accounts or analytics are added.

## 2.1.0 — Community Update

Prepared for release; see GitHub Releases for the actual publication date.

### Added
- Feedback & community page accessible from the navigation, dashboard and footer.
- Existing Google Form linked for voluntary learner feedback; public GitHub issue links for bug reports, content concerns and feature suggestions.
- Question-specific content concern links in practice answer explanations.
- Structured issue templates, contribution guide, community guidelines, security reporting guidance, roadmap and changelog.

### Changed
- Updated the README and in-app version label.
- Added explicit notices about public feedback and privacy.

### Preserved
- F7 logo, green interface, existing 56 questions, 28 flashcards, seven subject categories, mock exams, math exercises, lab checklists and study planner.
- Existing browser-local storage key and saved progress structure.

### Limitations
- Learner feedback uses Google Forms; there is no in-app feedback backend. GitHub issue reports are public. Survey access and identification settings should be verified before inviting learners.
- No new nursing educational content, faculty validation, usage analytics or adoption claims are included in this release.

## 2.0.0 — F7 Launch (2026-12-29)

- Published the branded study workspace, practice questions, flashcards, mock exams, fictional medication math exercises, lab checklists, study planner and local progress tracking.
- Added project documentation and MIT licensing.
