# Flavors

- [Flavors](#flavors)
  - [Text-Only Flavor](#text-only-flavor)
    - [Alterations](#alterations)
    - [Alteration Stages](#alteration-stages)
  - [Hyperdiplomatic Flavor](#hyperdiplomatic-flavor)

The Hydra system is designed to allow scholars get to the maximum level of granularity, up to a hyperdiplomatic digital representation, as this is the most complex one and once you are able to get to it, you can also stop before. So, this does not imply you have to get to that level. You can use Hydra as fit to your project, from a minimalist approach to a full-fledged hyperdiplomatic representation. Or, you can start with a minimalist level and later progressively enrich it with more information. The flavor you pick is up to you.

Consider this **mock base text**:

```txt
"This hat is not yours;
yous is green", so he said.
So at last, he got
the hat back.
```

Say its manuscript is like in Figure 1:

![manuscript](img/this-hat-ill.png)

- _Figure 1 - Mock text manuscript_

According to the colors and writing tools, we distinguish these hands (hand names are just reusing the list in VE configuration, so we have _Goethe_, _Riemer_ and the like):

1. **grey pencil** (Goethe 1) for the base text and the first changes (inserting `red`, replacing `yours` with `ours` and `green` with `grey`).
2. **red ink** (Riemer 1) for `:` replacing `:`, `r` inserted in `yous`, the missing dot added above `i`.
3. **brown ink** (Goethe 2) for reordering `so he said`, replacing `So` with `Thus`, moving the comma from `last` to `Thus`, replacing `the` with `his`.
4. **pink ink** (Riemer 2) for the attention sign ("NB"=_nota bene_) over `at` (hinting at the comma, which is small enough to deserve this), and a suggested addition: `RED` before `hat`.
5. **green ink** (Geist) to discard the suggestion of `RED`, mark the text to be included in a collection with a special "orb" sign (top right corner) and give it a place in that collection (`21`).

Now, how we decide to encode this is a matter of choice. Scholars will just pick their flavor according to their intent. They might adopt a text-only focused encoding, which completely discards the visual layer; a text-focused encoding enriched with some visuals; a hyperdiplomatic transcription; or anything between these extremes.

Let us consider the two extremes, starting from the minimalist one.

---

## Text-Only Flavor

Let us start with the minimalist, text-only flavor. All what we want to represent is changes in text, i.e. the base text and its alterations.

So, we might encode these operations:

✋ **grey pencil (Goethe 1)**:

- ▶️ (1) **add** `red` before `hat`.
- ▶️ (2) **replace** `yours` with `ours`. Note that on the visual layer this is accomplished by just crossing `y` out; but in this flavor we are not interested in those details. We just focus on text.
- ▶️ (3) **replace** `green` with `grey`. Again, on the visual layer this is done by writing `ey` above `green`, but that's an unwanted detail.

✋ **red ink (Riemer 1)**:

- ▶️ (4) **replace** `;` with `:`. Here the visual layer just has a diagonal stroke on `,` and a dot written above.
- ▶️ (5) **replace** `yous` (a slip) with the correct `yours`. Again, the visual layer just writes the missing `r` above.
- 🔴 the red hand also adds the missing dot above `i`. This is not relevant as the intended text does not change; so we just ignore that.

✋ **brown ink (Goethe 2)**:

- ▶️ (6) **move** `said` before `he`.
- ▶️ (7) **replace** `So` with `Thus`.
- ▶️ (8) **move** comma from after `last` to after `Thus`.
- ▶️ (9) **replace** `the` with `his`.

✋ **pink ink (Riemer 2)**:

- 🔴 the pink attention sign is discarded as it has no effect on text. It's just a sign for the reader.
- ▶️ (10) **add** `RED` before `hat`.

✋ **green ink (Geist)**:

- ▶️ (11) **delete** `RED` before `hat` (the suggestion is discarded).
- 🔴 the "orb" and the epigram numbers are just metadata hinting at the selection of this text for a collection. They do not change the text, so we ignore them.

Using the **simple snapshot editor**, all what we need to do is pasting the base text and literally type (with the assistance of the editor) these operations :

```txt
$goethe1:hand
add "red " before hat at 1
replace yours with ours
replace green with grey
  - *version:=AS1

$riemer1:hand
replace ; with :
replace yous with yours
  - *version:=AS2

$goethe2:hand
move " said" after so
replace So with Thus
move , at 3 after Thus
replace the with his
  - *version:=AS3

$riemer2:hand
add "RED " before hat at 4
  - reason=proposal
  - *version:=AS4

$geist:hand
delete "RED "
  - reason=revert
  - *version:=AS5
```

> Of course you can just paste the whole operations text at once. Typing it one line at a time anyway is helpful if you want to experiment with the UX.

In the above text:

- each line starting with `$` starts a hand.
- all the following lines are operations, one per line.
- some operations are followed by features, one per line, starting with `-`.

The only features we add here are:

- `version`, to mark the alteration as a stage. As signaled by the prefixed `*`, this is a "global" feature, i.e. it injects into the text as a whole.
- `reason`, to specify the reason for an operation.

### Alterations

These operations generate 11 alterations (the alteration stages are marked with 🚩):

- **v1** (✋ Goethe 1)

```txt
"This red hat is not yours;
yous is green", so he said.
So at last, he got
the hat back.
```

- **v2**

```txt
"This red hat is not ours;
yous is green", so he said.
So at last, he got
the hat back.
```

- **v3** (🚩 AS1)

```txt
"This red hat is not ours;
yous is grey", so he said.
So at last, he got
the hat back.
```

- **v4** (✋ Riemer 1)

```txt
"This red hat is not ours:
yous is grey", so he said.
So at last, he got
the hat back.
```

- **v5** (🚩 AS2)

```txt
"This red hat is not ours:
yours is grey", so he said.
So at last, he got
the hat back.
```

- **v6** (✋ Goethe 2)

```txt
"This red hat is not ours:
yours is grey", so said he.
So at last, he got
the hat back.
```

- **v7**

```txt
"This red hat is not ours:
yours is grey", so said he.
Thus at last, he got
the hat back.
```

- **v8**

```txt
"This red hat is not ours:
yours is grey", so said he.
Thus, at last he got
the hat back.
```

- **v9** (🚩 AS3)

```txt
"This red hat is not ours:
yours is grey", so said he.
Thus, at last he got
his hat back.
```

- **v10** (✋ Riemer 2 - 🚩 AS4)

```txt
"This red hat is not ours:
yours is grey", so said he.
Thus, at last he got
his RED hat back.
```

- **v11** (✋ Geist - 🚩 AS5)

```txt
"This red hat is not ours:
yours is grey", so said he.
Thus, at last he got
his hat back.
```

Note that here we are just listing text. Operations anyway also inject annotations on top of it, here to mark the alteration stages (as global annotations referred to the whole text) and some of the text (for the reason of operations involving `RED`).

So, about 20 lines of human-friendly instructions are enough to generate 11 annotated full texts, among which 5 represent alteration stages, i.e. the traditional "versions" to be compared for that poem.

### Alteration Stages

Focusing on alteration stages, we have 5 of them (plus the base text `v0`):

- **v0**:

```txt
"This hat is not yours;
yous is green", so he said.
So at last, he got
the hat back.
```

- **v3** (🚩 AS1)

```txt
"This red hat is not ours;
yous is grey", so he said.
So at last, he got
the hat back.
```

- **v5** (🚩 AS2)

```txt
"This red hat is not ours:
yours is grey", so he said.
So at last, he got
the hat back.
```

- **v9** (🚩 AS3)

```txt
"This red hat is not ours:
yours is grey", so said he.
Thus, at last he got
his hat back.
```

- **v10** (🚩 AS4)

```txt
"This red hat is not ours:
yours is grey", so said he.
Thus, at last he got
his RED hat back.
```

- **v11** (🚩 AS5)

```txt
"This red hat is not ours:
yours is grey", so said he.
Thus, at last he got
his hat back.
```

---

## Hyperdiplomatic Flavor

Let us now consider the opposite extreme. We will start from the above operations and enrich them with additional features.

The **base text** is equal, except for the dot-less `i` of `is`:

```txt
"This hat ıs not yours;
yous is green", so he said.
So at last, he got
the hat back.
```

The **operations** are:

✋ **grey pencil (Goethe 1)**:

- ▶️ (1) **add** `red` before `hat`. 🪶 Add a snake-like callout with `red` above it, using the same black color of the base text, with these features (we also add a `log` feature because it's used in the visualization to help users understand what's going on during the animation):

```txt
- *log:="Add 'red' before hat."
- r_hints=snake-callout
- r_fore-color=black
- r_h-position=w
- r_h-offset-x=0.5tw
- r_t-position=nw
```

TODO

- ▶️ (2) **replace** `yours` with `ours`. Note that on the visual layer this is accomplished by just crossing `y` out; but in this flavor we are not interested in those details. We just focus on text.
- ▶️ (3) **replace** `green` with `grey`. Again, on the visual layer this is done by writing `ey` above `green`, but that's an unwanted detail.

✋ **red ink (Riemer 1)**:

- ▶️ (4) **replace** `;` with `:`. Here the visual layer just has a diagonal stroke on `,` and a dot written above.
- ▶️ (5) **replace** `yous` (a slip) with the correct `yours`. Again, the visual layer just writes the missing `r` above.
- 🔴 the red hand also adds the missing dot above `i`. This is not relevant as the intended text does not change; so we just ignore that.

✋ **brown ink (Goethe 2)**:

- ▶️ (6) **move** `said` before `he`.
- ▶️ (7) **replace** `So` with `Thus`.
- ▶️ (8) **move** comma from after `last` to after `Thus`.
- ▶️ (9) **replace** `the` with `his`.

✋ **pink ink (Riemer 2)**:

- 🔴 the pink attention sign is discarded as it has no effect on text. It's just a sign for the reader.
- ▶️ (10) **add** `RED` before `hat`.

✋ **green ink (Geist)**:

- ▶️ (11) **delete** `RED` before `hat` (the suggestion is discarded).
- 🔴 the "orb" and the epigram numbers are just metadata hinting at the selection of this text for a collection. They do not change the text, so we ignore them.

```txt
$goethe1:hand
add "red " before hat at 1
  - *log:="Add 'red' before hat."
  - r_hints=half-psi
  - r_fore-color=black
  - r_h-position=w
  - r_h-offset-x=0.3tw
  - r_t-position=nw
  - r_t-offset-x=0.5tw
  - r_font-size="15"
delete y at 1
  - *log:="Delete 'y' of 'yours' → 'ours'."
  - r_hints=diagonal-stroke-up
  - r_fore-color=black
  - r_h-scale-x="2"
replace een with ey
  - *log:="Replace 'een' with 'ey' → 'grey'."
  - r_t-position=n
  - r_font-size="18"
  - r_t-offset-x=-0.7tw
  - r_t-offset-y=0.25th
  - *version^=AS1

$riemer1:hand
replace ; with :
  - *log:="Cross ',' out and add '.' above → ':'."
  - r_hints=diagonal-stroke-down
  - r_fore-color=red
  - r_h-offset-y=0.3th
  - r_h-scale-x=1.5
  - r_h-scale-y=0.8
  - r_t-value=.
  - r_t-position=n
  - r_t-offset-y=0.25th
add r before s in yous
  - *log:="Add 'r' in 'yous' → 'yours'."
  - r_fore-color=red
  - r_t-position=nw
  - r_t-offset-y=0.25th
  - r_font-size="18"

$goethe2:hand
annotate so
  - *log:="Write '1' above 'so'."
  - r_hints=note-interlinear-above
  - r_h-position=n
  - note="1"
  - r_fore-color=brown
  @reorder
annotate said
  - *log:="Write '2' above 'said'."
  - r_hints=note-interlinear-above
  - r_h-position=n
  - note="2"
  - r_fore-color=brown
  @reorder
annotate he at 2
  - *log:="Write '3' above 'he'."
  - r_hints=note-interlinear-above
  - r_h-position=n
  - note="3"
  - r_fore-color=brown
  @reorder
move " said" after so
  - *log:="Move 'said' after 'so'."
  @reorder
annotate So
  - *log:="Box 'So'."
  - r_hints=box
  - r_fore-color=brown
  - r_h-scale-x=1.1
  - r_h-scale-y=1.1
  @replace-so
replace So with Thus
  - *log:="Replace 'So' with 'Thus'."
  - r_t-position=s
  - r_t-displaced-span=72x4
  - r_fore-color=brown
  @replace-so
annotate Thus
  - *log:="Box 'Thus'."
  - r_hints=box
  - r_fore-color=brown
  - r_h-scale-x=1.1
  - r_h-scale-y=1.1
delete , at 3
  - *log:="Cross ',' out after 'last'."
  - r_hints=diagonal-stroke-down
  - r_fore-color=brown
  - r_h-scale-x="2"
  - r_h-scale-y=0.7
  - r_h-offset-y=0.3th
  @move-comma
add , after Thus
  - *log:="Add ',' after 'Thus'."
  - r_fore-color=brown
  - r_t-position=e
  @move-comma
replace the with his
  - *log:="Replace 'the' with 'his'."
  - r_fore-color=brown
  - r_t-position=n
  - r_t-offset-y=0.3th
  - r_font-size="18"
  - *version:=AS3

$riemer2:hand
annotate "at" at 3
  - *log:="Call attention above 'at'."
  - r_hints=nota-bene
  - r_fore-color=pink
  - r_h-position=n
  - r_h-scale-x="1"
  - r_h-scale-y="1"
  - r_h-offset-y=0.25th
add "RED " before hat at 4
  - *log:="Add 'RED' before 'hat'."
  - reason=proposal
  - r_fore-color=pink
  - r_font-size="16"
  - r_t-position=n
  - r_t-offset-y=0.25th
  - *version:=AS4

$geist:hand
delete "RED "
  - *log:="Delete 'RED' before 'hat'."
  - reason=revert
  - r_fore-color=darkgreen
  - r_hints=diagonal-stroke-up
annotate :
  - *log:="Add collection marker."
  - r_hints=circle-dotted
  - r_fore-color=darkgreen
  - r_h-scale-x=2
  - r_h-scale-y=0.5
  - r_h-position=ne
  - r_h-offset-x=1tw
  - r_h-offset-y=0.75th
annotate "\"" at 1
  - *log:="Add collection marker."
  - r_hints=note-above
  - note=21
  - r_fore-color=darkgreen
  - r_h-position=w
  - r_h-offset-x=-0.5tw
  - r_h-rotation=-40
  - *version:=AS5
```

![rendition](img/this-hat-rend.png)
