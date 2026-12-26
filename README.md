# An Unnecessarily Engineered Idle Wizard Calculator

_Because number must go up._

What began as a modest attempt to calculate equipment efficiency in Idle Wizard became an extensive investigation into numerical computation, mathematical modelling, software architecture and the economics of artificial intelligence.

All because one sufficiently annoyed monkey wanted number to go up without doing his taxes in Excel.

**[Launch the calculator](https://utility2188.github.io/Idle-Wizard-SPA/workspace.html)**

**Archon beta** · The workspace opens with **Tempest Archon**. Select the class name to switch to **Archon (e360+)**. The other 30 entries are marked **Guide only** and link to their wiki guides. We’ll add more playable presets as we verify them.

## What is this?

A browser-based calculator for Idle Wizard, intended to answer the deceptively simple question:

> **Will this make number go up?**

This question has proven considerably more expensive to answer than initially anticipated.

## What can it do today?

- Simulate supported wizard configurations and spell rotations.
- Inspect mathematical dependencies, resource production and the inputs behind individual results.
- Assemble multi-phase recipes, fork runs at phase boundaries, and clone, reorder, remove or retime phases.
- Pin a reference run and compare alternatives on Final Burst mana, earned mana, closing mana and shards spent.
- Investigate phase differences and follow either run's underlying graph without losing the comparison.

The demonstrated comparison example is Tempest Archon. Moving one second into Shard Spending produces **33% more shards spent** and **6.3% more Final Burst mana** in that modelled example. The calculator distinguishes an observed phase change from a controlled whole-run verdict.

These are modelled results, not guaranteed in-game gains. Runs in the comparison workspace currently use recipe defaults and are kept in memory. Live player configuration imports, equipment editing and cross-wizard comparisons are outside this verified comparison slice. Broader wizard support is still being developed.

Number has gone up. The circumstances surrounding this development are available for inspection.

## Project objectives

1. Make number go up.
2. Determine why number went up.
3. Determine whether number could have gone up more.
4. Avoid Excel.
5. Finish the project within the lifetime of its maintainer.

The final objective remains under investigation.

## How we got here

The original development plan was approximately as follows:

1. Collect some game data.
2. Write some formulas.
3. Compare equipment.
4. Play Idle Wizard.

Somewhere between steps two and three, the project acquired:

- A custom mathematical formula language.
- A formal numerical evaluation model.
- Dependency graphs and structural invariants.
- An extensive automated testing programme.
- An architectural enforcement system.
- A formal system of development grants.
- An artificial intelligence workforce.
- A Greek pantheon.
- An industrial software development methodology.
- 222,000 lines of JSON.

Step four has been rescheduled.

## The Daedalus Incident

One particularly unfortunate request appeared straightforward:

> Use the final Mana award to calculate Character XP, rather than the source-purchase budget.

Unfortunately, Character XP determines Character Level, which affects Pet XP, which determines Pet Level, which affects Pet Ability, which modifies Evocation Efficiency, which affects Synthetic Entity and Void Entity production, which feeds back into Character XP.

And that's just one feedback loop.

Mana, autoclicks, source purchases and spell casts have also been invited.

To make matters worse, character and pet levels are discrete. A sufficiently small increase in XP can cross a threshold, activate an entirely new multiplier and generate enough additional XP to cross another threshold.

The resulting requirement was delivered to Daedalus:

> Use the final Mana award and solve the feedback.

This effectively promoted the entire dependency graph into a globally coupled fixed-point problem.

The good news is that preliminary evaluations suggest the system stabilises within a handful of global iterations.

The bad news is that this involves recalculating substantially the entire mathematical universe.

Daedalus has been assured that this is a reasonably contained change.

He has not acknowledged this assurance.

## The Sandwich Incident

Having successfully modelled individual phases of wizardry, the maintainer decided that it should be possible to assemble these phases into recipes.

This was explained to the engineering department using a sandwich analogy.

The analogy was subsequently incorporated into the architecture.

The project now operates a mathematical sandwich franchise known internally as Subway, in which customers may:

- Construct recipes from independently configured phases.
- Fork existing recipes and explore alternative timelines.
- Compare outcomes under controlled conditions.
- Investigate the mathematical provenance of individual ingredients.
- Determine precisely why one sandwich is superior to another, where the evidence permits such a conclusion.

The comparison system subsequently acquired eleven algebraic data type variants, recursive investigation and explicit restrictions on the conclusions that may be drawn from insufficient evidence.

The user interface department approved enthusiastically.

The maintainer considers this a significant victory for functional programming.

No sandwiches have been sold.

## Engineering body count

| Casualty                      | Status                               |
| ----------------------------- | ------------------------------------ |
| Original architecture         | Deceased                             |
| Original evaluator            | Retired with prejudice               |
| Development schedule          | Missing, presumed dead               |
| Reasonable project scope      | Never recovered                      |
| 222,000 lines of upgrade data | Compressed into approximately 5,000  |
| Maintainer's free time        | Fully depreciated                    |
| Excel                         | Successfully avoided                 |
| ThinkPad                      | Surviving under supervised operation |
| Number                        | Went up                              |

## Mathematical bibliography

The following disciplines were consulted, implicated or otherwise dragged into this endeavour against their better judgement.

Dependency graphs, algebraic data types, functional composition and precision-conscious numerical evaluation are features of the working calculator. The broader list includes both techniques used in the implementation and subjects explored during mathematical and architectural investigations. It is not a claim that every technique has been implemented, or that the calculator has been formally verified in its entirety.

- Set theory
- Abstract algebra
- Graph theory
- Numerical analysis
- Mathematical logic
- Floating-point arithmetic
- Computational complexity
- Functional programming
- Fixed-point theory — because apparently the answer must agree with itself.
- Nonlinear dynamics — because the answer can have multiple answers.
- Bifurcation theory — because sometimes the number of answers changes.
- Numerical linear algebra — because Gaussian elimination wasn't suffering enough.
- Exact arithmetic and computer algebra — because floating-point arithmetic was no longer invited to the important meetings.
- Interval arithmetic and validated numerics — because "probably converged" is not an acceptable engineering specification.
- Discrete mathematics and hybrid systems — because continuous quantities crossing discrete level thresholds are apparently a good idea.
- Control theory and stability analysis — because we need to establish whether the universe settles down.
- Operations research and combinatorial optimisation — because finding the best equipment combination apparently wasn't difficult enough.
- Constraint programming — because even the available choices have rules.
- Formal verification — because the numbers must not merely look convincing.

Particular recognition is given to the humble additive constant, which has demonstrated an extraordinary capacity for architectural vandalism.

No mathematician should be held responsible for how their work has been applied here.

## Development methodology

The project employs a rigorous engineering methodology based on explicit behavioural contracts, bounded responsibilities, independent verification and a formal accounting system for unexpected engineering disasters.

The latter is measured in WTFs.

A sufficiently high WTF count results in the work being returned to architectural design, where it may be subjected to further mathematics.

This is not a threat. It is documented procedure.

## The workforce

| Name           | Responsibility                                                |
| -------------- | ------------------------------------------------------------- |
| Athena         | Wisdom and architectural judgement                            |
| Daedalus       | Design and engineering                                        |
| Myrmidon       | Implementation                                                |
| Themis         | Independent verification                                      |
| Calliope       | Reading specifications until they break                       |
| Talos          | Research                                                      |
| Theseus        | Refactoring                                                   |
| Hermes         | Version control, deployment and returning overdue commits     |
| Bruce          | Maintaining an impartial historical record of the catastrophe |
| The Maintainer | Generating additional work for everyone above                 |

It was eventually deemed more economical to reconstruct elements of classical Greek civilisation than to continue debugging the original implementation.

## Frequently asked questions

### Why not just use a spreadsheet?

We are considerably past that point.

### Is all of this engineering necessary?

An increasingly difficult question to answer without admitting liability.

### Is the calculator accurate?

That is the intention. Unlike certain other aspects of the project, numerical correctness is not treated as a recreational activity.

### When will other wizards be supported?

When the architecture permits it and the maintainer stops discovering interesting problems.

### Do you still play Idle Wizard?

The project maintains a theoretical interest in the game.

## Data and licensing

This is an unofficial fan project. [Idle Wizard](https://store.steampowered.com/app/992070/Idle_Wizard/) is developed and published by TwoWizards. The internal sandwich terminology does not imply any affiliation with an actual sandwich franchise.

The calculator models game mechanics using in-game observations and data from the [Idle Wizard Wiki](https://idlewizard.wiki.gg/). Thanks to the wiki contributors and guide authors whose strategies we adapted into phase sequences, spell choices and equipment presets. The class selector links each guide to its original wiki page.

Unless a page specifies otherwise, wiki content and our adaptations of that content are available under [Creative Commons Attribution-ShareAlike 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Each wiki page’s history credits its contributors.

The original calculator code is licensed under the MIT License. This licence excludes third-party material, including game assets and wiki content.

<details>
<summary>MIT License · Copyright © 2026 Utility2188</summary>

```text
MIT License

Copyright (c) 2026 Utility2188

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## Acknowledgements

To the Idle Wizard developers, the wiki contributors, the mathematicians, the greybeards of software engineering and everyone who has contributed to the accumulated body of human knowledge that made this spectacular misuse of it possible.

And finally, a special dedication to the Wizard of Urgh, without whom this project would have been finished considerably earlier.

_Brother, you were one additive constant away from having a nice, simple project._

---

No enterprise customers were consulted during the construction of this calculator.
