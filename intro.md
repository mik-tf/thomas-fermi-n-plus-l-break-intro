---
title: 'How big must an atom be before its filling rule breaks? `\\[1.2ex]\large\itshape`{=latex} Introductory text to Where the $n+l$ rule breaks in the Thomas-Fermi atom: certified zero-energy thresholds, Madelung order through $n+l=10$, and the first overlap at $n+l=11$'
description: "An introduction, without needing equations, to the question of how large an atom must be, in the Thomas-Fermi model, before the Madelung filling rule first fails, and why the answer concerns a model and not real atoms. This version follows a correction in the paper: it names the element the paper now uses for the 7p subshell, and no result changes."
author: "Michaël Perreault"
date: "2026-12-08"
format: "article"
toc: false
header_footer_policy: "all"
footer: "© 2026 Michaël Perreault · CC BY 4.0"
pageof: true
date_footer: "YYYY-MM-DD"
header_title: "How big must an atom be before its filling rule breaks?"
header-includes:
  - \usepackage{float}
  - \floatplacement{figure}{H}
---

DOI of this text: [doi:10.5281/zenodo.24577158](https://doi.org/10.5281/zenodo.24577158)

This is an introductory text to the research paper *Where the $n+l$ rule breaks in the Thomas-Fermi atom: certified zero-energy thresholds, Madelung order through $n+l=10$, and the first overlap at $n+l=11$* [[Per26]](https://doi.org/10.5281/zenodo.24542256), by the same author. The paper has the proofs and the full computations. This note has the idea. No equations are needed to follow it. It makes no claim the paper does not make, and it says which claims are proved and which are only computed. The proofs use a computer, and the word certified marks its part: a certified number comes with a rigorous band of error, so a proof can rest on it.

One caution comes first, because the paper itself puts it first. This is about a **model**, the pure Thomas-Fermi model, and not about real atoms. Here $Z$ is the atomic number: the charge of the nucleus, which in a neutral atom is also the number of electrons. When this note speaks of the size of an atom, it means this number, a count and not a width. An atom with $Z = 310$ is far beyond any atom that exists. The question is a mathematical one: inside this model, how large must an atom be before a famous rule stops working?

# The rule, and a question it leaves open

Electrons in an atom sit in levels. Each level has two labels: a number $n = 1, 2, 3, \dots$ for the shell, and a letter for the shape of the orbit, $s, p, d, f, g, h, i$, which stand for $l = 0, 1, 2, 3, 4, 5, 6$. The **Madelung rule** says in which order the levels fill, and it has two halves.

- **First half.** Add the two labels, $N = n + l$. Levels with a smaller $N$ fill first. So $3p$ and $4s$ (both $N = 4$) fill before $3d$ ($N = 5$).
- **Second half.** Among levels with the same $N$, the one with the smaller $n$ fills first. In the row $N = 5$ the order is $3d$, then $4p$, then $5s$.

This note calls the levels with the same $N$ a row, or a group. They are not the rows and groups of the periodic table of chemistry.

The rule works for most known elements. But it is not a law of nature. It is a good pattern, and a good pattern can have an end. The question of this paper is exactly where.

# The Thomas-Fermi model

The **Thomas-Fermi** model is the statistical picture of the electrons of a heavy atom: the electrons form a cloud around the nucleus, and each electron feels the nucleus and the cloud together. It is the leading-order picture of a very large atom. A recent theorem of Bjerg, Fournais, Hearnshaw and Solovej [[BFHS25]](https://arxiv.org/abs/2506.14227) is about the limit of infinitely large atoms. It shows that in this limit the electrons are not spread over the shape letters in the way the Madelung rule gives. So the rule must fail for some large atoms. The theorem does not say for which atoms, for which levels, or by how much.

![When each level starts to fill in the model. Each row is one group $N = n + l$, and each dot is one level, coloured by its shape letter. The horizontal position is the size of the atom, $Z$, at which the level reaches zero energy. The rows march to the right, and for the large rows they begin to run into each other.](figures/intro_fig1_thresholds.png){width=88%}

In this model, the cloud has a special property: the energy at which electrons are just free is zero. So a level that reaches **zero energy** as the atom grows is a level that is just about to start to fill. For each level $(n, l)$ there is a size of atom, a **threshold**, at which the level reaches zero energy. The paper measures each threshold by the strength of the pull of the nucleus (the coupling), which grows more slowly than the size of the atom, as $Z^{2/3}$. Two earlier papers of the same author [[Per26a]](https://doi.org/10.5281/zenodo.24522163) and [[Per26b]](https://doi.org/10.5281/zenodo.24533673) studied a simpler model in which all levels of a group with the same $N$ have exactly the same threshold, and showed how a small change splits each group with the smaller $n$ first. That says what happens inside a group. It says nothing about what happens between groups, and it needs the groups to stay apart. This paper asks whether they do.

# What is proved: the order holds up to $N = 10$

The first result, called Theorem A in the paper, is that the thresholds of all 30 levels with $N \le 10$ are in **exactly the Madelung order**: smaller $N$ first, and smaller $n$ first inside a row. This is **proved**, with the help of a computer that works with interval arithmetic, a way of computing in which every number is carried together with a rigorous band of error. Nothing here is a guess from a decimal that happens to look right. For the largest of these levels, $10s$, the atom size is between $236.65$ and $236.73$.

The method is worth a sentence. The paper does not try to find each threshold and compare. It brackets each threshold between two numbers that are certified, one below and one above, and then compares the brackets. If the brackets of two levels do not overlap, their order is proved. Counting how many times the wave of a level crosses zero gives the brackets, and an explicit estimate for the far end of the atom makes sure that no crossing is missed out there. At the far end the cloud screens almost all of the pull of the nucleus, and the share that is left falls like one over the distance cubed.

# What is proved: the first break

The second result, Theorem B, is that the first break of the rule is one single swap. The level $7h$ belongs to the row $N = 12$, so the rule says it should fill after $11s$, which belongs to the row $N = 11$. In the model it is the other way round. The level $7h$ starts to fill at an atom size between $309.01$ and $309.11$, and $11s$ at a size between $312.76$ and $312.86$. This is **proved** with the same certified brackets.

![The first break. Top: the order of the rule for the last levels of row 11 and the first of row 12. Bottom: the sizes at which these levels start to fill in the model. The level $7h$ comes before $11s$.](figures/intro_fig2_break.png){width=88%}

Two more statements are proved with it. No row up to $N = 10$ reaches into the next. The row $N = 10$ against the row $N = 11$ is the tightest of them, with a margin of about $0.4$ percent in the strength of the pull, which is about $0.7$ percent in the size of the atom. And the swap of $7h$ and $11s$ is the **only** one among all levels that start to fill before $8g$ does, at a size near $317$. So up to that point the rule holds in full, with that one exception, and the first break is exactly this pair. The margin of the swap itself is small: $0.8$ percent in the strength of the pull, which is about $1.2$ percent in the size of the atom.

# Beyond the first break

After the first break, the paper does not claim proofs but numbers. These are **computed**, in ordinary double-precision arithmetic, and they are labelled so in the paper.

A table of the thresholds of 240 levels, all of those with $N \le 30$, shows that the rows overlap for every $N$ from $11$ to $29$: some level of row $N + 1$ lies below the top of row $N$. The overlap grows with $N$.

![The room between the top of row $N$ and the bottom of row $N+1$, in percent of the strength of the pull (the coupling), for $N = 3$ to $29$ (the first two rows have even more room and are left out). It is positive and shrinking until $N = 10$ (proved), and negative from $N = 11$ (computed).](figures/intro_fig3_gap.png){width=88%}

A second piece, a semiclassical argument, explains why the first overlap is at $N = 11$ and not earlier or later. In it, the room between rows shrinks like one over $N$, while the spread of the levels inside a row tends to a fixed fraction, about a quarter. The two curves cross a little below $N = 11$. The paper says plainly that this is a derivation at the level of physics, **not a theorem**. It matches the table, though: the predicted value for the size of $11s$ is $312.0$, against the certified $312.8$.

A third computation follows the levels along a path from the earlier simpler model to the Thomas-Fermi field. Along that path the first overlap of rows $N = 11$ to $16$ switches on one after the other, the larger $N$ earlier. It is again a computed result. It shows that the overlap appears gradually as the field moves from the simple model to the Thomas-Fermi field.

# How special is the answer?

The paper tests how fragile the orders are. These are numerical tests, in double precision.

- Filling the levels by their actual energies, at the actual size of atom, gives the same order as the thresholds. In this way $7h$, $11s$ and $8g$ fill at $Z = 310, 314, 318$.
- A small correction of Fermi and Amaldi, which scales the part of the field that comes from the electrons by the factor $(Z-1)/Z$, moves every threshold by about one and a half units in $Z$ and changes no order. It is taken here without a long tail.
- A field with the true long tail of a real atom, the minus one over distance tail, behaves quite differently. Each shape letter then has infinitely many levels below zero energy, zero energy is no longer a threshold, and levels get out of order much earlier, from $N = 3$ to $N = 7$ depending on the field.

So the paper does **not** claim that the certified margins are robust under such corrections. The answer, $N = 11$ and the pair $7h$, $11s$, is shown for the pure Thomas-Fermi field only.

![What is established for each row $N$. Proved, with certified computer bounds: all levels in the Madelung order up to $N = 10$, and the first break at $N = 11$ and $12$, the swap of $7h$ and $11s$. Computed: the overlaps from $N = 11$ to $N = 29$.](figures/intro_fig4_coverage.png){width=85%}

The paper also compares the model with nature, as a sanity check. For 19 subshells, each taken at the element the paper lists for its first appearance, the model's sizes have a rank correlation of $0.9965$ with the real ones, and a median error of $13$ percent. For $7p$ the paper, from its version 1.1.3, uses lawrencium (element 103), whose ground state, as listed by NIST [[NIST]](https://physics.nist.gov/asd), already holds one $7p$ electron. Earlier versions of the paper used element 113, where the $n+l$ rule places the subshell; the two numbers above are the same for either choice. This is **computed**, and the paper itself notes that simple counting does better. The point is only that the model is not nonsense, not that it predicts elements.

# What was checked and how

The brackets come from interval arithmetic at 640 bits, with validated Taylor integration, a comparison of oscillation counts (Sturm comparison), and an explicit estimate of the tail. A second, independent program, written with a different arithmetic library, repeats the central checks for nine levels, including $7h$ and $11s$, and agrees. The double-precision table has an estimated error far below one part in a billion. The parts that rest on tables or on estimates are labelled so in the paper, and they are labelled so here.

# What this note does not claim

It does not say that real atoms break the Madelung rule at $Z = 310$, or at any size. The model is a one-body, non-relativistic, leading-order picture. It does not derive the number of electrons a level holds, the $2(2l+1)$, which is put in by hand. It does not claim that the margins survive a better model: the paper claims no robustness for them. It does not claim that the rule fails in the Thomas-Fermi atom in general, since the recent theorem [[BFHS25]](https://arxiv.org/abs/2506.14227) already points that way for large atoms. What is new is the **certified first failure**: its size, its pair of levels, and the proof that nothing breaks before it.

The paper also lists the older work on the question, including Klechkovskii, Latter, Abrahamson, Senatore and March, and ten Hoor. It says honestly which of them it could read in full and which only in abstract, and that numbers close to its own may already be in tables it did not see. Its novelty claim rests on the certificate and on the uniqueness of the first swap, and not on the numbers being unseen.

# Where to go next

- The paper itself [[Per26]](https://doi.org/10.5281/zenodo.24542256), with the proofs, the certificates and the scripts.
- The two earlier papers, on the four-sphere [[Per26a]](https://doi.org/10.5281/zenodo.24522163) and on the tie-break inside a group [[Per26b]](https://doi.org/10.5281/zenodo.24533673).
- The theorem for very large atoms [[BFHS25]](https://arxiv.org/abs/2506.14227).

# Use of AI {-}

Claude (Anthropic) was used in November and December 2026, under the author's direction, for drafting, figures and checks.

# Read the research paper {-}

```{=latex}
\raggedright
```

The full paper, with the proofs, is *Where the $n+l$ rule breaks in the Thomas-Fermi atom: certified zero-energy thresholds, Madelung order through $n+l=10$, and the first overlap at $n+l=11$*, by Michaël Perreault.

DOI: [doi:10.5281/zenodo.24542256](https://doi.org/10.5281/zenodo.24542256)

```{=latex}
\par\ifdim\dimexpr\pagegoal-\pagetotal\relax<15\baselineskip\ifdim\pagetotal>0pt\newpage\fi\fi
```

# References {-}

[BFHS25] A. Bjerg, S. Fournais, P. Hearnshaw and J. P. Solovej, *The angular momentum distribution of electrons in large atoms and its deviation from Madelung's rule*, 2025, [arXiv:2506.14227](https://arxiv.org/abs/2506.14227).

[NIST] A. Kramida, Yu. Ralchenko, J. Reader and NIST ASD Team, *NIST Atomic Spectra Database, Ionization Energies Data*, National Institute of Standards and Technology, [https://physics.nist.gov/asd](https://physics.nist.gov/asd) (read 3 December 2026).

[Per26] M. Perreault, *Where the $n+l$ rule breaks in the Thomas-Fermi atom: certified zero-energy thresholds, Madelung order through $n+l=10$, and the first overlap at $n+l=11$*, 2026, Zenodo. [doi:10.5281/zenodo.24542256](https://doi.org/10.5281/zenodo.24542256).

[Per26a] M. Perreault, *The Demkov-Ostrovsky Madelung model as the circle-invariant conformal Laplacian of the round 4-sphere*, 2026, Zenodo. [doi:10.5281/zenodo.24522163](https://doi.org/10.5281/zenodo.24522163).

[Per26b] M. Perreault, *A first-order Madelung tie-break on the round four-sphere: Kelvin parity, convex order and the Thomas-Fermi field*, 2026, Zenodo. [doi:10.5281/zenodo.24533673](https://doi.org/10.5281/zenodo.24533673).

# Correction (v1.0.5) {#correction}

This version changes one statement of v1.0.4, to follow a correction in the paper. Version 1.0.4 said, in the note below and in the section on the comparison with nature, that the paper takes the $7p$ subshell at element 113, where the $n+l$ rule places it. That was so up to version 1.1.2 of the paper. From its version 1.1.3 the paper takes $7p$ at lawrencium (element 103), the first element whose ground state, as listed by NIST [[NIST]](https://physics.nist.gov/asd), holds a $7p$ electron, and it notes that the rank correlation and the median error it reports are the same for either choice. Also: the titles in the citation and archive records of this text now write n + l in plain text, without formula marks. No result of the paper changes.

**Correction (v1.0.4).** Version 1.0.4 corrected six statements of v1.0.3. The theorem of Bjerg, Fournais, Hearnshaw and Solovej is about the limit of infinitely large atoms and shows that the rule must fail for some large atoms; v1.0.3 said the model disagrees with the rule "for large enough atoms", which is stronger. At the far end of the atom it is the unscreened share of the pull of the nucleus that falls like one over the distance cubed, not the cloud. With a long tail it is each shape letter, not each level, that has infinitely many levels below zero energy. The answer is shown for the pure Thomas-Fermi field only; "and for no other" went beyond the paper. The factor of Fermi and Amaldi scales the part of the field that comes from the electrons; it is not a correction "for the electrons repelling each other", which the model already has. Version 1.0.3 stated "The $7p$ subshell is predicted, not observed", which was too simple: the paper takes $7p$ at element 113, where the $n+l$ rule places it, while lawrencium (element 103) is already listed by NIST with one $7p$ electron in its ground state [[NIST]](https://physics.nist.gov/asd). Also: the first break is proved, like the order up to $N = 10$ (Figure 4 called it only certified), $Z$ is now defined as the atomic number, and the rule is said to work for most known elements, not almost every one. Smaller wording is tightened: two further statements are proved with the first break, not three, and the overlap is no longer said to grow slowly. No result of the paper changes.

**Correction (v1.0.3).** Three percentages were given in the wrong unit: the margins of $0.4$ and $0.8$ percent and the Figure 3 caption are in the strength of the pull (the coupling), not in the size of the atom, and the text now says so. The $7p$ subshell is predicted, not observed. No result changes.
