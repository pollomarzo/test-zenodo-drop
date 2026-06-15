---
title: This is the title of our awesome micropublication
abstract: |
    This is a 100-150 word summary of our research,[^scope] including the main objective, methods, key results, and conclusions. The abstract should provide readers with a clear overview of what the micropublication contains and its significance. Include the research question or hypothesis, the methodology employed, the key findings, and the main conclusions or implications of the work.[^data] This summary helps readers quickly assess whether the full content is relevant to their interests.

    [^scope]: A footnote inside the abstract — testing how the cover handles footnote markers and where the note text lands.

    [^data]: A second abstract footnote, to check spacing when more than one is present.
acknowledgments: |
    This work was supported by the Impact Scholars Program. We acknowledge the contributions of [former team members, teaching assistants, or mentors whose involvement does not meet the criteria of any authorship role].
parts:
  zenodo_extra_description: |
    This is the first paragraph of the extra Zenodo description.
    It should appear after the abstract and before the program attribution.

    This is the **second paragraph** — testing that multi-line content is handled correctly.
    The script should strip markup and emit plain text wrapped in `<p>` tags.
---

+++ { "part": "summary" }

```{image} ./poster_final.png
:alt: Poster summary
:width: 200px
:align: center
```

+++


# Description

description...

## level 2

some text


### level 3

some level 3 text

# level 1 again

In this section, we elaborate on our single claim, observation, or method being presented. Depending on the length of our Abstract, this section contains a maximum of 1350-1400 words.

We begin by providing context and background information, explaining why the research is important and what it aims to achieve. In the text, we remember to add citations to refer to the work of others, ensuring that proper credit is given and that the research is situated within the existing body of knowledge @pollockPracticalGuidanceCrafting2023. We do this using a bibliography file (`references.bib`), or linking directly to a DOI (like this @10.5334/dsj-2017-040).

We continue by outlining our research approach, mentioning the datasets, tools, theoretical frameworks, and analytical methods we have used. This provides readers with the necessary information to understand and potentially replicate our work.

We then describe our results clearly, concisely, and in a logical order. We use a single high-resolution figure to support the findings and reference it in the text (@figure-main A).

```{figure} figure.png
:name: figure-main
:alt: Multi-panel figure supporting the main findings

\
**A.** Here we describe panel A.
\
**B.** Here we describe panel B.
\
**C.** Here we describe panel C.
```

```{iframe} https://www.youtube.com/embed/sLHtY59F0jw
:width: 50%
:placeholder: ./poster_final.png

[Watch the presentation](https://www.youtube.com/watch?v=sLHtY59F0jw). This article was presented as part of a series of seminars chaired by scientists from Climatematch Academy's collaborating organizations, CMIP (Couple Model Intercomparison Project) and LEAP (Learning the Earth with Artificial Intelligence and Physics).
```

Finally, we interpret our results, discussing their implications and relevance to the field. We provide a clear takeaway message for the reader that summarizes the contribution of this micropublication.

