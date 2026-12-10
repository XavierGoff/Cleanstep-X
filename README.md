# Cleanstep-X

A trainer with a detachable upper: unclip it from the sole with one thumb, throw the upper in the washing machine, scrub the sole, and clip it back together. Designed for the Design Engineering Principles footwear project at Imperial College London (Design Engineering MEng, first year, 2025–26).

![Cleanstep-X final design — upper detached from the sole](media/final-design/final-design-detached.png)

## The problem

Shoes are rarely cleaned properly. Sweat trapped inside creates a perfect environment for bacteria and fungi, causing odour and infections, and the dirt and moisture break down adhesives and materials until the sole separates. Research suggests proper cleaning can extend a shoe's life by 25–40%, yet most shoes are almost impossible to deep-clean.

> **How might we** redesign shoe construction to simplify or automate cleaning and repair, improving longevity and hygiene without sacrificing support or everyday performance?

## Process

| Stage | What I did |
|---|---|
| Research | Existing products (Nike Mag, Adidas Futurecraft Loop, Air Force 1), common footwear problems, 5 W's and how-might-we statements |
| Ideation | Group and individual mind-mapping, then 15 ideas scored on feasibility, simplicity, hygiene and desirability |
| Two concepts | A detachable upper for washing, and UV lights for disinfection — each developed and stress-tested for setbacks |
| Lo-fi prototyping | A strapped detachable-sole prototype and a UV electronics prototype — the strap allowed movement (→ clip-on lock), and the electronics proved too bulky and fragile (→ detachable upper chosen) |
| Requirements | Six requirements, each with a measurable specification (below) |
| Morphological analysis | Four iterations combining attachment, upper material, release, support, feedback and safety options |
| Validation | Storyboarding, benchmarking against three shoes, and a user survey |

## Requirements & specification

| # | Requirement | Specification |
|---|---|---|
| 01 | Sole must not detach during walking or running | Withstands ≥300 N pull-off, reliable over 1000+ attach cycles |
| 02 | Upper survives frequent washing | Machine-washable at 40 °C for 500+ cycles, dries within 8 hours |
| 03 | Tool-less, easy separation | Detach or reattach in ≤15 s, 10–20 N release force |
| 04 | Fit and support like a normal shoe | ≤2 mm upper movement when locked, 25–30 mm EVA heel |
| 05 | User knows when it's locked | Audible/tactile click plus a visual indicator |
| 06 | Safe to touch and wear | ≥0.5 mm edge radius, ≤2–3 mm interior protrusion |

## Final design

| | |
|---|---|
| ![Annotated final design](media/final-design/final-design-annotated.png) | ![Layered sketch](media/final-design/layered-sketch.png) |

- **Mechanical lock system** with interlocking alignment rails, so the upper only locks when correctly seated
- **Thumb-operated release** — one push to detach
- **Knitted polyester upper**, built to survive repeated washing
- **Internal stabilising cage** (TPU) so the shoe keeps its shape and support
- **Audible click and a colour-change indicator** (green unlocked, red locked)
- **Flush-mounted, soft-overmoulded mechanism** — no sharp edges or pressure points

## Validation

- **Benchmarking** against the Skechers Bobs D'Vine, Adidas Cloudfoam Move and Nike Air Force 1 across cleanability, durability, convenience, comfort, adaptability and material waste — Cleanstep-X ranked strongest on hygiene, adaptability and sustainability.
- **Survey** of Imperial students and family: 88% would buy the product, and 59% would pay more for it, supporting a predicted price point of £95–140.
- Every requirement is met by the final design.

| | | |
|---|---|---|
| ![Would buy](media/research/survey-would-buy.png) | ![Would pay more](media/research/survey-would-pay-more.png) | ![Benchmark](media/research/benchmark-ratings.png) |

## Repository contents

| Folder | Contents |
|---|---|
| [`docs/`](docs/) | The full A3 portfolio ([PDF](docs/Cleanstep-X_Portfolio.pdf)) and each page as an image in [`docs/pages/`](docs/pages/) |
| [`media/final-design/`](media/final-design/) | Final design drawings — annotated, detached and layered |
| [`media/sketches/`](media/sketches/) | Hand-drawn initial sketches, the ideation drawings and concept development |
| [`media/storyboard/`](media/storyboard/) | The six-panel use storyboard and its planning sketch |
| [`media/prototypes/`](media/prototypes/) | Lo-fi prototypes and the foam / hotwire / vacuum-forming workshop |
| [`media/research/`](media/research/) | Mind maps, survey and benchmarking |
| [`media/ai-renders/`](media/ai-renders/) | AI-generated visualisations (see below) |

## Lessons learned

**Prototype the risky part first.** The UV-light concept looked futuristic on paper, but one rough electronics prototype showed it would be bulky, heavy, fragile and impossible to waterproof — enough to drop it before investing more time.

**Turn requirements into numbers.** Writing a measurable specification for every requirement (pull-off force, wash cycles, release force) made the morphological iterations comparable, and made it clear when the final design was actually done.

## AI use

The images in [`media/ai-renders/`](media/ai-renders/) were generated with PromeAI from my own sketches, to visualise the concepts in 3D with the intended materials. They are labelled "AI render" in the portfolio. All research, sketches, prototypes, requirements and analysis are my own.

---

*Part of my engineering portfolio — see [more projects](https://github.com/XavierGoff).*
