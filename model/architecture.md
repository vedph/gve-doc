---
title: Architecture
layout: default
parent: Model
nav_order: 1
---

# VEdition Architecture

Goethe's Venetian Epigrams (VE) push the representational limits of conventional digital scholarly editions. Initially composed in 1790, the collection evolved over several years through writing, revision, and rearrangement, shaped by multiple hands, collaborative editorial interventions and even censorship. As it expanded from 55 epigrams in a travel notebook to 192 across 24 witnesses—including manuscripts, fair copies, and print editions—individual poems were repeatedly revised, supplemented, deleted, or reordered, entering or exiting the corpus.

Consequently, the identity of the VE cannot be fully captured by reconstructing a single authoritative text or simply comparing discrete textual states. Rather, it operates as a textum mobile whose aesthetic identity emerges through variation, recombination, and transformation (Zittel 2023). A critical digital edition must therefore go beyond merely documenting textual variants. So, how can computational models adequately represent texts whose identity resides not in fixed states, but in the ongoing operations and transformations that reshape them?

In a more traditional approach to genetic editions, one of the most popular approaches is based on a systematic comparison of different stages of what is regarded as the same text. Each stage is a text document on its own, and gets marked to explicitly define its differences with what is usually taken as a comparison. So, here markup becomes the link between these stages: in each document, tags mark portions which have been deleted or ad­ded with reference to another one. This is similar to a _diffing_ operation between two documents: we compare them, and whenever they diverge, we annotate the deviation type.

A big advantage of this approach is that it allows scholars to reuse models and tools created for traditional philo­logical scenarios, where we compare text witnesses to reconstruct a hypothetical text. In fact, here we mostly use mark­up from the Critical Edi­tion TEI module, adapting models designed for a single text with multiple witnesses to represent multiple stages of a text.

While this is a perfectly fine approach, the VEdition scenario poses serious issues for its practical application. The VE constellation has many manuscripts, contained in notebooks, letters, prints, or even sparse sheets (we name all these supports **text carriers** for short); and most of them are annotated by multiple hands to represent changes in their base text. So, here the micro-genesis of each document is essential to the reconstruction of all the text versions implied by these annotations. Not only a poem can appear in multiple carriers with variations; even in each single carrier, it often implies multiple alterations of its base text.

## A Graph of Entities

In a systematic comparison scenario, we would have to first consider all the attestations of what we can regard as the same epigram, which is a pure abstraction with no text. An **epigram** (or any other form recognized as a textual unit) is just an entity with a set of metadata attached to a group of text versions. Then, we would also have to consider all the alterations implied by annotations in each of its manuscripts.

Annotations suggest multiple **alterations** of the base text, that we can group into proper self-standing text versions, as inferred by combining diplomatic and textual evidence: alterations (like adding a comma, replacing a word, deleting another one, etc.) accumulate their effects, up to points which mark stages across the path defined by text transformations. Each of these points corresponds to a **text version**.

In practice this means that every epigram is attested by multiple variations in different carriers; in turn, each of these variations often implies multiple alterations of the base text; and among them, some represent the last step of a process leading to what we can regard as a version both on diplomatic and textual grounds. An epigram can have dozens of variations, having dozens of micro alterations and versions (essentially **alteration stages**) representing their accumulation.

Each of these manuscripts literally captures in a sort of photographic **snapshot** a specific moment in the creative process of their specific text, freezing in it all the accumulated changes in its micro-genesis. Yet, the variants from each snapshot are in turn part of a larger constellation of epigrams, variously arranged in multiple, overlapping **collections**, some material (like those defined by the sequence of poems in a notebook), others just virtual (like those represented by different set of numbering or grouping signs added to them).

Figure 1 summarizes the data architecture designed to represent our data:

![data entities](img/data-entities.png)

- _Figure 1: main entities in VEdition architecture_

In the diagram, green rectangles represent material entities, while rounded rectangles represent immaterial entities.

Note that the relationship between a material entity and a text can be complex: a version, which is a concrete entity, and as such has a facsimile image, often represents multiple alterations of a base text, rather than just a single text (like in a printed page).

It is up to scholarly interpretation to reconstruct the various alteration stages of a version according to the annotations read on it. So versions have a 1:N relationship with text, and when this relationship is not 1:1, text always derives from a reconstruction, whatever its complexity level.

So, in this architecture the notion of "text" is rather sparse:

- _an epigram contains many versions_. These are material entities (a text with annotations), but the texts they represent are immaterial whenever alterations are implied by annotations.
- _a version is the ending stage of many accumulated alterations_. These are reconstructions, based on diplomatic and philological evidence.
- _each single alteration_ represents a single change in the text, as suggested by annotations on top of it.
- _a collection contains selected versions_, usually in a specific order.

For consistency and generalization, this model applies to all texts, even in the case of printed editions or simple manuscripts with no annotations, where a version is just a single text, and thus there is no true alteration.

## Embracing Change

Thus, VEdition data are highly peculiar because here we cannot define a linear evolution of a work, not even with branching. This is rather a constellation of texts, grouped into variations on a same epigram, scattered across multiple text carriers and variously assembled in different collections. Rather than a genetic tree, here we deal with a graph of interconnected texts.

Also, many of these texts are reconstructions, alteration stages based on annotations found in snapshots, which witness the creative process behind each composition at a given (often undetermined) time. The best we can do to provide a faithful representation of this complex constellation is to map it with the maximum level of granularity, fully describing each version, both on the textual and visual side, with focus on the process which generates it.

In this context, an approach based on a systematic comparison of statically defined texts would be difficult to afford. Texts here are the products of dozens of alterations for each version, which in turn belong to each epigram. The Cartesian product of all the comparisons resulting from these entities would be enough to discourage such an attempt, at least if conducted manually.

Additionally, this approach would not be ideal with relation to the highly dynamic nature of this "work". This is not a unitary literary work progressing over time, but rather a set of variations of a set of related texts; and manuscripts do witness an extensive alteration process in the creation of most of them. These alterations can be reconstructed from annotations, which hint at the genetic process behind each text version, rather than on its "final" stage, which in most cases is not even defined.

In such an elusive scenario, where everything dynamically changes like within a living organism, we need a dramatic focus shift to embrace this dynamism, rather than fighting it. Instead of trying to systematically align all these slippery "ghost" texts and leave to readers to task to mentally figure out the creative process behind their network of differences, we switch focus from the _effect_ to the _cause_. All our alterations are the effect of a creative process which transforms each single text in its manuscript: and that's exactly what we're going to target.

Our carriers with all their chaotic annotations are the witness of a creative process, and all the variations we collect and align are just its effects. In this digital edition, time can no longer be our enemy, but our ally. The same time which accumulated all those changes on a text, making it a puzzle for scholarly interpretation, can be the key to a more effective model of the creative process behind all this complexity.

So, in our model we are going to represent all the entities described above (Figure 1), with a special focus to snapshots, which are the most complex one, composed of a lot of moving parts.

This is why modeling in this project has been developed bottom-up, starting with _snapshots_ and their alterations, and then integrating them within the larger network of entities which orbit around them, like versions, epigrams, carriers and collections. Without snapshots, which contain the "recipe" for building versions, we have no versions; and without versions, we cannot define higher-level entities based on them.
