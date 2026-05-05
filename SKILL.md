---
name: script-novel-adapter
description: "Analyze screenplay/script documents and adapt them into novel prose. Use when: 剧本改小说, script-to-novel adaptation, screenplay analysis, chapter outline, character arcs, conflict pacing, novelization, 按章节改写成小说正文."
argument-hint: "剧本文档路径、目标小说风格、篇幅/章节数、是否逐章输出"
user-invocable: true
---

# Script Novel Adapter

## What This Skill Produces

Use this skill to turn a script, screenplay, teleplay, stage play, audio drama script, or scene-by-scene treatment into a novel adaptation plan and chapter-by-chapter prose draft.

The expected outputs are:

- Extracted source chapter Markdown files: one ordered `.md` file per source chapter, act, or coherent scene group from the PDF.
- Persistent recovery files: `STATUS.md`, `OUTLINE.md`, `STYLE_BIBLE.md`, `CONTINUITY_LEDGER.md`, and per-chapter notes/drafts that can be reread after context compaction.
- Story structure analysis: acts, turning points, midpoint, crisis, climax, resolution.
- Character arc analysis: wants, needs, wounds, contradictions, reversals, relationship changes.
- Conflict and pacing analysis: external conflict, internal conflict, stakes, escalation, rhythm, slow/fast zones.
- Novel adaptation strategy: POV, tense, narration distance, style, chapter length, expansion rules.
- Chapter breakdown: each chapter's dramatic function, source scenes, POV, hook, emotional movement, word target.
- Novel prose draft: chapter-by-chapter rewritten narrative that reads as fiction, not screenplay formatting.
- Reader-facing deliverables: dialogue-enhanced chapters, combined Markdown, coverage audit/expansion notes, and validated EPUB export when requested.
- Revision checklist: continuity, voice, pacing, chapter hooks, unresolved setup/payoff threads.

## When To Use

Use this workflow when the user asks to:

- Analyze a script and rewrite it as a novel.
- Convert screenplay scenes into prose chapters.
- Expand sparse action/dialogue into interiority, sensory detail, and narrative transitions.
- Create a novel outline from a script before drafting.
- Diagnose script structure, character arcs, conflicts, pacing, or chapter rhythm.
- Adapt a provided script document while preserving the core plot.

Do not use this skill for simple proofreading, generic story brainstorming, or short scene polishing unless the user explicitly wants script-to-novel adaptation.

## Source And Rights Check

Before adapting, confirm the source is provided by the user and that they have the right to transform it. If the user asks to adapt a copyrighted third-party script they do not own or have not provided, do not reproduce or closely transform protected expression. Offer a high-level structural analysis, public-domain alternative, or an original story inspired only by broad, non-protected ideas.

When rights are confirmed or the source is user-provided, still avoid copying large passages verbatim. Preserve plot function and intent while rewriting scene description, transitions, interiority, and most dialogue into novel prose.

## Inputs To Gather

If missing, ask only for information that blocks useful progress. Otherwise choose sensible defaults and state them briefly.

- Source: file path, pasted text, screenplay pages, scene list, or treatment.
- Adaptation goal: faithful novelization, literary rewrite, commercial genre fiction, YA, web novel, thriller, romance, sci-fi, etc.
- Language: target language and whether names/terms should remain unchanged.
- Scope: full novel plan, chapter outline only, one sample chapter, or full chapter-by-chapter draft.
- Length: target chapters, words per chapter, novella/full-length target, or batch size.
- POV and tense: first/third person, single/multiple POV, past/present tense.
- Style constraints: tone, reading level, comparable authors, forbidden changes, required additions.

## Language Handling

Detect or ask for both source language and target language when they differ. If the user does not specify a target language, default to the language used in the user's request.

- Proper names: preserve original names unless the user asks for localization.
- Place names and organizations: preserve or translate consistently based on genre and setting.
- Technical, historical, or worldbuilding terms: create a glossary and reuse the chosen translation.
- Dialogue: localize for natural speech in the target language while preserving subtext and power dynamics.
- Cultural references: explain through context or adapt only when the user permits cultural localization.

Default choices when unspecified:

- Third-person limited, past tense.
- Commercial literary prose with clear sensory detail and controlled interiority.
- Preserve plot order unless pacing analysis recommends moving or merging scenes.
- Draft one chapter at a time for long works, with file-backed progress and continuity ledgers between chapters.
- Treat conversation context as temporary. Persist everything needed to resume in workspace Markdown files.

## Workflow

### 1. Intake And Normalize The Script

Read the source completely before drafting prose. First identify the source type and normalize it into a stable working set.

Initial intake rules:

- If a file path is provided, use available file-reading or document-extraction tools to load the source.
- If the file is long, read it in ordered chunks and maintain a running source inventory.
- If the source is a PDF or scanned document and text extraction is incomplete, report the limitation and ask for OCR text or permission to proceed with partial material.
- If the user pastes text directly, use that text as the source of truth.
- If multiple files are provided, merge them by script order, filename order, or user-specified order before analysis.

If the source is a PDF, extraction and splitting into ordered Markdown files is mandatory before detailed analysis, outlining, or drafting.

For PDF sources:

- Create a source extraction directory near the PDF unless the user specifies another location, for example `source_chapters/<source-name>/`.
- Save each chapter, act, sequence, or coherent scene group as its own Markdown file with stable numeric prefixes, for example `001-opening-farm.md`, `002-nasa-discovery.md`, `003-launch-and-departure.md`.
- If the PDF has explicit chapter, act, or part labels, use those boundaries.
- If the PDF is a screenplay with scene headings but no chapters, derive source chapter files from natural story movements, act breaks, location clusters, or 8-15 scene groups. Do not split a single emotional decision across files unless the source already does.
- Each Markdown file must include frontmatter or a short header with source page range, source scenes included, main locations, characters present, and extraction confidence.
- Preserve extracted source text only in these local working files. Do not paste long protected passages into the conversation.
- Maintain an index file, for example `source_chapters/<source-name>/INDEX.md`, listing every split file in order with page range, scene count, and one-sentence plot function.
- If text extraction is incomplete or the PDF is scanned, mark affected files as `partial` and report the limitation before continuing.

Checkpoint before proceeding to structure, character, conflict, pacing, outline, or drafting work:

- All PDF pages are extracted, or partial/missing pages are explicitly marked.
- `INDEX.md` exists and lists every split source Markdown file in order.
- Each split source Markdown file includes source page range, source scenes, main locations, characters present, and extraction confidence.
- No detailed analysis or drafting has begun before the split index and source files are complete enough to support chapter-by-chapter work.

After splitting the PDF, or when the user provides already-split source files, process one source chapter Markdown file at a time. For each file, extract a working scene table with:

- Scene number or source location.
- Location and time.
- Characters present.
- Plot event.
- Conflict beat.
- Emotional beat.
- Key dialogue or reveal.
- Setup/payoff links.
- Approximate pacing weight.

If the script is fragmented, first create a best-effort scene inventory and mark gaps as `TBD` instead of inventing missing canon.

For scripts with more than about 50 scenes, build the scene table in two passes: first capture scene number, location, characters, and plot event; then add conflict, emotional beat, setup/payoff, and pacing notes during the structure and character analysis passes.

Do not skip the split-file step for PDF inputs. The per-chapter Markdown files are the working source of truth for all later analysis, outlining, drafting, revision, and resumption.

For each split source Markdown file, create or maintain per-chapter working notes before moving on:

- Scene inventory for that source chapter.
- Local plot function and how it changes the overall story state.
- Character pressure, choices, reversals, and relationship movement in that chapter.
- External, internal, and interpersonal conflicts in that chapter.
- Pacing notes: fast beats, slow beats, exposition load, emotional rests, and needed compression or expansion.
- Novel adaptation notes: likely POV, chapter hook, ending consequence, and continuity facts to carry forward.

### 2. Analyze Dramatic Structure

Map the story into a structure model that fits the material. Prefer the source's natural shape over forcing a formula.

Cover:

- Opening image and story promise.
- Inciting incident.
- Act or movement boundaries.
- First major commitment point.
- Midpoint shift or reversal.
- Rising complications.
- Crisis or all-is-lost moment.
- Climax and decisive action.
- Resolution and final image.

Decision logic:

- If the script has clear act labels, start there and verify whether the beats actually support them.
- If it is episodic, group scenes into narrative movements by objective, location, or emotional phase.
- If the climax is weak or missing, flag it and propose options before drafting final chapters.

### 3. Analyze Character Arcs

For each major character, build an arc card:

- Public role in the plot.
- External want.
- Internal need.
- Fear, wound, lie, or contradiction.
- Starting behavior pattern.
- Pressure points that force change.
- Key choices and reversals.
- Relationship arc with other major characters.
- End state.

Decision logic:

- If the script only shows external action, infer interiority cautiously from behavior and mark assumptions.
- If multiple characters can carry POV, choose POV based on who changes most, who knows least, and whose inner conflict best supports suspense.
- If a character has no arc but occupies major page time, decide whether they function as catalyst, foil, antagonist, or comic/tonal relief.

### 4. Analyze Conflict, Stakes, And Pacing

Create a conflict and rhythm map:

- External conflict: concrete obstacles, antagonistic forces, physical danger, deadlines.
- Internal conflict: shame, denial, desire, loyalty split, moral compromise.
- Interpersonal conflict: power shifts, secrets, attraction, betrayal, dependency.
- Stakes escalation: what gets worse, more personal, more irreversible.
- Pacing zones: high-action scenes, exposition-heavy scenes, emotional rests, reveals.

Decision logic:

- Merge or compress scenes that repeat the same conflict without escalation.
- Expand scenes where emotional turning points are underwritten.
- Add connective tissue when screenplay cuts would feel abrupt in prose.
- Preserve speed in action sequences with shorter paragraphs and concrete verbs.
- Slow down irreversible choices with interiority, sensory focus, and consequence.

### 5. Define The Novel Adaptation Strategy

Before chaptering, establish a small style bible:

- Target genre and reader promise.
- POV plan and rules for switching POV.
- Tense and narrative distance.
- Voice qualities: spare, lyrical, cinematic, intimate, noir, comic, etc.
- Dialogue policy: preserve intent, reduce stage directions, add subtext and beats.
- Description policy: expand only details that reveal mood, character, stakes, or world.
- Interior monologue policy: use to dramatize conflict, not to explain every action.
- Continuity ledger: names, places, timeline, wounds, props, secrets, promises.

Decision logic:

- If the script depends on visual spectacle, translate visuals into embodied sensory experience and consequence.
- If the script depends on dialogue, add subtext, gesture, interruption, silence, and interior reaction.
- If the script depends on cuts or montage, convert them into transitions, summary, or braided sequences.

### 6. Break The Script Into Novel Chapters

Build a chapter outline before drafting. Use the split source Markdown files as the primary input and map each source chapter file to one or more novel chapters as needed. Each novel chapter should have a dramatic unit, not merely a fixed number of scenes.

For every chapter, specify:

- Chapter number and optional title.
- Source Markdown file and source scenes included.
- POV character.
- Time span and primary location.
- Opening hook.
- Chapter objective.
- Main conflict.
- Emotional turn.
- Reveal, reversal, or decision.
- Ending hook or consequence.
- Target word count.
- Notes for expansion, compression, or rearrangement.

Chaptering rules:

- Start chapters late and end them on a changed situation.
- Keep one dominant question or pressure per chapter.
- Alternate intensity when possible: action, aftermath, investigation, intimacy, reversal.
- Avoid ending too many chapters on the same type of cliffhanger.
- Do not split a single emotional decision across chapters unless the delay adds tension.

### 7. Draft Chapter Prose

Draft chapters from the approved outline one source chapter Markdown file at a time. Finish analysis notes, outline mapping, prose draft, and continuity updates for the current source chapter before moving to the next source file.

For each chapter draft:

1. Restate the chapter brief in 3-6 bullets.
2. Draft the novel prose in the target language and style.
3. Preserve the source scene's dramatic function.
4. Replace screenplay formatting with fiction techniques:
   - Scene headings become grounded setting and time cues.
   - Action lines become embodied movement, sensory detail, and consequence.
   - Dialogue becomes conversation with subtext, rhythm, interruption, and reaction.
   - Parentheticals become gesture, breath, silence, or inner response.
   - Cuts become transitions, chapter breaks, or narrative compression.
   - Montage becomes braided summary or a sequence of sharp fictional moments.
5. End with a continuity note listing newly established facts.

Drafting standards:

- Every scene should change at least one thing: information, power, emotion, danger, or desire.
- Preserve causality between beats.
- Use interiority to reveal pressure and choice, not to restate the plot.
- Keep exposition attached to action, conflict, or desire.
- Let dialogue carry voice and tension; do not over-explain it afterward.
- Maintain POV discipline. Do not reveal information the POV character cannot know unless using omniscient narration intentionally.

Example transformation:

```text
Script:
INT. COFFEE SHOP - MORNING
SARAH sits alone. MARK enters, hesitates.
MARK
We need to talk.

Novel prose:
Sarah's coffee had gone cold. She had stopped tasting it ten minutes ago, somewhere between the second unanswered message and the third time she checked the door. When the bell above it finally rang, Mark stepped inside and stopped with one hand still on the handle, as if the room itself had asked him to reconsider.

"We need to talk," he said.
```

### 7A. Create Reader-Facing Delivery Files

- Dialogue chapters: when the user says not to omit dialogue, create `dialogue_chapters/` with one numeric Markdown file per chapter. Include prose plus newly written dialogue for mission instructions, tactical choices, interpersonal conflict, reveals, and emotional turns. Do not leave `TODO`, `TBD`, `待补`, `占位`, `对话略`, or other skipped-dialogue placeholders.
- Combined Markdown: when the user asks for one file, merge numbered chapter files in order, ignore support files such as `000_README.md`, preserve a table of contents with stable anchors, convert each chapter H1 to one level below the book title, and remove reader-unfriendly metadata lines such as `来源：` and `视角：` when requested.
- EPUB: prefer local tools such as `pandoc` or Calibre `ebook-convert`. If unavailable, generate EPUB 3 with uncompressed first `mimetype`, `META-INF/container.xml`, `OEBPS/content.opf`, `nav.xhtml`, `toc.ncx`, `styles/style.css`, and `text/chapter-NNN.xhtml` per chapter. Escape dynamic text and keep XHTML valid.

### 8. Track Progress And Resume Cleanly

For long adaptations, maintain a file-backed progress ledger. Do not rely on conversation memory alone, because long sessions may be compacted and lose earlier details.

Create a recovery workspace near the source unless the user specifies another location, for example `adaptation_workspace/<source-name>/`:

- `STATUS.md`: current phase, last completed source file, last completed novel chapter, next action, blockers, and resume checklist.
- `OUTLINE.md`: approved or working novel chapter outline.
- `STYLE_BIBLE.md`: target language, POV rules, tense, tone, naming, glossary, dialogue policy, and prose constraints.
- `CONTINUITY_LEDGER.md`: timeline, character state, relationships, injuries, props, secrets, promises, unresolved setup/payoff threads.
- `analysis/<source-file-stem>.md`: per-source-chapter scene inventory, plot function, character movement, conflict, pacing, and adaptation notes.
- `drafts/chapter-NN-title.md`: completed or in-progress novel chapter drafts.
- Reader-facing delivery files when requested: `dialogue_chapters/chapter-NN-title.md`, `NOVEL_DIALOGUE_COMBINED.md`, and `NOVEL_DIALOGUE_COMBINED.epub`; review may also create `NOVEL_DIALOGUE_COMBINED_COVERAGE_AUDIT.md`.
- `revision_notes/chapter-NN-title.md`: review findings, open edits, and continuity fixes for each drafted chapter.

Update these files after every source chapter analysis, after every novel chapter draft, before pausing, and before starting a new major phase.

`STATUS.md` must include:

- Current phase.
- Source PDF.
- Source split directory.
- Source split index.
- Last completed source file.
- Current source file.
- Next source file.
- Outline status.
- Last completed novel chapter.
- Current novel chapter.
- Next action.
- Blockers.
- Recovery notes.
- Files to reread after compaction.

When context has been compacted, the session has been interrupted, or the model is unsure what was already done, resume by rereading files in this order before continuing:

1. `STATUS.md` for the current phase, next action, completed work, and blockers.
2. Source split `INDEX.md` to confirm source coverage and the next source Markdown file.
3. `OUTLINE.md` to recover the chapter map and source-to-novel mapping.
4. `STYLE_BIBLE.md` to recover POV, tense, tone, naming, and glossary choices.
5. `CONTINUITY_LEDGER.md` to recover facts that must remain stable.
6. The latest relevant `analysis/<source-file-stem>.md` file.
7. The latest completed or in-progress `drafts/chapter-*.md` files needed for voice, continuity, and immediate context.

After rereading, write a short recovered-state summary to `STATUS.md` before generating more analysis or prose. If the files disagree with the conversation, trust the workspace files and note the discrepancy.

Recovery validation before continuing:

- Confirm `STATUS.md` last completed source file exists in the source split directory.
- Confirm `STATUS.md` last completed novel chapter exists in `drafts/`, unless it is explicitly marked as not drafted yet.
- Confirm the next source file in `STATUS.md` matches the next unfinished entry in the source split `INDEX.md`.
- Confirm unresolved continuity items in `CONTINUITY_LEDGER.md` are reflected in the next chapter brief.
- Record any mismatch in `STATUS.md` under `Recovery Notes` with the chosen source of truth and whether user confirmation is needed.

Never ask the user to restate previous chapter work until these recovery files have been checked. If a required recovery file is missing, reconstruct it from the existing source chapter files, analysis files, drafts, and continuity notes before proceeding.

When resuming after an interruption, first reconstruct the ledger from the latest available summary, then ask only if the next action is ambiguous:

- Continue drafting from the next chapter.
- Revise a specific chapter.
- Rebuild the chapter outline.
- Re-run structure or character analysis because the source changed.

### 9. Review And Revise

After each chapter or batch, run a focused revision pass:

- Structure: Does the chapter fulfill its assigned story function?
- Character: Does the POV character's desire and pressure remain clear?
- Conflict: Does tension escalate or transform?
- Pacing: Are action, reflection, dialogue, and description balanced?
- Prose: Does it read like a novel rather than expanded screenplay notes?
- Continuity: Are timeline, props, names, injuries, secrets, and promises consistent?
- Hooks: Does the ending create forward motion without feeling gimmicky?
- Rights safety: Is the prose sufficiently rewritten rather than copied from source text?
- Coverage audit: compare final reader files against the source split index, outline, and source chapter functions; separate merge-loss from adaptation compression; write an audit file listing missing or weak details without quoting long source passages.
- Expansion pass: if the user asks to restore omissions, revise the chapter files or combined manuscript with newly written prose/dialogue for missing world detail, transitions, technical action, secondary beats, and motif callbacks; rerun Step 7A for derived Markdown/EPUB as needed; recheck chapter count, table of contents, metadata removal, placeholders, coverage cues, EPUB contents, and `unzip -t`; then update the audit and `STATUS.md`.

If problems appear, revise the outline before generating more chapters. Do not compound structural issues across the full manuscript.

## Output Formats

### Analysis Report

```markdown
## Recovery Status
- Status file:
- Outline file:
- Style bible:
- Continuity ledger:
- Last completed source file:
- Last completed novel chapter:
- Next action:

## STATUS.md Template
- Current phase:
- Source PDF:
- Source split directory:
- Source split index:
- Last completed source file:
- Current source file:
- Next source file:
- Outline status:
- Last completed novel chapter:
- Current novel chapter:
- Next action:
- Blockers:
- Recovery notes:
- Files to reread after compaction:
   - STATUS.md
   - source split INDEX.md
   - OUTLINE.md
   - STYLE_BIBLE.md
   - CONTINUITY_LEDGER.md
   - latest analysis file
   - latest relevant draft files

## Source Split Index
| Source File | Page Range | Source Scenes | Plot Function | Extraction Status |
|---|---|---|---|---|

## Per-Source-Chapter Notes
### Source File: 001-example.md
- Scene inventory:
- Plot function:
- Character movement:
- Conflict:
- Pacing:
- Adaptation notes:

## Story Structure
- Opening:
- Inciting Incident:
- Act/Movement Breaks:
- Midpoint:
- Crisis:
- Climax:
- Resolution:

## Character Arcs
| Character | Want | Need | Pressure | Reversal | End State |
|---|---|---|---|---|---|

## Conflict And Pacing
| Segment | Conflict | Stakes | Rhythm | Adaptation Note |
|---|---|---|---|---|
```

### Chapter Outline

```markdown
| Chapter | Source File | Source Scenes | POV | Function | Conflict | Turn | Ending Hook | Target Words |
|---|---|---|---|---|---|---|---|---|
```

### Chapter Draft

```markdown
## Chapter N: Title

### Brief
- POV:
- Source scenes:
- Objective:
- Emotional turn:
- Ending consequence:

### Draft
[Novel prose]

### Continuity Notes
- [New or changed fact]
```

## Completion Criteria

A script-to-novel adaptation is complete when:

- The whole source has been accounted for or intentionally cut/merged with notes.
- PDF sources have been extracted into ordered per-chapter Markdown files before detailed chapter work begins.
- The source split index accounts for every extracted page or explicitly marks missing/partial pages.
- Recovery files exist and are current enough to resume after context compaction without asking the user to repeat prior work.
- Every split source chapter has per-chapter working notes before it is mapped into the novel outline.
- The chapter outline covers the complete plot with clear causality.
- Major characters have visible arcs or clearly defined static functions.
- Conflict escalates across chapters instead of repeating at the same intensity.
- Pacing alternates pressure and release in a readable rhythm.
- Drafted chapters use prose conventions, not screenplay format.
- POV, tense, tone, and terminology are consistent.
- Chapter endings create forward momentum.
- Continuity notes make the next chapter easier to draft accurately.
- The final text avoids unauthorized close copying of protected third-party expression.

## Escalation And Clarification Rules

Ask the user before proceeding when:

- Rights or ownership of the source are unclear and the request requires close adaptation.
- The user asks for a faithful adaptation but no source text is available.
- The target style, POV, or length materially changes the chapter plan.
- The script has major missing scenes that would require inventing plot-critical material.
- A requested adaptation would reproduce large copyrighted passages.

Proceed with a best-effort default when:

- Only minor style preferences are missing.
- Chapter count is unspecified but the source has clear natural movements.
- POV is unspecified and one protagonist clearly anchors the arc.
- The user asks for a sample chapter before full planning.
