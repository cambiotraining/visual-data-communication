---
date: today
number-sections: false
---

```{=html}
<div class="author-byline">
<span class="author"><span class="author-name">Camice Revier</span> <span class="author-links"><a href="https://orcid.org/0000-0002-0194-9723" aria-label="ORCID for Camice Revier"><i class="fa-brands fa-orcid" style="color:#a6ce39"></i></a> <a href="https://github.com/camice" aria-label="GitHub profile of Camice Revier"><i class="fa-brands fa-github" style="color:#4078c0"></i></a> <a href="mailto:cjr69@cam.ac.uk" aria-label="Email Camice Revier"><i class="fa fa-envelope" style="color:#003E72"></i></a></span></span>
<span class="author"><span class="author-name">Hugo Tavares</span> <span class="author-links"><a href="https://orcid.org/0000-0001-9373-2726" aria-label="ORCID for Hugo Tavares"><i class="fa-brands fa-orcid" style="color:#a6ce39"></i></a> <a href="https://github.com/tavareshugo" aria-label="GitHub profile of Hugo Tavares"><i class="fa-brands fa-github" style="color:#4078c0"></i></a></span></span>
<span class="author"><span class="author-name">Matt Castle</span> <span class="author-links"><a href="https://orcid.org/0000-0002-9439-552X" aria-label="ORCID for Matt Castle"><i class="fa-brands fa-orcid" style="color:#a6ce39"></i></a></span></span>
<span class="author"><span class="author-name">Martin van Rongen</span> <span class="author-links"><a href="https://orcid.org/0000-0002-1441-367X" aria-label="ORCID for Martin van Rongen"><i class="fa-brands fa-orcid" style="color:#a6ce39"></i></a> <a href="https://github.com/mvanrongen" aria-label="GitHub profile of Martin van Rongen"><i class="fa-brands fa-github" style="color:#4078c0"></i></a> <a href="mailto:mv372@cam.ac.uk" aria-label="Email Martin van Rongen"><i class="fa fa-envelope" style="color:#003E72"></i></a></span></span>
<div class="author-affil">Cambridge Centre for Research Informatics Training, University of Cambridge</div>
</div>
```

# Welcome {.unnumbered}

::: {.before-after}
<div><span class="chip before">Before</span>

![](materials/images/makeover_1.png)

Default settings.</div>
<div><span class="chip after">After</span>

![](materials/images/makeover_4.png)

Same data, designed around one message.</div>
:::

By the end of this course you will be able to make changes like this one, in R or Python, and explain every decision.

## Overview

A good figure lets someone understand your result in seconds. A poor one hides it, misleads, or simply gets skipped. This course teaches you to design figures with a purpose, and to build them in **R** (with ggplot2) or **Python** (with plotnine).

We start from the message and the audience, not the software. You will learn how to choose a chart that fits your question, how to use colour, ordering and labelling to direct attention, and how to produce figures that are honest, accessible and reproducible.

::: {.callout-tip}
#### Learning objectives

- Distinguish between figures for exploring data and figures for explaining it.
- Choose a chart type that fits your question and your audience.
- Use colour, ordering and labelling to direct attention to your message.
- Build, refine and export figures in layers using ggplot2 or plotnine.
- Critique any figure using five simple questions.
:::

## Course map

The materials follow the same path as a figure: understand the data, design for the reader, then finish the figure properly.

```{=html}
<div class="course-map">
  <a class="card-link" href="materials/building-a-plot.html"><div class="map-card"><img src="materials/images/grammar_4.png" alt="Scatter plot built in layers"><div><div class="map-title">Foundations</div><p>Build any plot in layers with the grammar of graphics.</p></div></div></a>
  <a class="card-link" href="materials/distributions.html"><div class="map-card"><img src="materials/images/dist_options.png" alt="Four ways of showing a distribution"><div><div class="map-title">Explore your data</div><p>Distributions, relationships and change over time.</p></div></div></a>
  <a class="card-link" href="materials/ranking.html"><div class="map-card"><img src="materials/images/highlight_after.png" alt="Scatter plot with one group highlighted"><div><div class="map-title">Design for attention</div><p>Ordering, colour, labels and annotation.</p></div></div></a>
  <a class="card-link" href="materials/scales-and-axes.html"><div class="map-card"><img src="materials/images/small_multiples.png" alt="Small multiples of life expectancy"><div><div class="map-title">Finish your figures</div><p>Honest axes, multi-panel figures, export and a final makeover.</p></div></div></a>
</div>
```


## How to use these materials

Every code example is available in **R** and **Python**. Use the tabs above each code block to switch; your choice is remembered across pages.

Each chapter has the same structure:

- **Learning objectives** at the top, so you know where you are heading.
- Short explanations with worked examples you can copy and run.
- **Exercises** marked by level, from one star (getting started) to three stars (more challenging).
- Sections marked <span class="badge-ext">Extension</span> are optional, for when you finish early or want to go further. Everything else is needed for later chapters.
- **Key points** at the end, for quick revision.

### Ways this course is taught

| Format | What happens | Materials used |
|---|---|---|
| Half-day course | Talks and small group discussion of design principles | Slides; this site for further practice |
| Full-day course | Short talks alternating with four practical sessions | Slides and every chapter of this site |
| Workshop (3 hours) | A talk, peer feedback on your own figures, then a makeover sprint | Slides, the [checklist](reference/checklist.qmd) and [recipes](reference/recipes.qmd) |

The materials also work for self-study. Start with [The design process](design-process.qmd), then work through the chapters in order.

## Target audience

Researchers at any stage who need to communicate data: PhD students, postdocs and staff, from any discipline. The examples use social, health and biological data so that nobody needs specialist knowledge to follow them.

## Prerequisites

A basic working knowledge of either R or Python: you should be able to read a data file and run a few lines of code. If you are new to programming, CRIT runs introductory courses in both languages several times a year; see the [course timetable](https://www.training.cam.ac.uk/bioinformatics/Event-timetable).

## Authors

- **Camice Revier** <a href="https://orcid.org/0000-0002-0194-9723" aria-label="ORCID for Camice Revier"><i class="fa-brands fa-orcid" style="color:#a6ce39"></i></a> <a href="https://github.com/camice" aria-label="GitHub profile of Camice Revier"><i class="fa-brands fa-github" style="color:#4078c0"></i></a> <a href="mailto:cjr69@cam.ac.uk" aria-label="Email Camice Revier"><i class="fa fa-envelope" style="color:#003E72"></i></a> \
  _Affiliation_: Cambridge Centre for Research Informatics Training, University of Cambridge \
  _Roles_: conceptualisation; writing (redesign of the course and materials, version 2.0); coding
- **Hugo Tavares** <a href="https://orcid.org/0000-0001-9373-2726" aria-label="ORCID for Hugo Tavares"><i class="fa-brands fa-orcid" style="color:#a6ce39"></i></a> <a href="https://github.com/tavareshugo" aria-label="GitHub profile of Hugo Tavares"><i class="fa-brands fa-github" style="color:#4078c0"></i></a> \
  _Affiliation_: Cambridge Centre for Research Informatics Training, University of Cambridge \
  _Roles_: writing (review and editing); coding
- **Matt Castle** \
  _Affiliation_: Cambridge Centre for Research Informatics Training, University of Cambridge \
  _Roles_: conceptualisation
- **Martin van Rongen** <a href="https://orcid.org/0000-0002-1441-367X" aria-label="ORCID for Martin van Rongen"><i class="fa-brands fa-orcid" style="color:#a6ce39"></i></a> <a href="https://github.com/mvanrongen" aria-label="GitHub profile of Martin van Rongen"><i class="fa-brands fa-github" style="color:#4078c0"></i></a> <a href="mailto:mv372@cam.ac.uk" aria-label="Email Martin van Rongen"><i class="fa fa-envelope" style="color:#003E72"></i></a> \
  _Affiliation_: Cambridge Centre for Research Informatics Training, University of Cambridge \
  _Roles_: writing (original draft, version 1.0); conceptualisation; coding

Version 2.0 (2026) is a redesign of the original course, version 1.0, first written by Martin van Rongen.

### Citing this course

Revier C, Tavares H, Castle M, van Rongen M (2026). *Visual Data Communication: designing figures with purpose in R and Python*. Cambridge Centre for Research Informatics Training, University of Cambridge. <https://cambiotraining.github.io/visual-data-communication/>

## Data

The course uses three openly available datasets:

- **Palmer penguins**: body measurements for three penguin species [@horst2020].
- **Gapminder**: socioeconomic and health indicators by country, 1960 to 2010 [@gapminder].
- **Darwin's finches**: beak and body measurements from the Galápagos, from the earlier version of this course.
