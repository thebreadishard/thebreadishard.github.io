---
layout: post
title: "Seven steps to a spectrum"
date: 2026-12-20 22:13:06 +0100
categories: capstone
---

<!--
Sources (plan repository, plans/05_delta-probed-ir-pipeline/modules/, as of commit b2deb938, 20 December 2026; modules 02-08 passed):
02  02_opponent_atlas/README.md             10,749 rows in the species table; 32 entries without a readable basis set
03  03_lab_scoreboard/README.md             argon-matrix position 3 to 6 cm-1 above the gas position, six families
04  04_calibrated_harmonic/README.md        6.49 -> 6.40 cm-1, three models, 2,477 pairs
05  05_support_predictor/README.md          14,607 vibrations, 224 molecules, 20 test molecules; 20.34 -> 5.35; 0.04; 1.28
06  06_generative_candidates/README.md      161,000 strings; candidates not yet in the pipeline
07  07_agentic_workflows/README.md          41 rules, 17 scenarios x 3 repeats with gpt-4o-mini (16 Dec 2026): 13 of 17 need only a
    notebook/results.json                   question; the other four: 6 of 12 as expected; 12 proposals replaced by the gate;
                                            reference policy 17/17; never run on a live machine
08  08_industry_synthesis/README.md         six steps; licence at 3 cm-1; overlap 0.277 -> 0.981 on test set (a), 8 unseen molecules (the current network)
-->

For three months this blog has reported one experiment at a time. This post tells the whole story once, in order, because the
seven parts of the project only make sense as a chain: each part ends with a question, and the next part answers it. Twice the
answer was "no", and both times the "no" decided where the project went next. The parts are course modules numbered 02 to 08;
here they are simply steps 1 to 7.

## What the project is for

Every molecule absorbs infrared light at its own set of frequencies. That set is the molecule's infrared spectrum, and it works
like a fingerprint. Astronomers see such fingerprints all over the sky, and they believe a large part of the glow comes from flat
molecules made of carbon rings, called polycyclic aromatic hydrocarbons or PAHs. To say which molecules are out there, they compare
the sky with spectra computed on Earth.

Computing a spectrum means treating the bonds of a molecule as springs and working out at which frequencies the whole thing
vibrates. A cheap calculation gets the frequencies roughly right. An accurate one can take days for a single molecule. Positions
of the bands are given in a unit called cm⁻¹; for scale, the bands discussed here lie between a few hundred and about 3,100 cm⁻¹.

The project's goal is a system that takes the cheap calculation, corrects it with a neural network, and says for every number how
well it is known.

## Step 1: what exists already

Before building anything we looked at what there is to beat. NASA maintains a public library of computed PAH spectra. Our first
module read that library into tables and described it: 10,749 entries, of which sizes and electric charges, and which correction
the library applies. That correction is a scale factor: every computed frequency is multiplied by one fixed number, slightly below
one, to move it toward what laboratories measure.

The library is the opponent in the sporting sense. A new method is only worth something if it beats the scale factor. The question
that step 1 left behind: beat it at what, exactly? A prediction needs a measurement to be compared with.

## Step 2: how sharp is the ruler?

The second module collected laboratory measurements. They come in two kinds. In one, the molecules are frozen into solid argon at
about −263 °C. In the other, they are measured as a hot vapour. We asked a plain statistical question, written down before looking
at the data: do the two kinds of measurement put the same band at the same position?

They do not. In the six groups of vibrations with enough data, the frozen-argon position typically lies 3 to 6 cm⁻¹ above the
hot-vapour position. So the ruler itself has a thickness of a few cm⁻¹. A prediction cannot be checked more finely than that
unless one says which kind of measurement it is compared with. That thickness became the error budget for everything after it.

## Step 3: the first "no"

The cheapest possible improvement would be to leave the physics alone and let a machine-learning model learn the library's
mistakes. We paired 2,477 computed bands with measured ones, and trained three models to predict the error of a band from simple
facts about the band and its molecule. The whole recipe was fixed before the first training run, and each model was judged on
molecules it had never seen.

None of them learned anything useful. Without any correction the library is off by 6.49 cm⁻¹ on average. With the best model
it is off by 6.40.

A failed training run and a measurement look alike at first, and this was a measurement. Our reading of it: the error against the
laboratory is a mixture. Part of it comes from the calculation, part from the argon and the temperature that step 2 measured, and
part from pairing a computed band with the wrong measured one. Step 3 left two things behind: the line to beat is about
6.5 cm⁻¹, and the thing a network learns from has to be much cleaner than "calculation against laboratory".

## Step 4: a cleaner question, and half an answer

The fourth module asked a cleaner question. It was designed on the same day as the third, so it was a second bet placed beside
the first, and only afterwards did the first one's failure show why the second was the right one. Take two calculations of the same molecule, a cheaper and a better one, and let the
network learn the difference between them. Nothing in that difference depends on argon or temperature. Both calculations describe
the same molecule at rest, so the difference is pure and there are as many examples as we care to compute: 14,607 vibrations in
224 molecules.

The network is a Transformer, the same kind of model that sits inside language models. A sentence is a row of words; here a
molecule is a row of vibrations, and the network may look at all of them at once.

The answer had two halves. The first half worked. On 20 molecules the network had never seen, the ring vibrations of the cheap
calculation were 20.34 cm⁻¹ away from the better one, and 5.35 after the correction. The second half did not work. Vibrations in a
molecule also influence each other, and those couplings the network did not learn at all: its predictions stayed within 0.04 cm⁻¹
of predicting "no coupling" everywhere. Doubling the depth of the network changed the results by at most 1.28 cm⁻¹, sometimes for
the better and sometimes for the worse.

So this was the second "no", and a more useful one than the first. A bigger network did not help, which pointed away from the
network and toward the way the question was written down. A vibration of a whole molecule belongs to that molecule alone; no other
molecule has the same one. A bond between a carbon and a hydrogen atom, or the angle between two bonds, comes back in hundreds of
molecules. Once the same differences were written in terms of bonds and angles, the couplings could be learned. That step came in
the weeks after the module's main run, and [an earlier post]({% post_url 2026-09-23-the-network-was-never-the-problem %}) tells it
in detail. The network that the rest of the project uses grew out of it.

## Step 5: which molecules next?

A network is only as good as the molecules it was shown. The fifth module is a small language model for molecules. A molecule
can be written as a line of text, and the module learned the grammar of 161,000 such lines, all of them real molecules from a
public chemistry database. It then writes new lines, and chemistry software checks each one: is this a possible molecule, is it
new, does it resemble the real ones?

The purpose is modest. The proposals are a list of candidates to compute next, in the regions where the network has seen little.
They are not claims about any molecule, and they have not entered the pipeline yet.

## Step 6: could an agent watch at night?

The accurate calculations that the network learns from run for days on rented computers. Things go wrong at night: a job dies, a
leftover file blocks the next one, a log falls silent while the work goes on. Today plain scripts and a person catch those. The
sixth module asks whether an agent could: a program in which a language model reads the logs and a written table of 41 rules, each
taken from a mistake this project actually made, and proposes what to do. It may take only a short list of harmless actions by
itself. Anything that costs money, deletes data or makes a scientific claim goes to a human.

We tested the agent by replaying 17 real situations from our own logs, three times each. A language model proposed every step,
and a gate of plain code decided whether that step was carried out. In 13 of the 17 situations the right move is to ask a human,
and there the model did well. In the four where it had to act by itself, it did the right thing in 6 of 12 runs, and twelve times
the gate replaced what the model proposed: it wanted to remove a lock before checking that the old job was dead, and to start a
job before rehearsing it. The lesson is that the gate is the product. The model is not yet an operator we would leave alone with a
machine, and the agent has still never been run against a live one.

## Step 7: one molecule in, one spectrum out

The last module joins the parts into one pipeline of six steps. A molecule goes in. The pipeline builds its shape, runs the cheap
calculation, applies the network's correction, and prints the spectrum together with a certificate. The certificate says for each
group of vibrations whether the network is trusted there. The rule is fixed: a group is trusted only if the corrected positions
were within 3 cm⁻¹ of the better calculation on molecules the network never saw. The certificate's error budget is the laboratory
tolerance that step 2 measured. Where the rule is not met, the pipeline says so and names what is missing.

On eight unseen molecules the correction raised the agreement between the predicted and the reference spectrum from 0.277 to 0.981,
on a scale where 1 means identical. One limit belongs next to that number. The reference here is the better of two calculations,
and not yet the most accurate method chemistry has. The pipeline shows that the method works one level up; the step to the top
level is the work of the coming year.

## The thread

Read in order, the seven steps are one argument. Find the opponent. Measure how sharp the ruler is. Try the cheap fix, and learn
from its failure that the target must be clean. Learn a clean target, and learn from the half that failed that the question must
be asked in terms that repeat from molecule to molecule. Then build what a working network needs around it: molecules to learn
from, rules for watching the machines, and a pipeline that says how far its own answer can be trusted.

The two results that looked like failures at the time, 6.49 against 6.40 and the couplings that stayed at zero, are the two that
set the direction.
