# Ink detection, 2023 to 2026: what worked, what failed, and what is still open

AI disclosure: assembled with Claude Opus 5 under my supervision, from a selection of the
Vesuvius Challenge Discord with copy-paste. The reading and the drafting are the model's. The review, decision
to publish, corrections are mine.

This work come from a request that got no answer on 19 August 2026, in the
`#Ink-detection` thread *Releasing our new 9 um ink-detection models!*, Hari Seldon wrote
[this message](https://discord.com/channels/1079907749569237093/1536076785446428802/1539541948593868890):

> yeah ... a full dissertation on all the failures, methodologies, and successes of the ink
> explorations since day 1 would be pretty useful.
> with all sorts of new people starting in on it, no point in repeating 3 years of mistakes

One minute later he added: *what exactly did he try? or .. in general what is it that you are
referring to?* Nobody replied.

## 0. Ten dates

| date | event | source |
|---|---|---|
| 2023-03 to 06 | Kaggle Ink Detection, on three training fragments and one held out. Ground truth was **infrared photography** of the exposed surface | RICHI, `#Ink-detection` > Creating ink labels, 2024-07-08 |
| 2023-08-05 | Casey Handmer finds the **crackle**, the dried-mud texture visible by eye in the CT of Scroll 1 | blog, cited by Bruniss |
| 2023-10 | First Letters: Luke Farritor, then Youssef Nader | |
| 2024-02 | 2023 Grand Prize awarded. Papyrologists impose a field of view of **64 px or less** | Jordi, `#Ink-detection` > Creating ink labels, 2024-07-10 |
| 2024-06 | Public observation: the GP model produces nothing on Scrolls 2, 3 and 4 | Epsilon, `#Ink-detection` > Training and inference data from different scrolls, 2024-06-18 |
| 2025-05-05 | First Title Prize, 60,000 USD, *On Vices*, PHerc. 172 | `announcement` |
| 2025-11 | Kaggle Surface Detection competition, 100,000 USD | `announcement` |
| 2025-12-21 | Letters found in the new 2.4 um scan of Scroll 4, after eighteen months of failure on the DLS data | `announcement`, and Jordi 2026-08-19 |
| 2026-06-25 | PHerc. 1667 fully extracted and read. New 1M USD Grand Prize | `announcement` |
| 2026-08 | Fourteen 9 um checkpoints released without metrics; audited by KLAVISOP; the team asks for a metric that tracks visual judgement | `#Ink-detection` > All 14 released 9 um ink checkpoints, scored per region |

## 1. What worked, and why

### 1.1 Infrared ground truth, on fragments only

The Kaggle competition was possible because on a **fragment** the surface is exposed and the
ink is visible in infrared. That does not work on a scroll: infrared does not penetrate
(RICHI, `#Ink-detection` > Creating ink labels, 2024-07-08). Hence the chain: infrared,
then labels, then a model, then apply to CT.

The first transfer failure is right there. Models trained on fragments found nothing on
Scroll 1 (Bruniss, 2024-06-21). **Kaggle did not open the scrolls.**

### 1.2 The crackle: a physical signal, found by eye

What unblocked Scroll 1 was Casey Handmer noticing a **texture**, the crackle of dried ink,
visible by eye in the volume. It supplied labels where infrared could not reach.

Three documented limits:

- the crackle **is not the ink**. Bruniss, `#Ink-detection` > Creating ink labels,
  2024-07-07, [message](https://discord.com/channels/1079907749569237093/1259210162288332861/1259625520140914719):

  > crackle is simply the _best_ one we have , but non crackle based ink detection is
  > possible evidenced by the entire fragment ink detection challenge that preceded most
  > of this

  The second half matters as much as the first: ink has been detected without any crackle
  at all, on the Kaggle fragments;
- it is **also present on the neighbouring sheet**. A network looking at layers 12 to 20 will
  pick it up from the wrong sheet (Brett Olsen, 2023-11-21, with a figure);
- the crackle-to-ink correlation **has only ever been observed on Scroll 1** (Jordi,
  2024-07-10), which on its own explains the transfer failure.

### 1.3 The relabelling loop, and a correction to the folklore

A version often repeated, that Youssef annotated the crackle a hundred times, is wrong.
Nobody is quoted saying it; it is folklore, and it is worth dispelling. RICHI, in
`#Ink-detection` > Creating ink labels, 2024-07-08, [message](https://discord.com/channels/1079907749569237093/1259210162288332861/1259914558911545354):

> also, youssef never used the crackle pattern. he did a pretraiing run on the scroll without
> labels and fine tuning on the fragments for his first iteration and then iteratively
> refined the labels of the ink detection without looking at the raw data

And Jordi, same thread, 2024-07-10, [message](https://discord.com/channels/1079907749569237093/1259210162288332861/1260546292262895676), on what the loop actually does:

> The great relabeling procedure has been extending the labels, that are almost always around
> crackles, into the real shape of the ink spots to push the models to get more independent
> of the crack signal and rely more on this very subtle ink one.

**The loop does not learn the crackle. It weans the model off it.**

### 1.4 Changing the scan paid better than changing the model

Jordi, `#Ink-detection` > Releasing our new 9 um ink-detection models!, 2026-08-19 at
09:48, [message](https://discord.com/channels/1079907749569237093/1536076785446428802/1539541660566814750), on Scroll 4:

> youssef tried this on the DLS data of Scroll 4 for 1 years and half, the results arrived
> when we changed the scans and used different models trained on other fragments to
> generalize

anshu231 reported the same effect on 2026-08-06: on matched renders of PHerc. Paris 4, a
letter is legible at 1.1 um and invisible at 2.4 um, while **CNR ranks the two scans the
wrong way round** (2.4 um: 31.8; 1.1 um: 20.8).

**Resolution predicts recoverability. Signal-to-noise does not.**

### 1.5 What is working in 2026: semi-supervised learning

KLAVISOP, 2026-08-17, reported what looks like the real obstacle: the released checkpoints
score **0.99 inside the manually supervised region and 0.68 to 0.84 outside it**. Using the 2.4 um model
as dense pseudo-labels (83 percent coverage instead of 1.7 percent hand-annotated), and
without a single new annotation, that gap of 0.25 comes down to **0.06**.

Bruniss, `#Ink-detection` > All 14 released 9 um ink checkpoints, scored per region,
2026-08-18 at 03:22, [message](https://discord.com/channels/1079907749569237093/1538967697407348797/1539081964496232548):

> I had done a bit of mean-teacher trains with some luck but never pursued it fully , so I'm
> really glad someone ran a semi-supervised experiment on ink. It's always seemed like the
> best fit out of all the model types we have

## 2. Eight approaches that failed

| # | approach | who, when | why it is dead |
|---|---|---|---|
| 1 | Classical image enhancement | prisca79, 06/2024 (22 functions, 5 pipelines); confirmed by Epsilon, Jordi, emel_ryan, Bruniss | *Nothing I tried revealed any ink*. The reason that matters is Epsilon's: **the search space carries no signal of progress**, so you never know whether you are getting closer |
| 2 | MRI / NMR | `MRI` thread, 10/2023 | the ink is not iron-gall; almost no hydrogen is left after carbonisation; a medical scanner resolves about 1 cubic mm, roughly 300x too coarse; magnetic risk (Seth P., EduceLab) |
| 3 | Blind annotation of shapes in noise | Youssef, eighteen months on the Scroll 4 DLS data | Jordi, `#Ink-detection` > Releasing our new 9 um ink-detection models!, 2026-08-19 at 08:05, [message](https://discord.com/channels/1079907749569237093/1536076785446428802/1539515555038503004): *every attempt of annotating sketches that don't resemble a letterform was always a failure*. It is a lottery |
| 4 | Transferring the GP model to other scrolls | 2024 onward | Epsilon, `#Ink-detection` > Training and inference data from different scrolls, 2024-06-18: *as far as I am aware nobody is quite sure what \*exactly\* causes it to fail on other scrolls* [message](https://discord.com/channels/1079907749569237093/1252475653853417502/1252476756259241994). Still open |
| 5 | Palimpsests | josh, 12/2023 | those are parchment, not papyrus |
| 6 | Sovrapposti, a mirrored echo of the ink on the neighbouring wrap | Diego-dcv, 2026-08-06, reports 390,000 pairs | **a negative result with a placebo control**: the apparent signal survived a shuffled pairing, so it belonged to the estimator and not to the physical pair |
| 7 | Large fields of view (512, 1024, 1536 px) | Bruniss, emel_ryan, 2024 | lower loss and smoother renders, **but the letters change**: `c` becomes `o`, `e` becomes `o`. emel_ryan, `#Ink-detection` > Creating ink labels, 2024-07-10, calls it *a significant contributing factor to final grand prize decision* [message](https://discord.com/channels/1079907749569237093/1259210162288332861/1260626347676401798) |
| 8 | Surface relief as an ink signal | this project, 2026-08-22 | no statistical power: a noise floor of **31 um** against an expected effect of 1 to 5 um |

## 3. Six methodological traps, each with a real case

They come back every year, to different people, and each has cost public time.

**T1. Pareidolia.** Saurabh Gupta announced a letter on 2026-06-03 and **retracted it within
the hour** after re-running his CLAHE pipeline **on empty regions**: they produced shapes
just as letter-like. Bruniss, 2026-07-12: *everyone who has worked on this project has
hallucinated letters at some point*.
**The control is always the same: re-run the method unchanged where you know there is
nothing.**

**T2. Label leakage.** fern, 2023-10-15, produced an image of letters that was too clean:
`torch.ImageFolder` had loaded `inklabels.png` as one of the dataset images. Retracted within
the hour. Two and a half years later, Martian published a benchmark that **was measuring its
own 1,766-voxel misalignment**. `#robots`, 2026-08-15, [message](https://discord.com/channels/1079907749569237093/1532151225242620076/1538022501144203265):

> The old gate checked correspondence residual, which measures scatter and never
> constrained position; ours read 8 voxels while the label sat 1766 voxels out.

The correction was published by its own author, against his own earlier post, and it
changed other people's numbers too: *If you scored against the ScrollGT pixel targets
before 2026-08-07, your number was wrong and probably too low.* And in this project, a held-out set separated by filename leaked: 54.8 percent
of supposedly sealed points lay within half a voxel of a fitting input.
**A check that cannot fail checks nothing.** Three independent cases.

**T3. A metric that does not track legibility.** KLAVISOP reported on 2026-08-18: two models differing
only in the labels of one segment; the one with the better balanced accuracy produces
illegible blobs and the other produces readable letters. **AUC ranks the pair correctly,
balanced accuracy at 0.5 does not.** In the same thread, a team member notes that *the
validation metrics don't always agree with what looks better qualitatively, although having a
metric that does would be very useful*. **Still not available.**

**T4. A reference taken from inside the thing being tested.** TAUIL Abd Elilah, 2026-08: a
region of Paris 4 used as the reference for thirteen scrolls; publicly retracted. anshu231,
the same week: an empty region was **a perfectly healthy control of itself** and passed every
gate.

**T5. The depth window, and its jitter.** pscamillo reported on 2026-08-19: five slices looked bad, 58
to 0 across 60 windows. But the jitter of plus or minus two slices was worth 40 percent of
the window. With `max_offset=0`: **60 ties out of 60**. The parameter under suspicion was not
the one being tested.
Jordi's structural reminder: the surface volume spans plus or minus 32 voxels, a sheet about
15. In compressed regions you find four or five sheets inside it, and predictions
superimposing several texts have been observed.

**T6. Confusing density with geometry.** Measured in this project on 2026-08-22: with a
global threshold, a variation of **pure density** moves the estimated boundary and leaks into
the relief at **AUC 0.648**, while the surface itself does not move. This applies to any
snapping or registration done on raw intensity.

## 4. Five open questions, as the team states them

1. **What is the model seeing?** Hari Seldon asked Bruniss on 2026-08-20 *what do you think
   the signal is the model is seeing, if it is invisible to the naked eye?* Bruniss answered:
   *i think its got to be something wrt depressions in the surface or something but i really
   dont know*. Both found gradcam and XAI unsatisfying.
   One thing worth adding: the depression hypothesis **was illustrated in 2023** by Brett
   Olsen, who read a rho in the displacement field of a flat fragment. It is not testable on
   an unrolled scroll at 2.4 um: the noise floor measured in this project is 31 um.
2. **Why does the model fail on the other scrolls?** Asked in 2024, never answered. Bruniss,
   `#speculation`, 2026-07-21 [message](https://discord.com/channels/1079907749569237093/1164719267565027399/1529122230963933216):
   *for segmentation type methods i dont really see an issue with generalization*.
   He did not extend that to ink.
3. **A metric that tracks visual judgement.** Requested by the team on 2026-08-18. Not
   available.
4. **No human ground truth is aligned to the current best geometry.** Martian, opening the
   ScrollGT thread in `#robots` on 2026-07-30 ([thread](https://discord.com/channels/1079907749569237093/1532151225242620076)):

   > The bucket ships surface volumes and model predictions but no human labels aligned to
   > the new geometry, so it's hard to answer "does my model read, or does it reproduce
   > another model?"

   ScrollGT is the attempt to build that reference, by registering the 2023 hand labels onto
   the current geometry. Note that the scores announced in that first post were withdrawn by
   its own author sixteen days later, for the misalignment described in T2 below. The
   question stands; the numbers that came with it did not.
5. **Is there detectable ink without crackle?** Yes on fragments, since Kaggle worked there,
   but nobody has isolated that signal. Epsilon proposed on 2024-07-10 to **remove the
   crackle from the labels** and train on what is left. As far as this archive shows, it was
   never done.

## 5. Two old ideas never followed up

- **Removing the crackle from the labels** to force the subtle signal to be learned
  (Brett Olsen 2023-11-25, Epsilon 2024-07-10). jrudolph's objection: the crackle is also
  visible on the papyrus layer itself.
- **Redoing the tomographic reconstruction on the grid of the unrolled segment**
  (Brett Olsen, 2023-10-15): *Theoretically you could rebuild a grid at the positions needed
  for the unrolled segment and get better local data by redoing the tomographic
  reconstruction at those points specifically*. The raw projections are available. Never
  attempted.

## 6. One number, if you keep only one

**0.99 inside the manual supervision, 0.68 to 0.84 outside it**, as reported by KLAVISOP on
2026-08-17. Not recomputed here.

Three years of work have produced models that read almost perfectly where a human has already
annotated, and barely better than chance where nobody has. **Reading a whole scroll means
reading the surface nobody will annotate.** Everything else, the crackle, the relabelling
loop, the choice of scan, is subordinate to that gap.

## 7. Provenance of every quotation

| speaker | date | where | opening words | link |
|---|---|---|---|---|
| RICHI | 2024-07-08 | `#Ink-detection` > Creating ink labels | also, youssef never used the crackle pattern | [open](https://discord.com/channels/1079907749569237093/1259210162288332861/1259914558911545354) |
| Jordi | 2024-07-10 | `#Ink-detection` > Creating ink labels | The great relabeling procedure has been extending | [open](https://discord.com/channels/1079907749569237093/1259210162288332861/1260546292262895676) |
| emel_ryan | 2024-07-10 | `#Ink-detection` > Creating ink labels | a significant contributing factor to final grand prize | [open](https://discord.com/channels/1079907749569237093/1259210162288332861/1260626347676401798) |
| Epsilon | 2024-06-18 | `#Ink-detection` > Training and inference data from different scrolls | as far as I am aware nobody is quite sure | [open](https://discord.com/channels/1079907749569237093/1252475653853417502/1252476756259241994) |
| Bruniss | 2026-07-21 | `#speculation` | for segmentation type methods i dont really see | [open](https://discord.com/channels/1079907749569237093/1164719267565027399/1529122230963933216) |
| Hari Seldon | 2026-08-19 | `#Ink-detection` > Releasing our new 9 um ink-detection models! | yeah ... a full dissertation on all the failures | [open](https://discord.com/channels/1079907749569237093/1536076785446428802/1539541948593868890) |
| Jordi | 2026-08-19 09:48 | `#Ink-detection` > Releasing our new 9 um ink-detection models! | youssef tried this on the DLS data of Scroll 4 | [open](https://discord.com/channels/1079907749569237093/1536076785446428802/1539541660566814750) |
| Jordi | 2026-08-19 08:05 | `#Ink-detection` > Releasing our new 9 um ink-detection models! | every attempt of annotating sketches that don't resemble | [open](https://discord.com/channels/1079907749569237093/1536076785446428802/1539515555038503004) |
| Bruniss | 2026-08-18 03:22 | `#Ink-detection` > All 14 released 9 um ink checkpoints, scored per region | I had done a bit of mean-teacher trains | [open](https://discord.com/channels/1079907749569237093/1538967697407348797/1539081964496232548) |
| Martian | 2026-08-15 05:12 | `#robots` > ScrollGT held-out ground-truth scoring | The old gate checked correspondence residual, which measures scatter | [open](https://discord.com/channels/1079907749569237093/1532151225242620076/1538022501144203265) |