---
layout: page
permalink: /phd-defense/
title: PhD Defense
custom_title: PhD defense
description: Modeling Symbolic Music with Natural Language Processing Approaches
nav: false
_styles: .post-description {font-size:1.6rem;}
---

**Stream**
&nbsp;<a href="https://www.youtube.com/live/GrlGc6u14T4"><abbr class="badge rounded" style="background-color:#FF0000"><i class="fa-brands fa-youtube"></i></abbr></a>

**Slides**
&nbsp;<a href="{{ '/assets/pdf/dinhviettoan_le_defense_slides.pdf' | relative_url }}"><abbr class="badge rounded" style="background-color:#e66453">PDF</abbr></a>
&nbsp;<a href="{{ '/assets/slides/defense' | relative_url }}"><abbr class="badge rounded" style="background-color:#ebc934">Reveal.js</abbr></a>

**Manuscript**
&nbsp;<a href="{{ '/assets/pdf/dinhviettoan_le_thesis.pdf' | relative_url }}"><abbr class="badge rounded" style="background-color:#e66453">PDF</abbr></a>

**Abstract**<br>
Music is often described as a language because of its similarities to natural language. These include their respective representations through symbolic music notation and textual form. Therefore, the field of Music Information Retrieval (MIR) has often borrowed several tools from the Natural Language Processing (NLP) field to adapt them to process symbolic music data. In particular, this phenomenon has been increasingly popular with the breakthrough of Transformer models in the NLP field.

This thesis first provides a structured overview of adaptations of NLP methods developed in the MIR field for symbolic music processing. They are presented along three axes, each addressing the use of diverse representations of symbolic music at different levels. Symbolic music represented as sequential data has lead to the development of several tokenization strategies, which we propose to organize within a unified taxonomy. These representations are subsequently processed through models, such as recurrent or attention-based architectures initially developed for text data, giving rise to multiple adaptations for symbolic music processing. Finally, these abstract representations are used to perform tasks, where both parallels and distinctive characteristics emerge between MIR and NLP.

These aspects then structure the three technical contributions of this thesis. First, we study the expressiveness of sequential representations of music through the development of interval-based tokenization strategies, and the analysis of a subword tokenization strategy, Byte-Pair Encoding, applied to symbolic music tokens. We then propose a framework for model explainability which leads to the analysis of the attention mechanism of a Transformer-based model trained for functional harmony analysis. Finally, we develop a model adapted from NLP tools for a task of re-orchestration, framed as a case of multi-track music generation.

Ultimately, this thesis defends that NLP methods first remains a toolbox from which MIR studies can take some tools from. Beyond the analogies between music and natural language, the main motivation guiding a MIR study should be musical questions.

**Jury**

|_Reviewers_|
| [M. Xavier HINAUT](https://www.bordeaux-neurocampus.fr/staff/xavier-hinaut/) | Inria Bordeaux | Reviewer |
| [Ms. Cheng-Zhi Anna HUANG](https://czhuang.github.io/) | Massachusetts Institute of Technology | Reviewer |
|_Examiners_|
| [Ms. Chloé BRAUD](https://www.irit.fr/~Chloe.Braud/) | Institut de Recherche en Informatique de Toulouse | Examiner |
| [M. Emmanouil BENETOS](https://www.qmul.ac.uk/eecs/people/profiles/benetosemmanouil.html) | Queen Mary University of London | Examiner |
| [M. Marius BILASCO](https://pro.univ-lille.fr/marius-bilasco) | Université de Lille | Examiner |
| [M. Patrick BAS](https://pro.univ-lille.fr/patrick-bas) | Université de Lille | Examiner ; Jury President |
| _Thesis advisors_ |
| [M. Marc TOMMASI](https://chercheurs.lille.inria.fr/tommasi/) | Université de Lille | Co-director |
| [M. Louis BIGO](https://louisbigo.com/) | Université de Bordeaux | Co-director |
| [Ms. Mikaela KELLER](https://pro.univ-lille.fr/mikaela-keller) | Université de Lille | Co-advisor |
