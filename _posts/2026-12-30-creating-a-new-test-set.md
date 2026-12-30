---
layout: post
title: "Creating a new test set"
date: 2026-12-30 07:50:32 +0100
categories: capstone
---

<!--
Sources (plan repository, plans/05_delta-probed-ir-pipeline, as of commit 15628bdb, 30 December 2026):
GoalGathering/notes/PreRegistration_2026-12-20_Definitive_Split.md
    "Why a new split"       set a 8 molecules, set b 30; 38 test molecules in 7 ring systems against 46 in the pool;
                            one test molecule with a ring heteroatom against 42 % of the pool; every carried version
                            selected on sets a and b
    "The rule of the split" 25 heavy atoms; ring systems that at most 30 molecules hold; 30 %, 20 %, 10 %; nine ring
                            systems never drawn; sha256 of the frozen files
    "The rule of the read"  2.00 cm-1 per kind of vibration; 30 molecules; each test set read once
    "What a reader must be told"
    Amendment 3             five cells under 30: 15, 16, 22 (known ring), 22, 15 (new ring)
    Amendments 3-5          8 + 15 + 52 = 75 added molecules; 1,727 rows
modules/05_support_predictor/corpus/split_2026-12-20/*.txt   1,098 / 150 / 167 / 261 / 51 lines
TASKS.md row 475            nine of the 75 on a saddle point, -18.8 to -95.1 cm-1; eleven restarts, nine minima
TASKS.md row 218            corannulene (L_a8e7986880) optimised flat, -107.7 cm-1; one of a batch of 22
No result of a network is in this post: none exists yet.
-->

This post is about an exam. Our neural network corrects cheap calculations of how molecules vibrate, and we want to claim how
well it does that. A claim like that is only worth something if the network is tested on molecules it has never seen, and if we
have not peeked at those molecules either. In December we concluded that our old test molecules no longer met that standard, and
we made a new set. This post explains why, how the new set was made, and what went wrong along the way. No result is in it,
because the network for this test has not been trained yet. That order is the point.

## Why the old test sets had to go

The short answer: we had used them too often, and they were too small and too narrow.

We had two test sets. The first held 8 molecules. The second held 30, all of them variations on two ring skeletons. Since October
every new version of the network was compared with the previous one on those same 38 molecules, and the better one was kept.
Each such choice is harmless by itself. But after enough rounds, the versions that survive are partly the ones that happen to do
well on exactly those 38 molecules. The test set has then quietly become part of the training.

We asked two independent reviewers to judge the old sets, without telling them what we hoped to hear. They found the reuse, and
two more problems. The 38 test molecules covered 7 ring systems, while the molecules we train on cover 46. And only one test
molecule had an atom other than carbon in a ring, against 42 % of the training molecules. So a large part of what the network
learns was never examined.

Our goal had changed as well. Fluorine and chlorine are no longer part of the project, and the network we want to show is for
neutral molecules, not for charged ones. An exam should match the course.

## How the new set was made

The short answer: by a fixed rule, written down and frozen before any training.

We took every neutral molecule in our collection without fluorine or chlorine. A written rule then dealt each molecule into one of
five groups. The rule only looks at the structure of the molecule, and it uses a fixed shuffle that we cannot steer: the same
input always gives the same outcome, and we set the shares before any label of the new molecules existed.

The groups, with their sizes today:

| group | molecules | what it is for |
|---|---|---|
| training | 1,098 | the network learns from these |
| validation | 150 | decides when the training stops |
| known-ring test | 167 | new molecules built on ring systems the network has trained on |
| new-ring test | 261 | molecules with a ring system the network has never seen |
| size test | 51 | molecules larger than any training molecule |

A ring system is the skeleton of joined rings in a molecule. Naphthalene, two six-rings sharing a side, is one; so is pyridine, a
six-ring with one nitrogen atom. The three test groups answer three different questions, and each gets its own verdict. The
hardest one is the new-ring test: when a ring system is drawn for it, every molecule that contains that system leaves the
training, the bare skeleton and all its decorated relatives together. Otherwise the network could learn a ring from one molecule
and be "tested" on its twin.

Nine very common ring systems, such as benzene and naphthalene, are never drawn for a test. A network for aromatic molecules that
has never seen benzene would not be a network anyone wants to use.

The five lists are stored with a checksum each, a fingerprint of the file. If one molecule moved from one list to another, the
fingerprint would no longer match.

## How the test will be read

The short answer: once, by a rule that is also written down already.

Vibrations come in kinds: a hydrogen atom stretching away from its carbon, a ring deforming in its own plane, hydrogen atoms
flapping out of the plane. The network is judged per kind, on each test group. The bar is an error of at most 2 cm⁻¹, and a kind
only gets a verdict if at least 30 test molecules have such a vibration. With fewer, the verdict is "not tested", not "passed".
Each test group is read one time, after the training is finished.

Two things will be said with the result, whatever it is. The recipe for the network was chosen in earlier months, when many of
today's test molecules were still ordinary molecules in our collection, so the recipe has seen some of them. And the reference
is our own more expensive calculation, not a measurement in a laboratory.

## Filling the gaps before the exam, not after

Counting showed that five kinds of vibration had too few test molecules. For example, only 15 molecules of the known-ring test
had a hydrogen atom bound to sulfur or phosphorus. Those five would all have read "not tested".

So we added 75 test molecules, again chosen by written rules, and again before any network existed. That timing matters. Adding
test molecules after seeing a result invites choosing the ones that flatter it. Adding them before there is anything to see
cannot do that. The 75 are small molecules: ethyl groups, triple bonds and S–H or P–H groups attached to rings that are already
in the set.

## The molecules that were drawn wrong

Before a molecule gets its reference numbers, the computer first searches for its resting shape: the shape in which every atom
sits at the bottom of a valley. Sometimes the search stops on a ridge between two valleys instead. The calculation gives this away
by reporting a vibration with an impossible, "imaginary" frequency: the molecule is not vibrating there, it is about to roll off.

Nine of the 75 new molecules ended on such a ridge. We pushed each one a little to the side and let the search run again. All
nine then found a valley, lower than the ridge they started from, and those are the shapes that went into the test set.

The clearest case came from another batch. Corannulene is five six-rings around a five-ring, and in reality it is shaped like a
shallow bowl. Our calculation had left it perfectly flat. Flat is exactly the halfway point of the bowl flipping inside out, so
flat is a ridge. The check caught it, and corannulene will be computed again from a slightly dented shape.

A wrong shape in the training set teaches the network something false. A wrong shape in the test set is worse: it makes the exam
itself wrong. That is why every molecule is checked for this before it may count.

## Where this stands

The lists are frozen, the reading rule is written, and the last reference calculations are running on three rented servers. The
training starts when they are in. Then the test is read, once, and the next post on this subject will say what came out.
