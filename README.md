<p align="center">
  <img src="./logo.png" alt="F7 NursePrep Hub logo" width="240">
</p>

# NursePrep Hub

**A free, open-source study companion for nursing students.**

NursePrep Hub brings practice quizzes, active-recall flashcards, medication-math exercises, lab rehearsal checklists, a personal study planner, and a fictional clinical learning centre together in a single browser-based workspace.

[Launch NursePrep Hub](https://funbex7.github.io/nurseprep-hub/) · [Report an issue or suggest a feature](https://github.com/Funbex7/nurseprep-hub/issues/new/choose) · [Learner feedback](https://docs.google.com/forms/d/e/1FAIpQLSdbhGv55X2F2gbx09E719nrOhZLXQlHOGsT8MeIjxGPMgZ3QA/viewform)

## Why this project exists

As a Practical Nursing student at Mohawk College with a background in Human Nutrition and Dietetics, I wanted a more organized and accessible way to study across nursing subjects. NursePrep Hub was started to help students practise independently, identify learning gaps, and develop consistent study habits without needing a paid subscription.

The project is at an early stage. Its goal is to grow through real student feedback, careful content review, and open-source contributions.

## Features — Version 2.6.0 — Learning Studio

| Feature | What's available |
| --- | --- |
| Student dashboard | Editorial bento layout with emerald branding, midnight theme, resource search, personalized greeting, daily practice, goals, real seven-day activity and study shortcuts |
| 3D Anatomy Studio | 20 colourful schematic 3D scenes and 116 selectable structure entries, searchable catalog, rotation, zoom, isolation, location/function cards, two recall modes and local mastery tracking |
| Simulation suite | Four fictional bedside scenarios with patient chart, static monitor, three decisions each and a saved debrief |
| Interactive anatomy laboratory | 20 schematic fixed-view plates with three orientations each, 116 selectable entries, labels, search, isolation, identification quizzes, shared progress and 12 original reference atlas views |
| Question bank | 200 original practice questions with optional hints, instant feedback and explanations |
| Mock exams | Shuffled questions, customizable question counts and end-of-session answer review |
| Flashcards | 100 active-recall cards with topic filters and mastery tracking |
| Medication math | 30 fictional arithmetic exercises with worked solutions |
| Practicum and lab | Ten general rehearsal checklists |
| Study planner | Personal tasks, deadlines and completion tracking |
| Progress | Subject-level accuracy, recent results and JSON export |
| Bookmarks | Save questions in practice or exams, review saved questions and retry missed questions after a session |
| Display | Light and dark mode with locally saved preferences and improved mobile navigation |
| Clinical cases | 20 fictional cases across varied nursing learning contexts; 40 interactive reasoning questions |
| Virtual skills examiner | Ten knowledge-check stations, optional five-minute rehearsal timer and self-reflection log; does not observe or certify skills |
| SBAR practice | Four-section fictional handover drafts and downloadable text exports |
| Care plan builder | Six guided fields for fictional educational drafts, local saving and export |
| Terminology | 50 searchable clinical terms with review tracking |
| Daily challenge | One scored case per local calendar date; cases cycle through the bank |
| Clinical progress | Separate practice accuracy, reviewed terms, draft and reflection counts, daily completion and streak |
| Premium workspace | Emerald theme, progress ring, responsive cards and immersive dashboard |
| Anatomy lab | Twelve selectable two-dimensional atlas views covering eleven body systems, key structures and twelve knowledge checks |
| Virtual patient monitor and chart | Four fictional charts, static sample observations and laboratory values, background and locally saved practice notes |
| Focus studio | Optional preferred name, adjustable daily learning target, one exam countdown and adjustable focus/break timer |
| Spaced repetition | Recall ratings and scheduled review of all 100 existing flashcards; classic cards remain available |
| Learning journey | XP and levels calculated from recorded study activity, eight achievement criteria and reviewed anatomy/checklist activity |
| Community | Dashboard and navigation feedback links, structured GitHub issue templates and question-specific content reporting |

### Study subjects

- Anatomy and Physiology
- Nursing Foundations
- Therapeutic Communication
- Professional Practice
- Health Assessment
- Pharmacology Basics
- Practicum and Lab
- Infection Prevention and Patient Safety
- Nutrition, Fluids & Electrolytes — nursing-focused assessment, intake and output, swallowing, electrolyte fundamentals and patient safety.
- Mental Health Nursing

The subject groupings are general learning categories, not an official college curriculum.

## Getting started

Visit the [live application](https://funbex7.github.io/nurseprep-hub/) in a modern browser on a computer or mobile device. No installation, account or payment is required.

For local use or development:

1. Clone this repository or download it as a ZIP file.
2. Open `index.html` in a modern browser.
3. Start a quiz, review flashcards, or create a study checklist.

To clone the project:

```bash
git clone https://github.com/Funbex7/nurseprep-hub.git
cd nurseprep-hub
```

## Technology

- HTML5
- CSS
- Vanilla JavaScript
- Browser localStorage for device-local progress and tasks
- GitHub Pages for static hosting

There is no backend, account system, build step, external analytics integration, or API key required in the current version.

## Testing the Immersive Learning update

Local simulated JavaScript checks verified item counts and unique IDs, preservation of the original content and saved data structure, theme changes, bookmarks and saved-question practice, missed-question review, 200-question exam completion, and navigation/community links. Clinical module checks also verified scoring, saving SBAR and care-plan drafts, recording a skills reflection, terminology review, daily completion, navigation and progress after reload. Immersive tests also verified selectable atlas views, anatomy results, fictional chart note storage, review scheduling, profile and exam-date storage, timer start/pause/completion, XP and reload persistence. These checks use a simulated browser environment and do not establish browser layout, clinical validity or accessibility compliance.

Before publishing, check on desktop and mobile:
- Switch to dark mode and reload; then switch back to light mode.
- Bookmark a question, open Bookmarks and practise the saved question.
- Open a mock exam, complete a short session and retry missed questions.
- Test a flashcard, a math exercise and a lab rehearsal checklist.
- Complete a clinical case and a skills knowledge check. Save and reopen a fictional SBAR draft and a care plan. Mark a term reviewed. Complete the daily challenge once and verify the result in Clinical progress.
- Explore an atlas view, open the full image, complete a knowledge check and review a fictional patient chart. Test a practice note, review rating, study goal, countdown and focus timer. Verify saved progress across a reload. Confirm readable layouts and scrollable navigation on your phone.
- Verify the community Google Form and all three GitHub templates.
- Check narrow-screen layouts, readable text, keyboard focus and accessible controls.

## Screenshots

The [live application](https://funbex7.github.io/nurseprep-hub/) is available to explore. Screenshots of the dashboard, quizzes, flashcards and mobile layout will be added after visual testing.

## Educational references

The expanded questions and flashcards are original AI-assisted educational drafts. They are not reviewed by qualified nursing faculty; topic-level resources below support further study, not item-by-item validation. Original questions and learning activities are informed by:

- [OpenStax — Anatomy and Physiology 2e](https://openstax.org/books/anatomy-and-physiology-2e/pages/1-2-structural-organization-of-the-human-body)
- [College of Nurses of Ontario — Code of Conduct](https://cno.org/assets/cno/documents/standard-and-learning/practice-standards/49040_code-of-conduct.pdf)
- [Open RN — Nursing Skills: Math Calculations](https://www.ncbi.nlm.nih.gov/books/NBK596732/)

Additional references for the expanded learning bank:
- [Open RN, Nursing Fundamentals, 2e (2024)](https://www.ncbi.nlm.nih.gov/books/NBK610815/), including nursing process, communication and nutrition.
- [Open RN, Nursing Fundamentals — Fluids and Electrolytes](https://www.ncbi.nlm.nih.gov/books/NBK610839/) and [Nutrition](https://www.ncbi.nlm.nih.gov/books/NBK610830/).
- [Open RN, Nursing Skills, 2e (2023)](https://www.ncbi.nlm.nih.gov/books/NBK596735/), including assessment and asepsis.
- [Open RN, Nursing Pharmacology, 2e (2023)](https://www.ncbi.nlm.nih.gov/books/NBK595000/).
- [Open RN, Mental Health and Community Concepts, 2e](https://www.ncbi.nlm.nih.gov/books/NBK616993/).
- [Public Health Agency of Canada — Routine Practices and Additional Precautions](https://www.canada.ca/en/public-health/services/publications/diseases-conditions/routine-practices-precautions-healthcare-associated-infections/part-b.html).
- The Open RN texts are open educational resources, and the original study items are not copied exam questions. U.S. nursing references are used for general educational concepts; Ontario professional practice is guided by current CNO standards and local policies.

## Clinical Intelligence: educational boundaries

All new cases use invented people and findings. The virtual examiner cannot observe technique, perform clinical assessment or certify competency. SBAR and care plans are learner-written drafts with structural prompts, not automatically validated clinical recommendations. Score calculations are formative only. The app does not provide individualized diagnosis, medication advice or treatment decisions. Use your faculty-approved rubric and qualified supervision.

Clinical activity, rehearsal reflections, reviewed terms and drafts are stored in the same local browser storage record as the original study features. Export progress includes these fields. Clinical progress has a separate reset control. Never enter real patient information or personally identifiable clinical details, even locally. The daily case rotates through the 20-case bank using the device's local date.

General learning references:
- [Open RN Nursing Fundamentals, 2e](https://www.ncbi.nlm.nih.gov/books/NBK610815/)
- [AHRQ TeamSTEPPS: SBAR](https://www.ahrq.gov/teamstepps-program/curriculum/communication/tools/sbar.html)
- [College of Nurses of Ontario: Documentation](https://www.cno.org/Assets/CNO/Documents/Standard-and-Learning/Practice-Standards/41001_documentation.pdf)

The sources support general educational concepts; this content remains an AI-assisted draft requiring independent qualified review. No clinical validation, official exam endorsement or clinical competency certification is claimed.

## Immersive Learning: local activity and image credit

Personal preferences, daily activity, review schedule, anatomy practice, fictional chart notes and timer state are saved on the same device in the existing browser storage record. Daily learning activity starts being counted in v2.4.0, while XP uses previously recorded quiz and clinical progress as well. Completed focus sessions are tracked using the device clock; no background notifications are guaranteed. All progress, including immersive data, is included in the existing JSON export. XP is a motivational study measure, not a grade or clinical competency credential.

The atlas image is bundled locally: [Organ Systems I&II.png](https://commons.wikimedia.org/wiki/File:Organ_Systems_I%26II.png), by RWhitwam, based on Connexions figures, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The 960-pixel preview is shown in individually cropped views using CSS; the image asset is not covered by the repository's MIT license. All other project licensing remains unchanged. Learn from [OpenStax Anatomy and Physiology 2e — organ systems](https://openstax.org/books/anatomy-and-physiology-2e/pages/1-2-structural-organization-of-the-human-body). The atlas is a 2D learning reference, not an interactive 3D anatomical model.

The fictional patient monitor uses static made-up values and a decorative waveform. These are not observations from a patient, real-time measurements, diagnostic interpretation or treatment instructions. All new learning content still requires qualified educator review before being promoted as validated clinical instruction.

## Community and feedback

After trying the app, [share learner feedback](https://docs.google.com/forms/d/e/1FAIpQLSdbhGv55X2F2gbx09E719nrOhZLXQlHOGsT8MeIjxGPMgZ3QA/viewform), [report a bug](https://github.com/Funbex7/nurseprep-hub/issues/new?template=bug-report.md), [flag a content concern](https://github.com/Funbex7/nurseprep-hub/issues/new?template=content-correction.md), or [suggest a feature](https://github.com/Funbex7/nurseprep-hub/issues/new?template=feature-request.md).

Learner feedback is collected through the voluntary Google Form linked above. Bug reports, content concerns and feature requests use public GitHub issues, which generally require a GitHub account. Do not include private information or patient data. Be honest about which features you actually tested. No learner feedback or adoption metrics are claimed until collected.

Read the [contribution guide](CONTRIBUTING.md), [community guidelines](CODE_OF_CONDUCT.md), [roadmap](ROADMAP.md), [changelog](CHANGELOG.md), and [security reporting guidance](SECURITY.md).

## Privacy and educational limitations

Study progress, tasks, bookmarked question IDs and display preferences are stored locally in the user's browser. The existing storage key and original card indices were preserved to keep progress from earlier versions. Clearing browser storage may remove them. Do not enter personal health information, patient identifiers or confidential clinical information. The community links open Google Forms or GitHub; your local study history is not automatically sent. Google Form responses are available to the form owner, while GitHub issues are public. Each service has its own privacy practices.

NursePrep Hub is an independent educational project. It is not affiliated with Mohawk College or the College of Nurses of Ontario. Materials have not been formally validated by nursing faculty. The app is not a substitute for official course materials, professional clinical guidance, or instructor-supervised competency assessment. Medication-math examples are fictional and must not be used for real patient care.

## License

The project is released under the [MIT License](LICENSE).

## Maintainer

**Oluwafunbi Imafojie** ([@Funbex7](https://github.com/Funbex7))  
Practical Nursing student and creator of NursePrep Hub, with AI-assisted software development and documentation.

Made for nursing learners, with the goal of making consistent, accessible study easier.

## Visual Experience (2.4.1)

The learning dashboard uses the existing F7 logo and two locally bundled training-lab images. Anatomy is an interactive **2D** atlas with approximate landmarks and zoom; structures not visible at the atlas scale are explained in the detail list. It is not a rotatable 3D model. The simulation suite combines four existing fictional chart records with new multi-step communication, observation and documentation decisions. Results use the same local clinical history and local XP calculation. Values and visual traces are static teaching examples, never diagnostic data. No real patient information should be entered. Content has not been independently validated by nursing faculty.

### Additional image credits

- `learning-room.jpg`: [Germanna's Virtual Hospital student with human simulator](https://commons.wikimedia.org/wiki/File:Germanna%27s_Virtual_Hospital_student_with_human_simulator_(8529864916).jpg), Germanna CC, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). Wikimedia 960-pixel preview, displayed using CSS crops and overlays.
- `clinical-room.jpg`: [SimLabRoom-1.jpg](https://commons.wikimedia.org/wiki/File:SimLabRoom-1.jpg), Monirb, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Wikimedia 960-pixel preview, displayed using CSS crops and overlays. Training mannequins, not real or fictional case patients. The image remains under its original license; no institutional endorsement implied.
- Atlas attribution and CC BY-SA 4.0 remain as above. Code remains MIT-licensed.

### Upgrade
Replace the same-named root files and add the two JPEG files. Leave the existing `logo.png`, MIT license, community files and issue templates in place. No change to the local-storage key or existing question IDs. Local JavaScript regression checks passed; the deployed appearance still needs a desktop/mobile browser check.

## Anatomy Mastery (2.5.1)

- 20 original 3D scenes: organ overview, skeleton, heart and great vessels, lungs and airways, urinary system, brain and spinal cord, digestive organs, cardiac chamber map, airway and alveoli, renal interior, endocrine glands, lymphatic system, skin layers, eye, ear, ovarian reproductive anatomy, testicular reproductive anatomy, muscles, accessory digestive organs and brain lobes.
- 116 selectable structure entries (including organs, tissues, regions and structures repeated across views). Search by name, location or model; filter by body system; view location, function and nursing-learning relevance with study references.
- Mark structures learned or save them for review, practise function recall or identification of isolated 3D structures, and view locally stored recall results.
- Walk through four guided pathways (blood flow, air, urine and digestion). A placement study path on the dashboard links anatomy, lab rehearsal, communication and clinical simulation.
- Content is independently produced for learning, not an official Semester 2 syllabus, clinical procedure guide or competency assessment.
- Drag/touch rotation, tilt and zoom buttons, wheel zoom, selectable structures, isolated-structure view, reset and keyboard controls. The model is rendered from procedural 3D triangle geometry using browser Canvas 2D; it is not a set of pre-rendered images. No external model service, WebGL library or account required.
- Models are deliberately stylized, approximate, colour-coded educational illustrations, not medical-grade anatomy, scan data or a faculty-validated atlas. Some structures and internal detail are omitted, proportions are schematic, and colours are for identification rather than tissue appearance. The existing detailed 2D atlas and quizzes remain available.
- Anatomical study references: [OpenStax Anatomy and Physiology 2e](https://openstax.org/books/anatomy-and-physiology-2e/pages/1-introduction), [anatomical terminology](https://openstax.org/books/anatomy-and-physiology-2e/pages/1-6-anatomical-terminology), [heart](https://openstax.org/books/anatomy-and-physiology-2e/pages/19-introduction), [digestive system](https://openstax.org/books/anatomy-and-physiology-2e/pages/23-1-overview-of-the-digestive-system).
- Dashboard shows real local learning counts, last seven days of recorded daily activity, current goal and upcoming exam countdown. No fabricated activity, enrollment or usage metrics.
- The existing nurseprep-v2 storage key, question IDs, logo and all study features are retained. Previous progress stays on the same browser and device.
- Local JavaScript regression checks, simulated Canvas drawing and input checks passed. Browser layout and actual touch performance still require live deployment testing.

To upgrade, upload the seven root files in the release ZIP to the repository. Keep the existing logo, license and community files in place.


## Smooth Anatomy (2.5.2)

- Graphics-accelerated WebGL rendering of the original full-detail mesh where supported, with cached vertex buffers and depth testing. No external dependencies.
- Canvas fallback with fewer triangles while dragging or scrolling, restored full detail after interaction, coalesced frame updates, refined input sensitivity and pointer-capture handling.
- All 20 models, 116 selectable structure entries, academic tools, branding and existing local storage are unchanged.
- Automated interaction and regression checks passed; vertex and fragment shaders compiled and linked in a local OpenGL ES test. Actual browser/device frame rates remain to be verified. The models remain simplified educational geometry.

Upgrade: replace the three same-named root files in the patch ZIP. Keep the existing images, logo, license and other community files.

## Learning Studio (2.6.0)

- New editorial dashboard with emerald, sage and subtle gold accents in light mode, a midnight clinical palette in dark mode, a grouped sidebar, compact responsive navigation, personalized greeting and countdown.
- Search actual navigation pages, nursing subjects and anatomy structure entries; select a result to open its tool.
- Daily practice draws a deterministic question from the existing 200-question bank. Responses are logged separately from completed quiz-session accuracy and credited toward the local goal only once per day.
- Dashboard displays actual stored progress: completed quizzes, questions answered, learned flashcards, simulation attempts, daily goals, study-plan tasks, XP and seven-day activity. No demonstration metrics or simulated learner accounts.
- Expanded 2D lab provides 20 fixed-view schematic plates, each with front, rear and lateral orientations (60 views); the 116 selectable structure entries are shared with the 3D lab. Tap the plate, use numbered visible landmarks or the accessible list, hide labels, isolate details, zoom, search by system and take identification quizzes.
- Both labs share learned structures, saved structures, recall activity and the existing local-storage key. Switch directly to the matching model and selected structure. Original 12 reference-atlas views and quizzes remain available via the 2D lab.
- Preserved the WebGL rendering pipeline and adaptive Canvas fallback from 2.5.2, as well as all earlier study tools, community feedback, images and existing logo.
- 2D expanded plates are fixed orthographic projections of the same simplified original geometry as the 3D models. Front/rear/side orientations are schematic; close-up cutaway plates are illustrative, not anatomical scans. Some structures are obscured depending on view and can be selected from the list and isolated. Content remains an independent study aid, not clinical guidance or a validated atlas.
- `dashboard-anatomy.png` is an AI-generated decorative anatomy illustration for the dashboard, not a source of anatomical labels, clinical facts or a validated model. The existing licensed training photographs and reference atlas retain their credits above.
- Automated regression, state persistence and geometry tests were run locally. Actual browser appearance, live deployment and touch/frame-rate performance still require verification.

### Upgrade from 2.5.1 or 2.5.2
Upload the eight root files in the release ZIP. Keep your existing `logo.png`, license, community documentation and issue templates in place. The local storage schema is backward-compatible with the earlier progress data on the same browser/device.
