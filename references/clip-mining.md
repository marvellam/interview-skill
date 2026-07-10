# Clip Mining

Use this reference for lectures, livestreams, talks, courses, Q&A, or relatively continuous spoken material that should yield roughly 1-3 minute publishable clips.

## Editorial Objective

Treat a clip as a local reconstruction, not a simple continuous extract.

The source search radius is semantic, not fixed by minutes. A three-minute finished clip may draw from ten or more minutes of nearby material. Select and reorder blocks when that produces a clearer argument or narrative, while preserving every source block exactly and keeping each anchor visible.

Prefer the smallest source range that can support the finished idea, but never preserve chronology at the expense of structure.

## Mine Candidate Topics

Identify local topic zones, then look for a complete, publishable idea rather than isolated金句.

For each candidate, test:

- Can the audience enter the issue quickly?
- Is there a clear claim, question, discovery, or tension?
- Is there enough reason, detail, example, or evidence to support it?
- Does it create a useful change in understanding?
- Can it stand outside the full lecture or livestream without distorting context?
- Is the speaker's credibility visible or inferable from the clip?
- Is there a workable landing rather than an abrupt stop?

Use flexible microstructures such as:

- question -> explanation -> answer;
- claim -> reason -> example -> implication;
- contrast -> evidence -> reframe;
- scene or case -> discovery -> public meaning;
- misconception -> correction -> landing.

Do not require all seven long-form functional positions.

## Default Candidate Delivery

Return about 10 ranked candidates unless the user specifies another number.

For each candidate include:

| Field | Requirement |
|---|---|
| Working title | Accurate, specific, and publishable |
| Thesis | The one idea the clip delivers |
| Why it works | Hook, credibility, tension, evidence, or public relevance |
| Source range | The broader source zone used to find the blocks |
| Estimated finished duration | Prefer timecodes; otherwise label as rough |
| Assembly outline | The proposed functional order, including any reordering |
| Representative source | One or more exact anchored blocks |
| Risk | Missing context, weak landing, repetition, or possible distortion |

Keep the candidate report concise. Do not generate a long diagnostic chapter for every clip.

## Assemble a Clip Draft

When the user selects a candidate or requests direct drafts, output the finished-video order.

```markdown
# {clip title}

- Thesis: {one sentence}
- Source zone: {broader time range or document area}
- Estimated finished duration: {duration}
- Assembly note: {for example, source order A-B-C becomes finished order A-C-B}

## Block 1 | {function}
Source: {exact anchor}
Original source order: {position if useful}

> {exact source text}

## Block 2 | {function}
Source: {exact anchor}
Original source order: {position if useful}

> {exact source text}
```

Allow local reordering such as A-C-B. If an internal cut is needed, split it into separately anchored blocks. Never join the remaining words into an apparently continuous quotation.

## Clip Boundaries

- Do not impose a three-minute or five-minute source window.
- Do not assume the finished order must follow source chronology.
- Avoid unnecessary distant jumps when nearby material can support the same structure.
- Preserve enough context for pronouns, examples, claims, and qualifications to remain truthful.
- If the best hook appears later, it may move forward, provided the new order does not invent causality.

## Clip Quality Check

- Does the first block create a legitimate entry point rather than clickbait disconnected from the argument?
- Does each following block answer, support, deepen, or reframe what came before?
- Does the clip contain one main idea rather than several adjacent topics?
- Can every block be relocated quickly in the source video?
- Would the speaker recognize the assembled meaning as their own?
- Can any block be removed without weakening the clip? If yes, remove it.
