<p align="right"><a href="https://github.com/SEMA-Lab">English</a> | <strong>Português</strong></p>

# SEMA-Lab

**Do dado ao significado: engenharia de contexto como evolução da engenharia de dados.**

<p align="center">
  <img src="./img/anfora-bm-1899-0721-3.jpg" alt="Ânfora ática de figuras negras: à direita, Aquiles se curva diante do túmulo de Pátroclo, um monte branco arredondado com uma serpente, sobre o qual paira o espírito do herói, armado e em miniatura" width="460">
</p>
<p align="center"><sub>
<strong>Aquiles junto ao <em>sēma</em> de Pátroclo.</strong> O <em>sēma</em> é o monte branco arredondado, à direita; sobre ele paira o espírito do herói.<br>
Ânfora ática de figuras negras, Pintor de Príamo, c. 520–510 a.C. <a href="https://www.britishmuseum.org/collection/object/G_1899-0721-3">British Museum, inv. 1899,0721.3</a>.<br>
Fotografia: ArchaiOptix / <a href="https://commons.wikimedia.org/wiki/File:Priamos_Painter_-_ABV_330_2_-_dragging_of_Hektor%C2%B4s_corpse_-_amazons_-_London_BM_1899-0721-3_-_03.jpg">Wikimedia Commons</a>, <a href="https://creativecommons.org/licenses/by-sa/4.0/deed.pt-br">CC BY-SA 4.0</a>, reduzida.
</sub></p>

## Por que "Sema"

Em grego antigo, **σῆμα** (*sēma*) é o sinal. É também o túmulo do herói: o monte coberto de pedras que se vê de longe e obriga quem passa a perguntar quem está ali.

Na *Ilíada*, Heitor imagina um navegante do futuro diante de um desses túmulos: "Este é o *sēma* de um homem que morreu há muito tempo" [1]. A pedra sozinha não diz nada. Ela vira *sēma* quando alguém sabe lê-la.

O mesmo vale para a pintura. Na ânfora acima, Aquiles se curva junto ao túmulo de Pátroclo, para onde arrastou o corpo de Heitor [2]. A Hydria de Münster, um vaso da mesma época, traz a mesma história [3]. Sobre ela, o helenista Gregory Nagy observa que a própria pintura poderia ser chamada, em grego, de *sēma*, tal como o túmulo de um herói [4]. Onde vemos um vaso, um grego podia ver um sinal. Para Nagy, o túmulo pintado na hydria é até "um 'sinal' do próprio significado" [5].

Dessa raiz vêm **semântica**, **semiótica** e **semáforo** [6][7].

Um dado sem contexto é uma pedra no caminho. Nosso trabalho é fazer dele um *sēma*.

## De onde viemos, para onde vamos

```mermaid
flowchart LR
    A[Banco de dados] --> B[Engenharia de dados] --> C[Governança de dados] --> D[Engenharia de contextos<br/>e significados]
    D --> E[Modelos e agentes de IA]
    D --> F[Gestão do conhecimento<br/>com grafos]
```

| Etapa | A pergunta |
|---|---|
| Banco de dados | Onde o dado está guardado? |
| Engenharia de dados | Como ele chega, íntegro e a tempo? |
| Governança de dados | De quem é, quem pode usar e o que quer dizer? |
| Engenharia de contextos e significados | O que uma pessoa ou um modelo precisa saber para interpretá-lo bem? |

Na última etapa, o significado é incorporado **em** modelos, por ajuste fino e contexto, e **como** modelos, em ontologias, grafos e critérios de decisão.

## Pesquisas em andamento

- **Engenharia de contexto:** fundamentos, medidas e governança do que se entrega a um modelo.
- **Dados sensíveis em português:** detecção de informação identificável e ensaios com dados sintéticos.
- **Agentes locais sobre dados públicos:** modelos pequenos, na própria máquina, que respondem a perguntas com consultas verificáveis. Repositório aberto: [labor-data-spark-agent](https://github.com/SEMA-Lab/labor-data-spark-agent), sobre o mercado de trabalho formal brasileiro.
- **Modelos de decisão e roteamento:** qual modelo usar em cada tarefa, considerando custo, qualidade e sigilo.
- **Grafos e conhecimento:** indexação de acervos em grafos e aprendizado sobre dados relacionais.

## Referências

1. HOMERO. *Ilíada* VII, 87–91. In: NAGY, Gregory (ed. geral). *The Ancient Greek Hero in 24 Hours: Sourcebook*. Center for Hellenic Studies; HarvardX, versão de 15 dez. 2020, p. 71 do PDF. Tradução nossa, a partir do inglês. O túmulo coberto de grandes pedras é o de Heitor: *Ilíada* XXIV, 797–801, p. 264.
2. BRITISH MUSEUM. [Ânfora 1899,0721.3](https://www.britishmuseum.org/collection/object/G_1899-0721-3). Descrição da cena: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Priamos_Painter_-_ABV_330_2_-_dragging_of_Hektor%C2%B4s_corpse_-_amazons_-_London_BM_1899-0721-3_-_03.jpg).
3. NAGY, Gregory. [An Apobatic Moment for Achilles as Athlete at the Festival of the Panathenaia](https://chs.harvard.edu/curated-article/gregory-nagy-an-apobatic-moment-for-achilles-as-athlete-at-the-festival-of-the-panathenaia). Center for Hellenic Studies, ilustração 2. Datação: [Beazley Archive, vaso 351201](https://www.carc.ox.ac.uk/record/34613F46-AF67-4634-B17B-1C95E192792B).
4. NAGY, Gregory. [The Ancient Greek Hero in 24 Hours](https://continuum.fas.harvard.edu/the-ancient-greek-hero-in-24-hours-abridged-2018-09-01), versão resumida on-line, 8§4.
5. *Ibid.*, 8§51. Tradução nossa.
6. NAGY, Gregory. "The Sign of the Hero: A Prologue to the *Hērōikos* of Philostratus". In: *Sourcebook* (ref. 1), p. 1011–1013: liga o verbo *sēmainein*, "dar um sinal, significar", a *semantics*.
7. Wiktionary, verbetes [semantics](https://en.wiktionary.org/wiki/semantics), [semiotics](https://en.wiktionary.org/wiki/semiotics) e [semaphore](https://en.wiktionary.org/wiki/semaphore).
