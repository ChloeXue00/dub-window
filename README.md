# Dub Window

Dub Window is a product concept for short-form video creators localizing explainers and tutorials. It puts the translated line, available time, and rendered audio duration in one review view. A 3.2-second narration in a 2.5-second slot would appear as 0.7 seconds over budget.

## Proposed workflow

1. Import a short video and timestamped SRT, then select one target language and an authorized voice.
2. Review the translated segments and flag audio that exceeds its slot. Edit and re-render the affected segment.
3. Approve the revised timing and export the aligned WAV and updated SRT.

The proposed implementation uses React and TypeScript for review, Python for media orchestration, and FFmpeg to measure and assemble audio. The first iteration starts from existing subtitles.

## Validation plan

Run both the current editor-and-subtitle workflow and the proposed review flow on three self-owned clips in one language pair. Measure time to approve an export, remaining overflow, and changes in meaning assessed by a bilingual reviewer.

**Status:** product design and validation plan. A runnable prototype and measured results are pending.
