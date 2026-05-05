# Script Novel Adapter Skill

`script-novel-adapter` is a Codex/Claude-style skill for turning a script, screenplay, teleplay, stage play, audio drama script, or scene-by-scene treatment into a structured novel adaptation workflow.

It is designed for long-form adaptation work where the model needs to analyze story structure, preserve continuity, draft chapter-by-chapter prose, create reader-facing files, and recover cleanly after context compaction.

## What It Does

This skill guides the agent through a complete script-to-novel process:

- Extracts and splits long PDF/script sources into ordered Markdown source chapters.
- Analyzes plot structure, character arcs, conflict, pacing, reversals, and chapter rhythm.
- Builds a reusable chapter outline, style bible, and continuity ledger.
- Drafts rewritten novel prose chapter by chapter instead of merely expanding screenplay formatting.
- Creates dialogue-enhanced chapter files when requested.
- Combines chapter files into a single reader-facing Markdown manuscript.
- Produces a coverage audit to compare the final reader draft against the source split and outline.
- Supports an expansion pass to restore missing details, transitions, technical action, motifs, and secondary beats.
- Regenerates derived Markdown/EPUB outputs after revisions and validates the EPUB archive when requested.

## When To Use It

Use this skill when you want to:

- Convert a provided screenplay or script into a Chinese or English novel draft.
- Analyze a script before drafting a chapter outline.
- Preserve source plot function while rewriting scenes into original prose.
- Add interiority, sensory description, transitions, and narrative pacing to script material.
- Keep long adaptation work resumable across multiple sessions.
- Audit whether a combined manuscript lost source details during merge or compression.

It is not intended for simple proofreading, generic writing prompts, or short scene polishing unless the task is specifically script-to-novel adaptation.

## Installation

Clone this repository into your Codex skills directory:

```bash
mkdir -p .codex/skills
git clone https://github.com/sun510001/script-novel-adapter-skill.git .codex/skills/script-novel-adapter
```

The skill definition lives in [SKILL.md](SKILL.md).

## Usage

Invoke the skill with a source file path and the desired adaptation task:

```text
/script-novel-adapter /path/to/screenplay.pdf，先分析剧情结构、人物弧光、冲突和节奏，然后拆成中文小说章节大纲
```

Example follow-up requests:

```text
/script-novel-adapter 根据 source_chapters/example 和 novel_adaptation/example 再建一个文档，将剧本转为小说
```

```text
再开一个文件夹，将小说和对话都加上，不要省略对话。每章节建立一个 markdown 文件
```

```text
核对最终合并稿和原始来源，有没有删减的部分；如果有，将删减的细节补写进去并刷新 EPUB
```

## Typical Outputs

For a source named `example.pdf`, the workflow usually creates files like:

```text
source_chapters/example/
  INDEX.md
  001-*.md
  002-*.md

novel_adaptation/example/
  STATUS.md
  ANALYSIS.md
  OUTLINE.md
  STYLE_BIBLE.md
  CONTINUITY_LEDGER.md
  NOVEL_DRAFT.md
  dialogue_chapters/
    000_README.md
    chapter-01-*.md
  NOVEL_DIALOGUE_COMBINED.md
  NOVEL_DIALOGUE_COMBINED_COVERAGE_AUDIT.md
  NOVEL_DIALOGUE_COMBINED.epub
```

## Workflow Summary

1. Intake the source and confirm rights/scope.
2. Extract PDF/script text into stable source Markdown files.
3. Analyze structure, character arcs, conflict, and pacing.
4. Build a chapter outline and source-to-novel mapping.
5. Define style rules, terminology, POV, tense, and dialogue policy.
6. Draft novel chapters with continuity tracking.
7. Create reader-facing delivery files such as per-chapter Markdown, combined Markdown, and EPUB.
8. Maintain `STATUS.md` and recovery files so the project can resume after interruption.
9. Review coverage, revise weak sections, restore omitted details, and regenerate derived deliverables.

## Rights And Safety

The skill assumes the user provides the source material or has the right to transform it. Even when a source is provided, the workflow avoids copying long protected passages verbatim. It preserves plot function and dramatic intent while rewriting narration, transitions, interiority, and most dialogue into original prose.

If rights are unclear, use the skill for high-level structural analysis or an original work inspired only by broad, non-protected ideas.

## Recovery Design

Long adaptations can exceed a single model context. This skill requires persistent workspace files such as `STATUS.md`, `OUTLINE.md`, `STYLE_BIBLE.md`, and `CONTINUITY_LEDGER.md` so future sessions can resume from the files instead of asking the user to restate prior work.

When in doubt, the workspace files are treated as the source of truth.