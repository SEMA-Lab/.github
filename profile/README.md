<p align="right"><strong>English</strong> | <a href="https://github.com/SEMA-Lab/.github/blob/main/profile/README.pt-BR.md">Português</a></p>

# SEMA-Lab

**From data to meaning: context engineering as the evolution of data engineering.**

<p align="center">
  <img src="./img/anfora-bm-1899-0721-3.jpg" alt="Attic black-figure amphora: on the right, Achilles bends down before the tomb of Patroclus, a rounded white mound with a snake, over which hovers the hero's spirit, armed and in miniature" width="460">
</p>
<p align="center"><sub>
<strong>Achilles at the <em>sēma</em> of Patroclus.</strong> The <em>sēma</em> is the rounded white mound on the right; the hero's spirit hovers over it.<br>
Attic black-figure amphora, Priam Painter, c. 520–510 BC. <a href="https://www.britishmuseum.org/collection/object/G_1899-0721-3">British Museum, inv. 1899,0721.3</a>.<br>
Photograph: ArchaiOptix / <a href="https://commons.wikimedia.org/wiki/File:Priamos_Painter_-_ABV_330_2_-_dragging_of_Hektor%C2%B4s_corpse_-_amazons_-_London_BM_1899-0721-3_-_03.jpg">Wikimedia Commons</a>, <a href="https://creativecommons.org/licenses/by-sa/4.0/deed.en">CC BY-SA 4.0</a>, resized.
</sub></p>

## Why "Sema"

In ancient Greek, **σῆμα** (*sēma*) means sign. It also means the tomb of a hero: the stone-covered mound that can be seen from afar and makes passers-by ask who lies there.

In the *Iliad*, Hector imagines a sailor of the future looking at one of these tombs: "This is the tomb [*sēma*] of a man who died a long time ago" [1]. The stone alone says nothing. It becomes a *sēma* when someone knows how to read it.

The same is true of painting. On the amphora above, Achilles bends down beside the tomb of Patroclus, to which he has dragged Hector's body [2]. The Münster Hydria, a vase from the same period, tells the same story [3]. Of that vase, the Hellenist Gregory Nagy writes that "this picture could be called in Greek a *sēma*, just as the tomb of a hero could be called a *sēma*" [4]. Where we see a vase, a Greek could see a sign. For Nagy, the tomb painted on the hydria is even "a 'sign' of meaning itself" [5].

From this root come **semantics**, **semiotics** and **semaphore** [6][7].

Data without context is a stone by the road. Our work is to make it a *sēma*.

## Where we come from, where we are going

```mermaid
flowchart LR
    A[Databases] --> B[Data engineering] --> C[Data governance] --> D[Engineering of contexts<br/>and meanings]
    D --> E[AI models and agents]
    D --> F[Knowledge management<br/>with graphs]
```

| Stage | The question |
|---|---|
| Databases | Where is the data stored? |
| Data engineering | How does it arrive, intact and on time? |
| Data governance | Whose is it, who may use it, and what does it mean? |
| Engineering of contexts and meanings | What does a person or a model need to know to interpret it well? |

In the last stage, meaning is built **into** models, through fine-tuning and context, and **as** models, in ontologies, graphs and decision criteria.

## Ongoing research

- **Context engineering:** foundations, measures and governance of what is given to a model.
- **Sensitive data in Portuguese:** detection of identifiable information and trials with synthetic data.
- **Local agents over public data:** small models, running on one's own machine, that answer questions with verifiable queries. Open repository: [labor-data-spark-agent](https://github.com/SEMA-Lab/labor-data-spark-agent), on the Brazilian formal labor market.
- **Decision models and routing:** which model to use for each task, considering cost, quality and confidentiality.
- **Graphs and knowledge:** indexing collections as graphs, and learning over relational data.

## References

1. HOMER. *Iliad* VII, 87–91. In: NAGY, Gregory (general ed.). *The Ancient Greek Hero in 24 Hours: Sourcebook*. Center for Hellenic Studies; HarvardX, version of 15 Dec. 2020, p. 71 of the PDF. The tomb covered with great stones is Hector's: *Iliad* XXIV, 797–801, p. 264.
2. BRITISH MUSEUM. [Amphora 1899,0721.3](https://www.britishmuseum.org/collection/object/G_1899-0721-3). Description of the scene: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Priamos_Painter_-_ABV_330_2_-_dragging_of_Hektor%C2%B4s_corpse_-_amazons_-_London_BM_1899-0721-3_-_03.jpg).
3. NAGY, Gregory. [An Apobatic Moment for Achilles as Athlete at the Festival of the Panathenaia](https://chs.harvard.edu/curated-article/gregory-nagy-an-apobatic-moment-for-achilles-as-athlete-at-the-festival-of-the-panathenaia). Center for Hellenic Studies, illustration 2. Dating: [Beazley Archive, vase 351201](https://www.carc.ox.ac.uk/record/34613F46-AF67-4634-B17B-1C95E192792B).
4. NAGY, Gregory. [The Ancient Greek Hero in 24 Hours](https://continuum.fas.harvard.edu/the-ancient-greek-hero-in-24-hours-abridged-2018-09-01), online abridged version, 8§4.
5. *Ibid.*, 8§51.
6. NAGY, Gregory. "The Sign of the Hero: A Prologue to the *Hērōikos* of Philostratus". In: *Sourcebook* (ref. 1), pp. 1011–1013: links the verb *sēmainein*, "to give a sign, to mean", to *semantics*.
7. Wiktionary, entries [semantics](https://en.wiktionary.org/wiki/semantics), [semiotics](https://en.wiktionary.org/wiki/semiotics) and [semaphore](https://en.wiktionary.org/wiki/semaphore).
