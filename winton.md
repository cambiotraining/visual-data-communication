---
title: "Winton Castle workshop"
subtitle: "Visual data communication: making figures that work. Wednesday 2 December 2026"
number-sections: false
toc: true
---

Welcome to the Translational Neuroscience festive retreat. This page has everything you need for the afternoon, so there is nothing to print. Keep it open on your laptop.

::: {.callout-tip}
#### This afternoon in one sentence

You will leave with a better version of a figure you actually need, and a quick way to test any figure you make from now on.
:::

## The afternoon

| Time | What happens |
|---|---|
| 13:30 | Welcome and warm-up: your figure in one sentence |
| 13:40 | Talk: what makes a figure work |
| 14:25 | Peer feedback on your figures, in groups of three |
| 14:50 | Plenary: what did we notice? |
| 15:00 | Break for tea, coffee and cake |
| 15:30 | Plan your makeover: choose Route A or Route B |
| 15:40 | Makeover sprint, with a pair check-in at about 16:10 |
| 16:40 | Before and after showcase |
| 16:55 | Wrap up and feedback survey |

Part 1 is about thinking and critique. Part 2 is about remaking.

## What to bring

- A charged laptop, with the software you normally use for figures: R, Python, GraphPad Prism, Excel, BioRender or anything else. The principles are the same in every tool.
- One draft figure from your own work, **and the data behind it saved on your laptop**, in case the Wi-Fi is slow.
- No figure of your own? That is fine. Use [Route A](#route-a-remake-a-gallery-figure) below.

## Five questions for any figure

Use these on each other's figures in Part 1, and on your own in Part 2. Work from the top: there is no point adjusting colours if the message is unclear.

::: {.five-q}
- **Message.** What should someone take away in five seconds?
- **Audience.** Who is it for, and what do they already know?
- **Chart.** Does the chart type fit the question?
- **Attention.** Where does the eye go first? Is that where the message is?
- **Integrity.** Is it honest, readable at its final size, and accessible?
:::

::: {.callout-important}
#### The five-second test

Show the figure to someone for five seconds, then hide it. Ask what they remember. If it is not your headline, the figure needs work.
:::

The [figure checklist](reference/checklist.qmd) breaks each question down into specific checks.

## Peer feedback (14:25)

In groups of three, take turns. About seven minutes each.

1. **Owner:** show your figure. Say nothing yet.
2. **Group:** five-second test. What did you take away?
3. **Owner:** now share the message you intended.
4. **Group:** work through the five questions.
5. **Owner:** write down your top three changes. You will use them after the break.

Giving feedback: start with what you took away, be specific ("my eye went to the legend first" beats "it's a bit busy"), and offer options rather than instructions. Receiving feedback: listen and take notes. If the figure needs explaining, it needs changing.

## Plan your makeover (15:30)

::: {.process}
<span class="step decide">1. Headline</span><span class="arrow">&rarr;</span>
<span class="step make">2. Sketch</span><span class="arrow">&rarr;</span>
<span class="step build">3. Build</span><span class="arrow">&rarr;</span>
<span class="step test">4. Test</span><span class="arrow">&rarr;</span>
<span class="step build">5. Refine</span>
:::

1. **Headline:** write the one-sentence message before you touch any software.
2. **Sketch:** two quick versions on paper. Which supports the headline better?
3. **Build:** a good order of work is chart type, then sorting, then grey and highlight, then labels, then the theme.
4. **Test:** five-second test with someone new at about 16:10.
5. **Refine:** act on what they said. Save your before and after side by side for the showcase.

Choose one of two routes.

### Route B: improve your own figure

This is the main route. Use the three changes from your peer feedback and work in whatever tool you normally use. If you get stuck, start with the four-step makeover:

::: {.before-after}
<div><span class="chip before">Before</span>

![](materials/images/makeover_1.png){fig-alt="Default bar chart of mean life expectancy by world region, with raw variable names as labels, alphabetical order and a legend that repeats the axis."}

</div>
<div><span class="chip after">After</span>

![](materials/images/col_bar.png){fig-alt="The same data as sorted horizontal bars, context regions in muted blue and Sub-Saharan Africa in red, with a headline, a marker for the highest region and the gap labelled sixteen years behind the highest region."}

</div>
:::

1. **Sort and flip:** order by value; horizontal bars give long names room.
2. **Grey and highlight:** everything grey, one colour for what the message is about.
3. **Headline:** make the title the message, not a description.
4. **Label directly:** put labels on the data and remove the legend.

### Route A: remake a gallery figure

No figure of your own, or prefer a practice run first? Pick a deliberately flawed figure, recreate it with the starter code, then make it better. The data comes from the course download:

<a href="https://github.com/cambiotraining/visual-data-communication/raw/main/data_visual-data-communication.zip">
  <button class="btn"><i class="fa fa-download"></i> Download data</button>
</a>

Unzip it so that you have a `data` folder next to your script. In Prism or Excel, open the CSV file named under each figure. When you have finished, compare your version with the notes in the [critique gallery](reference/gallery.qmd).

#### Figure A: income and child mortality in Brazil (two y axes)

![](materials/images/gallery_a.png){fig-alt="Line chart with two y axes: income per person in blue and child mortality in red for Brazil, 1960 to 2010. The lines cross at a point that has no meaning."}

Data: `gapminder_1960_2010.csv`, filtered to Brazil. A good challenge if your own work combines different measurements in one figure.

::: {.panel-tabset group="language"}
## R

```r
library(tidyverse)

gap <- read_csv("data/gapminder_1960_2010.csv")
brazil <- gap |> filter(country == "Brazil")

ggplot(brazil, aes(x = year)) +
  geom_line(aes(y = income_per_person), colour = "blue", linewidth = 1) +
  geom_line(aes(y = child_mortality * 60), colour = "red", linewidth = 1) +
  scale_y_continuous("income_per_person",
                     sec.axis = sec_axis(~ . / 60, name = "child_mortality")) +
  labs(title = "Figure A")
```

## Python

plotnine does not draw a second y axis, so this flawed version uses matplotlib. Your improved version can go back to plotnine.

```python
import pandas as pd
import matplotlib.pyplot as plt

gap = pd.read_csv("data/gapminder_1960_2010.csv")
brazil = gap[gap["country"] == "Brazil"]

fig, ax1 = plt.subplots(figsize=(7, 3.5))
ax1.plot(brazil["year"], brazil["income_per_person"], color="blue")
ax1.set_ylabel("income_per_person")
ax2 = ax1.twinx()
ax2.plot(brazil["year"], brazil["child_mortality"], color="red")
ax2.set_ylabel("child_mortality")
ax1.set_title("Figure A")
plt.show()
```
:::

#### Figure C: correlations between variables (rainbow heatmap)

![](materials/images/gallery_c.png){fig-alt="Heatmap of correlations between seven Gapminder variables using a rainbow colour scale, with rotated raw variable names."}

Data: `gapminder_2010.csv`. A good challenge for anyone who makes heatmaps or correlation matrices.

::: {.panel-tabset group="language"}
## R

```r
library(tidyverse)

gap2010 <- read_csv("data/gapminder_2010.csv")

cm <- gap2010 |>
  select(children_per_woman, life_expectancy, income_per_person, population,
         child_mortality, life_expectancy_female, life_expectancy_male) |>
  cor()

cm_long <- as_tibble(cm, rownames = "v1") |>
  pivot_longer(-v1, names_to = "v2", values_to = "r")

ggplot(cm_long, aes(x = v1, y = v2, fill = r)) +
  geom_tile() +
  scale_fill_gradientn(colours = rainbow(7)) +
  labs(title = "Figure C", x = NULL, y = NULL) +
  theme(axis.text.x = element_text(angle = 90, hjust = 1))
```

## Python

```python
import pandas as pd
from plotnine import *

gap2010 = pd.read_csv("data/gapminder_2010.csv")
cols = ["children_per_woman", "life_expectancy", "income_per_person", "population",
        "child_mortality", "life_expectancy_female", "life_expectancy_male"]

cm = (gap2010[cols].corr()
      .reset_index()
      .melt(id_vars="index", var_name="v2", value_name="r")
      .rename(columns={"index": "v1"}))

rainbow = ["#FF0000", "#FFDB00", "#49FF00", "#00FF92", "#0092FF", "#4900FF", "#FF00DB"]

p = (ggplot(cm, aes(x="v1", y="v2", fill="r"))
     + geom_tile()
     + scale_fill_gradientn(colors=rainbow)
     + labs(title="Figure C", x="", y="")
     + theme(axis_text_x=element_text(angle=90)))
p.show()
```
:::

#### Figure D: life expectancy in the Americas and Europe (too many lines)

![](materials/images/gallery_d.png){fig-alt="Line chart with one coloured line per country for over 80 countries, and a legend too large to read."}

Data: `gapminder_1960_2010.csv`. A good challenge for anyone with time courses or many participants.

::: {.panel-tabset group="language"}
## R

```r
library(tidyverse)

gap <- read_csv("data/gapminder_1960_2010.csv")

gap |>
  filter(world_region %in% c("america", "europe_central_asia")) |>
  ggplot(aes(x = year, y = life_expectancy, colour = country)) +
  geom_line() +
  labs(title = "Figure D")
```

## Python

```python
import pandas as pd
from plotnine import *

gap = pd.read_csv("data/gapminder_1960_2010.csv")
americas_europe = gap[gap["world_region"].isin(["america", "europe_central_asia"])]

p = (ggplot(americas_europe, aes(x="year", y="life_expectancy", colour="country"))
     + geom_line()
     + labs(title="Figure D"))
p.show()
```
:::

#### Figure E: beak depth in four groups of finches (bars and error bars)

![](materials/images/gallery_e.png){fig-alt="Bar chart of mean beak depth with standard error bars for four groups of finches, on a truncated y axis, so one group's bar is missing."}

Data: `finches.csv`. The most common figure in biomedical papers, and a good one to try in Prism or Excel.

::: {.panel-tabset group="language"}
## R

```r
library(tidyverse)

finches <- read_csv("data/finches.csv")

finch_summary <- finches |>
  group_by(group) |>
  summarise(m = mean(bdepth), se = sd(bdepth) / sqrt(n()))

ggplot(finch_summary, aes(x = group, y = m, fill = group)) +
  geom_col() +
  geom_errorbar(aes(ymin = m - se, ymax = m + se), width = 0.3) +
  coord_cartesian(ylim = c(8.5, 9.8)) +
  labs(title = "Figure E", y = "bdepth")
```

## Python

```python
import pandas as pd
from plotnine import *

finches = pd.read_csv("data/finches.csv")

finch_summary = (finches.groupby("group", as_index=False)
                 .agg(m=("bdepth", "mean"), sd=("bdepth", "std"), n=("bdepth", "size")))
finch_summary["se"] = finch_summary["sd"] / finch_summary["n"] ** 0.5

p = (ggplot(finch_summary, aes(x="group", y="m", fill="group"))
     + geom_col()
     + geom_errorbar(aes(ymin="m - se", ymax="m + se"), width=0.3)
     + coord_cartesian(ylim=(8.5, 9.8))
     + labs(title="Figure E", y="bdepth"))
p.show()
```
:::

In Prism, enter `bdepth` in a column table with one column per `group`. Then try a scatter dot plot with the mean instead of bars.

## Quick fixes in your own tool

The design is in the decisions, not the software.

| Tool | Quick wins |
|---|---|
| R or Python | The [Recipes](reference/recipes.qmd) page has short, copyable code for sorting, grey and highlight, direct labels, colour-blind safe palettes, panel letters and saving at the final size. |
| GraphPad Prism | Show every point: a scatter dot plot with the mean is often better than a bar with error bars. Recolour one data set to highlight it, and replace the legend with text labels. |
| Excel | Sort the data in the sheet before plotting. Click a bar twice to select only that bar, then recolour it. Delete the legend and add text boxes or data labels. |
| BioRender, Illustrator or Inkscape | Ideal for schematic panels and final layout. Keep the data panels in your analysis tool, so you can remake them if the data changes, and match fonts and colours across panels. |

## Your questions, answered

Before the retreat you asked about the topics below. Here is where each one is covered, today and on the main course site.

| You asked | Where to look |
|---|---|
| What type of graph is best for my data? | Talk. [Choose the chart by the question](design-process.qmd#choose-the-chart-by-the-question) and [Distributions](materials/distributions.qmd) |
| Colours, symbols and annotations | Talk. [Colour with purpose](materials/colour.qmd) and [Labels, titles and annotation](materials/labels-and-annotation.qmd) |
| Communicating the message without bias | Talk. [Honest scales and axes](materials/scales-and-axes.qmd) and the Integrity question |
| Multi-panel figures: how many panels, and in what order? | Talk and [below](#multi-panel-figures). [Multi-panel figures and export](materials/multi-panel-and-export.qmd) |
| Aesthetically pleasing and still accurate | Talk and [below](#beautiful-and-honest) |
| Thesis versus manuscript | Talk and [below](#thesis-paper-talk-or-poster) |

### Multi-panel figures

- **One figure, one story.** Every panel should support a single message. If a panel tells a different story, it is a different figure, or it belongs in the supplement.
- **How many panels?** There is no fixed number. A useful test: can you say in one sentence what each panel adds to the headline? If not, cut it or move it.
- **Order tells the story.** Readers go left to right, then top to bottom. Start with the panel that sets up the question (a design, a schematic or the overall pattern), and end with the panel that delivers the message.
- **Make panels agree.** Shared axes where values should be compared, the same colour for the same group in every panel, aligned edges, and panel letters (A, B, C) in the same place on each panel.
- **Two y axes?** Usually better as two aligned panels sharing the x axis. Compare Figure A in the gallery with this version:

![](materials/images/generated/brazil-panels.png){fig-alt="Two aligned panels sharing the year axis: income per person rising and child mortality falling in Brazil, 1960 to 2010."}

A finished two-panel example, where the order carries the story: the overall pattern first, then the twist within groups (Simpson's paradox).

![](materials/images/penguins_multipanel.png){fig-alt="Two panels of penguin bill measurements. Panel A pools all penguins and the trend looks negative; panel B splits by species and the trend is positive within each one."}

### Thesis, paper, talk or poster

The same result often needs a different figure for each place it appears.

| | Thesis | Journal article | Talk | Poster |
|---|---|---|---|---|
| Reader | Examiners, who read closely | Specialists, often skimming | An audience who sees it once | Passers-by, at a distance |
| Space | Generous: you can show more of the data and of your exploration | Tight: check the journal's figure widths, limits and file formats | One message per slide | Very limited text, large type |
| Size | Usually full text width | Single or double column; set the size before you build | Large text and thick lines | Readable from about two metres |
| Tip | Use one theme, font and palette across all chapters, and define it once in your code | Move supporting panels to the supplement | Reveal panels one at a time across slides | One headline figure, then supporting detail |

Whatever the destination: save at the final size, check it at 100% zoom, and keep the script so you can remake it.

### Beautiful and honest

Simplifying a figure is not the same as making it bare. Some evidence to bear in mind:

- Borkin and colleagues found that features such as colour and recognisable images made charts more memorable. Borkin MA et al. (2013) What Makes a Visualization Memorable? *IEEE Transactions on Visualization and Computer Graphics* 19(12): 2306 to 2315. <https://doi.org/10.1109/TVCG.2013.234>
- Bateman and colleagues found that embellished charts were interpreted as accurately as plain ones and were remembered better after two to three weeks. Bateman S et al. (2010) Useful junk? The effects of visual embellishment on comprehension and memorability of charts. *Proceedings of CHI 2010*: 2573 to 2582. <https://doi.org/10.1145/1753326.1753716>
- Stokes and colleagues found that readers preferred charts with more text annotation, and that the text shaped what they took away. Stokes C et al. (2023) Striking a Balance: Reader Takeaways and Preferences when Integrating Text and Charts. *IEEE Transactions on Visualization and Computer Graphics* 29(1). <https://doi.org/10.1109/TVCG.2022.3209383>
- For a readable review of what works and why: Franconeri SL et al. (2021) The Science of Visual Data Communication: What Works. *Psychological Science in the Public Interest* 22(3): 110 to 161. <https://doi.org/10.1177/15291006211051956>

The rule of thumb: decoration is fine when it supports the message and never distorts the data. Good colour, a clear hierarchy, generous spacing and careful type make a figure both more beautiful and easier to read.

Two finished figures in that spirit. The first traces two groups and labels them directly instead of using a legend. Notice the title: it makes a qualitative point rather than quoting a single average, because the gap between the lines changes with income, so one number would imply a steadiness the data do not have. That is the Integrity question at work.

![](materials/images/col_scatter.png){fig-alt="Scatter of income against life expectancy, Sub-Saharan Africa in red and the rest of the world in blue, each with a labelled trend line, titled: even at the same income, Sub-Saharan Africa's life expectancy is lower."}

![](materials/images/direct_labels.png){fig-alt="Line chart of life expectancy from 1960 to 2010 for six world regions, each line in its own colour and labelled directly at the right rather than with a legend."}

## Check your colours for colour vision deficiency

About 1 in 12 men and 1 in 200 women have a colour vision deficiency, most often confusing red and green. You can check any figure in a few seconds, without installing anything.

**In Chrome or Edge**

1. Open your figure in the browser: drag the PNG file into a new tab, or open this page.
2. Open DevTools: press F12, or Cmd + Option + I on a Mac.
3. In DevTools, open the menu (the three dots), then **More tools**, then **Rendering**.
4. Scroll to **Emulate vision deficiencies** and choose protanopia, deuteranopia, tritanopia or achromatopsia (no colour).
5. Can you still tell every group apart? If not, change the palette or add a second cue such as labels or shape.

**In code**

::: {.panel-tabset group="language"}
## R

```r
# install.packages("colorBlindness")
library(colorBlindness)
cvdPlot(p)   # p is your ggplot object
```

## Python

```python
# pip install colorspace imageio
from colorspace import cvd_image
cvd_image("my_figure.png", cvd=["deutan", "protan", "tritan", "desaturate"])
```
:::

A safe starting point for groups is the Okabe and Ito palette; for continuous data, viridis. See the [Colour with purpose](materials/colour.qmd) chapter and the [Recipes](reference/recipes.qmd) page.

## After today

- The full course, with R and Python on every page: [Visual Data Communication](index.md)
- [Figure checklist](reference/checklist.qmd), [Recipes](reference/recipes.qmd), [Critique gallery](reference/gallery.qmd) and [The makeover challenge](materials/makeover-challenge.qmd)
- Free book: Wilke CO, Fundamentals of Data Visualization. <https://clauswilke.com/dataviz/>

## Feedback

Please tell us how the afternoon went. It takes two minutes and helps us improve the session.

<a href="https://www.surveymonkey.com/r/WFYNGQQ">
  <button class="btn"><i class="fa fa-comment"></i> Feedback survey</button>
</a>

Questions after the retreat: Camice Revier, <cjr69@cam.ac.uk>
