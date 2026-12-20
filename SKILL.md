---
name: persona-consistency-check
description: Check that an AI persona/presenter asset stays the same person, usable for its intended shots, across images, variants, and generated clips. Use when curating preset presenters, digital-human likenesses, or multi-angle reference sets for video generation.
---

# Persona Consistency Check

Generation creates a persona; this skill verifies it. A presenter asset is only useful if it is recognisably the same person in every variant and physically usable for the shots it will be asked to perform.

## What to check

### 1. Identity stability
- Same face across all variants (outfits, backgrounds, crops): bone structure, eye spacing, nose/mouth shape, distinguishing marks. "Similar-looking model" is a fail — viewers notice identity drift before they notice anything else.
- Age, gender presentation, and build consistent with the persona's stated profile; no variant that reads ten years older or younger.
- Hair and styling may change by design; identity-bearing features may not.

### 2. Shot usability
- For speaking/voiceover use: front-facing, mouth clearly visible and unobstructed. Side-profile or three-quarter shots with a hidden mouth are unusable for lip-driven generation — reject them for that purpose even if they look good.
- Full-body assets: complete figure in frame, natural proportions, hands and feet intact and plausible.
- Resolution and sharpness sufficient for the delivery size; no upscaled blur passed off as detail.

### 3. Multi-angle reference sets
- When a persona needs several angles (front, left/right turn, head up/down), collect them as one asset set from the same session/source, then select the clearest frames per angle.
- Check cross-angle identity: the profile must plausibly belong to the front face.
- Label each angle; generation should pick references by required shot, not at random.

### 4. Set-level curation
- A preset library should span its intended audience deliberately (age bands, styles, temperaments) with no near-duplicate personas and no filler added to reach a round count.
- Every persona in the set passes the same checks; one weak asset undermines trust in the whole library.
- Trend/style direction is a product decision — record it, then check each asset against it, instead of drifting asset by asset.

### 5. Rights and provenance
- Preset personas must be generated, non-existent people, or fully licensed likenesses — never scraped photos of real people.
- User-supplied likeness/voice: require an explicit "this is me or I am authorised" confirmation before saving or using it; unconfirmed assets are not usable for generation.
- Keep provenance per asset: source, generation date, licence/consent status.

## Workflow

1. State the persona profile and intended shots before checking.
2. Inspect every variant at full size, side by side with the reference.
3. Score identity / usability / quality separately; any identity fail rejects the variant regardless of beauty.
4. For sets, do a final wall check: all personas together, looking for duplicates, drift, and gaps.
5. Record pass/reject with reasons; regenerate rejects rather than padding the set.

## Anti-patterns

- Approving variants one at a time without side-by-side identity comparison.
- Keeping a beautiful side-profile shot for a speaking role.
- Padding a library to a round number with weaker assets.
- Mixing user-uploaded real likenesses into a preset library.
- Checking stills only, when the asset will be judged in motion — spot-check generated clips too.

## Output

Per asset: pass/reject, identity/usability/quality notes, usable shot types, provenance. Per set: coverage map and duplicate/gap list.
