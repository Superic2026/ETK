# ETK implementation plan

Scope: evolve the existing PWA, preserve English courses, audio and local progress. Energy is a configurable module, not a separate application. No private materials in public GitHub.

| Phase | Deliverable | Acceptance |
|---|---|---|
| 0 | Audio stability and diagnostics | Every word, phrase, example, sentence and commute track has a valid asset; iPhone actual sound and lock-screen tests separately |
| 1 | Generic knowledge modules, stable lesson IDs, catalog, bilingual reader, global search, private local progress | Add module by JSON only; 180 energy titles; open existing lessons; show unavailable honestly; search Chinese/English and exact paragraphs; preserve English data |
| 2 | Content publishing and shared English tools | Daily and on-demand course publishing, deduplication, paragraph/full audio, extraction, unified vocabulary; existing course numbering stable |
| 3 | Private sync and responsive desktop | Authenticated private storage, export/import, conflict-safe sync, no public personal data |
| 4 | Reading and memory | Optional recall, natural re-encounters, related reading, spaced review, distinguish exposure/recognition/recall/application |
| 5 | Import and AI processing | URL/text/file intake, legal source retrieval, bilingual alignment, local Whisper, timed subtitles; explicit processing states |
| 6 | Discussion and knowledge retrieval | Source-linked discussion increments, revisions, semantic and cross-module retrieval, historical answer distinct from new synthesis |
| 7 | Work feedback | Private consented materials, speaker/source verification, evidence-based weekly/monthly reports, supplemental courses rather than replacing main curriculum |

UI: Today, Learning, Listening, Library, Me; one global search; contextual tools, no feature-specific top-level menus. Preserve original text and source; do not infer learning completion from reading. No paid services or new private-data transfers without authorization.

Phase 1 content interface: modules.json array; each module has id, title, total, stages[].lessons[] {day,title}, lessonBase; knowledge-index.json array of published lessons {module,day,title,paragraphs:[{zh,en}],terms:[{en,zh}],sources:[]}. Stable identity module/day. Catalog entries alone are not published lessons. Add new modules via data, not code. For future automated runs read both files, append complete lesson only, avoid duplicate module/day and preserve historical content. Local user state stays in browser until private sync exists.

Current initial status: existing English Day 1–2, Kokoro audio workflow succeeded, publication and physical playback separate. Phase 1 begins with energy directory and local searchable reader. Remaining phases not yet implemented.
