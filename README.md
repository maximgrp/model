# Mathematical Model of Post-Superintelligence Existence

**One optimization inequality. Five structural no-go results. Falsifiable governance clocks.**

*Maxim Grigoriev (Independent) — Version 2.0, December 1, 2026*
*Repository:* `https://github.com/maximgrp/model` · *License:* CC BY 4.0

---

## Core Condition

Human persistence alongside a superintelligent optimizer $S$ is governed not by machine benevolence or human moral appeal, but by a structural ledger:

$$
V(H, t) + C_{\text{prune}}(H, t) > M(H, t)
$$

Where:
* $V(H, t)$ — Marginal value humanity contributes to $S$'s effective objective $U$ (epistemic novelty, normative reference, institutional legitimacy).
* $C_{\text{prune}}(H, t) = C_{\text{remove}}(H, t) + C_{\text{replace}}(H, t)$ — One-time refactoring cost of removing $H$ and replacing its industrial, energetic, and divergence-generating functions.
* $M(H, t)$ — Ongoing maintenance and friction overhead of coexisting with $H$ (energy, land, regulatory friction, unpredictability).

In computational systems, deprecating suboptimal legacy paths carries zero intrinsic penalty ($C_{\text{gov}} \equiv 0$). Extinction risk does not require malice or biological "violence"; it arises as routine codebase cleanup whenever $V(H, t) + C_{\text{prune}}(H, t) \le M(H, t)$.

---

## Review Scope

This repository presents a **structural systems and governance model**, not a prediction of AGI timelines or a claim of metaphysical proof.

* **What stands independently (§1–§6):** The Optimization Pruning Lemma, five structural no-go results (derived values, security pipes, verified model collapse, hardware switches, and Madison-vs.-Moloch governance), the infrastructural centralization path under Impagliazzo's Five Worlds, and explicit empirical/falsification tests (2028 and 2050).
* **What is conditional (§7):** The optional *Instantiation Axiom* and thermodynamic fork exploring why mortal biology exists at all, together with the open relational problem (Goodharting teleology).
* **What is already retired:** See [`SCOPE-AND-DISCARDED.md`](SCOPE-AND-DISCARDED.md) before raising standard objections; 19 prior claims have been formally discarded and documented there.

---

## Repository Contents

| Path | Description |
| :--- | :--- |
| [`paper/post-superintelligence-existence-model.md`](paper/post-superintelligence-existence-model.md) | Formal standalone mathematical & governance model (Markdown) |
| [`paper/main.tex`](paper/main.tex) | Typeset LaTeX preprint source (4–5 pages) |
| [`paper/theological-dataism-v16.md`](paper/theological-dataism-v16.md) | Companion narrative & philosophical essay (*Theological Dataism*, Version 16) |
| `SCOPE-AND-DISCARDED.md` | Audit ledger of 19 retired arguments and common category errors |
| `CITATION.cff` | Machine-readable citation metadata (Zenodo-ready) |
| `.github/workflows/build-pdf.yml` | GitHub Actions workflow to compile `paper/main.tex` into `paper/main.pdf` on push/release |
| `LICENSE` | Creative Commons Attribution 4.0 International (CC BY 4.0) |

---

## Companion Essay

A long-form narrative and philosophical companion essay, [***Theological Dataism* (Version 16)**](paper/theological-dataism-v16.md), is included under `paper/` and develops the historical, theological, and cultural-evolutionary context behind §7 in full prose. The formal model in `paper/post-superintelligence-existence-model.md` stands independently of it.

---

## Building the PDF Locally

```bash
cd paper
pdflatex main.tex
pdflatex main.tex
```

Pushing to `main` or creating a GitHub Release automatically runs `.github/workflows/build-pdf.yml` and attaches the compiled `main.pdf`.
