# One Formula, Same Face: A Reusable AI Image Recipe

[![Bounty](https://make.fun/badge/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631.svg)](https://make.fun/bounty/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631)
[![Rank](https://make.fun/badge/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631/kampungamanah/same-face-b22/rank.svg)](https://make.fun/bounty/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631)
[![Reward](https://make.fun/badge/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631/kampungamanah/same-face-b22/reward.svg)](https://make.fun/bounty/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631)

Most "same character" prompts fail for a boring reason: the writer
re-describes the face from memory in every scene, so each render gets a
slightly different person. This entry removes that freedom. The formula
splits a prompt into two frozen blocks and four changeable slots, and
the rule is mechanical — the frozen blocks are pasted verbatim, in the
same order, at the front of every prompt in the set.

## How the slots work

**`[FACE]` — frozen.** One named character (Mira, 28) described only by
features a reader can check on a render: oval face shape, wide-set
almond eyes with the gap pinned to one eye-width, straight thick brows,
a straight nose, a full lower lip, a mole on the left cheek as a
landmark, a centre-part hairline, and warm-olive skin with fine pores.
The mole and the measured eye-gap are the two anchors that make drift
visible at a glance instead of arguable.

**`[STYLE+LIGHT]` — frozen.** The medium (35mm editorial photo), the
palette (teal-amber), the texture (fine grain), the key light (soft,
camera-left at 45°), a faint rim from the right, the colour temperature
(3800K warm), and the contrast (low) are all pinned in repeatable words,
with neon and plastic skin explicitly banned. Because this block never
changes, a rooftop at dusk and a night market still come back graded
like frames from the same shoot.

**`[POSE]`, `[WARDROBE]`, `[CAMERA]`, `[SCENE]` — the only slots you
touch.** Each ships with a safe default (3/4 turn with eyes to lens,
cream knit, 50mm waist-up) so a stranger can run the template unchanged
and succeed, then vary one slot at a time. Wardrobe deliberately sits
*after* the face block: clothing words inside the face description are
what cause outfit bleed, where a jacket's colour or a scarf's shape
starts rewriting the person wearing it.

**Reuse.** A new character means rewriting `[FACE]` once and keeping
everything else — template order, style, light, seed habit, and the
checklist all carry over. The example carries Mira through a café, a
rooftop, and a night market to show the lock holding while pose,
wardrobe, and scene all change around it.

**The checklist** is written as pass/fail questions with a reroll rule:
mole and eye-gap exact (no drift), eyes matched, age reading 26–30,
shadows falling right at 3800K, no palette creep, grain fine with real
skin, hands showing five fingers. The FIX line pairs each common
failure with its repair — repeat the mole/gap wording and raise face
weight for drift, add "28, faint smile lines" for age shift, and move
wardrobe back after the face block for outfit bleed.

## The entry

The program writes this 984-character formula to `/output/entry.txt`
(the kit's gate allows 1–1000 UTF-8 characters; the entry is also kept
under 1000 UTF-8 bytes so it passes under either counting):

```text
SAME FACE: paste 1+2 verbatim; change only 3's slots.
1 FACE[Mira,28]: oval face; wide-set almond brown eyes (gap=1 eye-width); straight thick brows; straight nose; full lower lip; mole left cheek; centre-part black shoulder hair; warm-olive skin, fine pores.
2 STYLE+LIGHT: 35mm editorial photo; teal-amber palette; fine grain; soft key left 45°, faint rim right; 3800K warm; low contrast; no neon/plastic.
3 TEMPLATE:[FACE]+[STYLE+LIGHT]+[POSE=3/4,eyes to lens]+[WARDROBE=cream knit]+[CAMERA=50mm,waist-up]+[SCENE]; reuse seed; new person=swap FACE only.
4 MIRA×3:a)café,cream knit,cup;b)rooftop dusk,denim jacket,windy hair;c)night market,rust scarf,lanterns—all keep mole/gap/hairline,left key,teal-amber.
5 CHECK(fail=reroll):mole+gap exact(no drift)?eyes matched,age 26-30?shadows right,3800K?no palette creep?grain fine,skin real?hands 5 fingers?
FIX:drift→repeat mole/gap,raise face weight;age shift→add '28,faint smile lines';outfit bleed→wardrobe after FACE,never inside it.
```

## Run it

Requires Node 22.18 or later (the grader runs Node 22.23.4; on Node
22.6–22.17 use `node --experimental-strip-types main.ts`).

```bash
node main.ts
```

This prints the formula, writes it to `/output/entry.txt` (falling back
to `./output/entry.txt` when `/output` is not writable), and reports the
character and byte counts. The program refuses to write anything if the
entry falls outside the 1–1000 character gate, exceeds 1000 UTF-8
bytes, is blank, or loses any required section (FACE, STYLE+LIGHT,
TEMPLATE, the three scenes, CHECK, FIX).

## License

MIT — see [LICENSE](LICENSE).
