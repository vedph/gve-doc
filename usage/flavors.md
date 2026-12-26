---
title: Flavors
layout: default
parent: Usage
nav_order: 7
---

# Flavors

- [Flavors](#flavors)
  - [Text-Only Flavor](#text-only-flavor)
    - [Alterations](#alterations)
    - [Alteration Stages](#alteration-stages)
  - [Hyperdiplomatic Flavor](#hyperdiplomatic-flavor)
    - [Rendition](#rendition)
    - [Hyperdiplomatic Flavor Full Code](#hyperdiplomatic-flavor-full-code)
  - [Side by Side](#side-by-side)
  - [Choosing your Strategy](#choosing-your-strategy)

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

- ▶️ (11) **delete** `RED` (the suggestion is discarded).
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

The **base text** is equal, except for the dot-less `i` of `is` in the second line:

```txt
"This hat is not yours;
yous ıs green", so he said.
So at last, he got
the hat back.
```

The **operations** are:

✋ **grey pencil (Goethe 1)**:

- ▶️ (1) **add** `red` before `hat`. To represent the visual layer, we add a snake-like callout with `red` above it, using the same black color of the base text, with these features (we also add a `log` feature because it's used in the visualization to help users understand what's going on during the animation), appended right after the operation's line:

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
```

The callout hint (`r_hints=half-psi`) is positioned to the left (`w`=west) ot the reference text (`hat`), slightly offset to the right (`r_h-offset-x=0.3tw` where `tw`=average text character width); the new text (`red`) is above to the left (`nw`), slightly offset to the right too, with a smaller text (`r_font-size`). _You do not need to remember or type all these feature names: just type a few characters_ from their label or ID and pick the desired item from the popup autocomplete list.

- ▶️ (2) in the text-only flavor this was a _replace_ (`yours` → `ours`). On the visual layer, this is indicated by just crossing `y` out. Here we want a faithful representation of the atomic operations suggested by signs; thus, we encode a **delete `y`** operation, whence `ours`:

```txt
delete y at 1
  - *log:="Delete 'y' of 'yours' → 'ours'."
  - r_hints=diagonal-stroke-up
  - r_fore-color=black
  - r_h-scale-x="2"
```

Here the hint is a diagonal stroke rising rightwards, like a slash `/`, on top of `y`. By default, a hint is positioned and sized as the bounding rectangle around the operation's reference text (here `y`); so, given that the stroke is just a line, we scale it horizontally to 200% (`r_h-scale-x="2"`) to make it thicker.

> Note that the diplomatic-wise formulation of the operation has the same effect (it generates exactly the same text as in the text-only flavor); yet it adds more information by telling how exactly this is represented on the manuscript. Sure, from an abstract point of view a replacement like `yours` → `ours` has the advantage of being immediately clear in its purpose; while a deletion of `y` means little, unless placed in its context (where `ours` follows). Anyway, from the point of view of the machine, placing this in context is a trivial computation; while we gain the information about how this is exactly represented in the manuscript (to which more rendition features will be added for visuals). Of course, whether this information is relevant or not it's up to our intent. The system is flexible enough to let you pick the desired flavor. In VE, the choice was for a hyperdiplomatic representation because manuscripts are often dense of annotations very hard to interpret; so, the closer to what we see on them, the better.

- ▶️ (3) in the text-only flavor this was a _replace_ (`green` with `grey`). On the visual layer this is done by writing `ey` above `green`. So we encode it as a **replace `een` with `ey`** operation:

```txt
replace een with ey
  - *log:="Replace 'een' with 'ey' → 'grey'."
  - r_t-position=n
  - r_font-size="18"
  - r_t-offset-x=-0.7tw
  - r_t-offset-y=0.25th
  - *version^=AS1
```

Here the new text `ey` is displayed above `green` (`r_t-position=n`), with a smaller size, slightly offset to the left (as by default the new text is horizontally centered vs. the reference bounding rectangle) and down. Of course, we might well omit such adjustments dropping offsets altogether; but here we want to get a close visual depiction of what is on the manuscript, even if using symbolic geometries.

✋ **red ink (Riemer 1)**:

- ▶️ (4) **replace** `;` with `:`. Here the visual layer just has a diagonal stroke on `,` and a dot written above.

```txt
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
```

The operation here is unchanged from the other flavor. We just add more features to exactly represent what's on the manuscript. There, the `,` of `;` is crossed out and a `.` is written above it, with the clear intent of representing this replacement. We are thus doing the same: the diagonal stroke crosses out the `,` and the textual value we display (`r_t-value`) is not the default `:` (which is the new text replacing the old one), but simply `.` (which is what is written on the manuscript). There, the two points of `:` are written with two different inks, by two distinct hands; and that's exactly what we encode visually, while still retaining the replacement operation at the text level.

- ▶️ (5) in text-only flavor, we replaced `yous` (a slip) with the correct `yours`. Again, the visual layer just writes the missing `r` above: **add** `r` before `s` in `yous`:

```txt
add r before s in yous
  - *log:="Add 'r' in 'yous' → 'yours'."
  - r_fore-color=red
  - r_t-position=nw
  - r_t-offset-y=0.25th
  - r_font-size="18"
```

- ▶️ (6) The red hand also adds the missing dot above `i`; this was irrelevant in the text-only flavor. Here instead we are encoding everything, so we add an **annotate ı** operation to add the dot above it:

```txt
annotate i in is at 2
  - *log:="Annotate 'i' in 'is' at 2."
  - r_hints=i-dot
  - r_fore-color=red
  - r_t-position=n
  - *version^=AS2
```

Note that by definition an annotate operation does not alter the text. It just alters metadata, i.e. features. Here, the i-dot hint represents the circle above (`r_t-position=n`) the dot-less `i`.

✋ **brown ink (Goethe 2)**:

In the text-only flavor we just encoded the text change: move `said` before `he`. On the manuscript, this reordering is represented by adding numbers on top of each word:

- so = 1
- he = 3
- said = 2

whence `so he said` → `so said he`. So here we do the same, with multiple operations logically grouped into one:

- ▶️ (7) **annotate** `so` with `1` above it:

```txt
annotate so
  @reorder
  - *log:="Write '1' above 'so'."
  - r_hints=note-interlinear-above
  - r_h-position=n
  - note="1"
  - r_fore-color=brown
```

> Here the hint contains a placeholder named `note`, designed to be filled with the value of the feature with the same name. This is why we add a `note` feature with the text to be displayed in the note hint.

- ▶️ (8) **annotate** `said` with `2` above it:

```txt
annotate said
  @reorder
  - *log:="Write '2' above 'said'."
  - r_hints=note-interlinear-above
  - r_h-position=n
  - note="2"
  - r_fore-color=brown
```

- ▶️ (9) **annotate** `he` with `3` above it:

```txt
  @reorder
  - *log:="Write '3' above 'he'."
  - r_hints=note-interlinear-above
  - r_h-position=n
  - note="3"
  - r_fore-color=brown
```

- ▶️ (10) **move** `said` after `so`: finally, we effectively change the text. The previous annotations affected only visuals; this last operation affects only text.

```txt
move " said" after so
  @reorder
  - *log:="Move 'said' after 'so'."
```

Here again in the text-only flavor we had a single replace operation (`So` → `Thus`). On the manuscript, this is peculiar: the writer boxed `So` and wrote `Thus` below the whole text, boxing it. So this suggests the intent of replacing `So` with `Thus`. In this flavor, we do exactly the same:

- ▶️ (11) **annotate** `So`:

```txt
annotate So
  @replace-so
  - *log:="Box 'So'."
  - r_hints=box
  - r_fore-color=brown
  - r_h-scale-x=1.1
  - r_h-scale-y=1.1
```

> Note that no position is specified for the box hint. This is because the default position is `o`=origin, meaning that the box will be drawn with the same size and position of the bounding box of `So`: and that's right what we want. The only adjustment is making the box slightly bigger (110%) so that its edges do not touch the enclosed text.

- ▶️ (12) **replace** `So` with `Thus`. Here we change the text:

```txt
replace So with Thus
  @replace-so
  - *log:="Replace 'So' with 'Thus'."
  - r_t-position=s
  - r_t-displaced-span=72x4
  - r_fore-color=brown
```

> The displaced span feature "displaces" the newly added text (`Thus`). This is required because its reference text is the text it replaces (`So`) and by default the hint (here the box) would be placed with reference to it. Here instead we must place it at the bottom; that's why we displace it by setting a different visual reference, 72x4. Here we just used the character ID 72 (=the first character of the last line) for a span of 4 characters (which is the length of `Thus`). The result is that we displace `Thus` at the bottom, while still referring it to `So`.

- ▶️ (13) **annotate** `Thus`: here we box the newly written `Thus`:

```txt
annotate Thus
  - *log:="Box 'Thus'."
  - r_hints=box
  - r_fore-color=brown
  - r_h-scale-x=1.1
  - r_h-scale-y=1.1
```

Here again we need to diverge from the text-only flavor. There we just adopted the minimalist encoding to represent the text change: moving the comma back. Here instead we want to be closer to the manuscript, where:

- the original comma sits still there, though crossed out.
- a new comma was written after `So`.

Thus:

- ▶️ (14) **delete** `,` at line 3:

```txt
delete , at 3
  @move-comma
  - *log:="Cross ',' out after 'last'."
  - r_hints=diagonal-stroke-down
  - r_fore-color=brown
  - r_h-scale-x="2"
  - r_h-scale-y=0.7
  - r_h-offset-y=0.3th
```

- ▶️ (15) **add** `,` after `Thus`:

```txt
add , after Thus
  @move-comma
  - *log:="Add ',' after 'Thus'."
  - r_fore-color=brown
  - r_t-position=e
  - r_t-displaced-span=54x1
```

> Here again notice another displacement: the comma in the text is added after `Thus`, but on the manuscript `Thus` is written at the bottom. So we need to refer the comma's position to another text (`So`).

- ▶️ (16) **replace** `the` with `his`. This is unchanged, except for adding rendition features so that a smaller brown `his` appears on top of `the`:

```txt
replace the with his
  - *log:="Replace 'the' with 'his'."
  - r_fore-color=brown
  - r_t-position=n
  - r_t-offset-y=0.3th
  - r_font-size="18"
  - *version:=AS3
```

✋ **pink ink (Riemer 2)**:

- ▶️ (17) Here again the pink attention sign was discarded in text-only flavor. Instead, here we represent it with **annotate** `at` at line 3 with a pink "nota bene" sign:

```txt
$riemer2:hand
annotate "at" at 3
  - *log:="Call attention above 'at'."
  - r_hints=nota-bene
  - r_fore-color=pink
  - r_h-position=n
  - r_h-scale-x="1"
  - r_h-scale-y="1"
  - r_h-offset-y=0.25th
```

- ▶️ (18) **add** `RED` before `hat`: this is unchanged except for rendition features:

```txt
add "RED " before hat at 4
  - *log:="Add 'RED' before 'hat'."
  - reason=proposal
  - r_fore-color=pink
  - r_font-size="16"
  - r_t-position=n
  - r_t-offset-y=0.25th
  - *version:=AS4
```

✋ **green ink (Geist)**:

- ▶️ (19) **delete** `RED` (the suggestion is discarded). The deletion is visually represented with a green diagonal stroke:

```txt
$geist:hand
delete "RED "
  - *log:="Delete 'RED' before 'hat'."
  - reason=revert
  - r_fore-color=darkgreen
  - r_hints=diagonal-stroke-up
```

The other signs were discarded in text-only. Here instead we represent them.

- ▶️ (20) **annotate** the last character of the first line with a green orb, a symbol whose purpose is to virtually group various texts in the same collection:

```txt
annotate :
  - *log:="Add collection marker."
  - r_hints=circle-dotted
  - r_fore-color=darkgreen
  - r_h-scale-x="2"
  - r_h-scale-y=0.5
  - r_h-position=ne
  - r_h-offset-x=1tw
  - r_h-offset-y=0.75th
```

- ▶️ (21) **annotate** the first character with a green number `21` (=the ordinal number of the text in the collection), rotated about 40 degrees counter-clockwise:

```txt
annotate "\"" at 1
  - *log:="Add collection marker."
  - r_hints=note-above
  - note="21"
  - r_fore-color=darkgreen
  - r_h-position=w
  - r_h-offset-x=-0.5tw
  - r_h-rotation=-40
  - *version:=AS5
```

### Rendition

Now that we have added rendition features for each operation, we can get an interactive, animated visualization which at its last stage looks like this:

![rendition](img/this-hat-rend.png)

Rather than a static facsimile, this is a faithful yet purely geometric and symbolic representation of the manuscript's signs: an animated diagram in which operational cues ("hints") appear sequentially in grouped sets, each culminating in an alteration stage.

Its core contribution lies in what it makes visible: each stage produces a full annotated text (as in the earlier flavor example), while the animation unwinds the reconstructed revisions to expose the exact transformation process behind them. In the fully interactive rendition, readers can further inspect hover-injected metadata, side-by-side diffs, and related views.

Crucially, this micro-genetic model does more than generate text variants; it reconstructs their sequence, imposing legible order on textual chaos, so end readers can actually follow how the work evolved.

### Hyperdiplomatic Flavor Full Code

Here is the full text representing operations for the hyperdiplomatic flavor. You can copy-paste this into the operations panel in the simple editor, provided that first you have copied the base text in the panel next to it.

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
annotate i in is at 2
  - *log:="Annotate 'i' in 'is' at 2."
  - r_hints=i-dot
  - r_fore-color=red
  - r_t-position=n
  - *version^=AS2

$goethe2:hand
annotate so
  @reorder
  - *log:="Write '1' above 'so'."
  - r_hints=note-interlinear-above
  - r_h-position=n
  - note="1"
  - r_fore-color=brown
annotate said
  @reorder
  - *log:="Write '2' above 'said'."
  - r_hints=note-interlinear-above
  - r_h-position=n
  - note="2"
  - r_fore-color=brown
annotate he at 2
  @reorder
  - *log:="Write '3' above 'he'."
  - r_hints=note-interlinear-above
  - r_h-position=n
  - note="3"
  - r_fore-color=brown
move " said" after so
  @reorder
  - *log:="Move 'said' after 'so'."
annotate So
  @replace-so
  - *log:="Box 'So'."
  - r_hints=box
  - r_fore-color=brown
  - r_h-scale-x=1.1
  - r_h-scale-y=1.1
replace So with Thus
  @replace-so
  - *log:="Replace 'So' with 'Thus'."
  - r_t-position=s
  - r_t-displaced-span=72x4
  - r_fore-color=brown
annotate Thus
  - *log:="Box 'Thus'."
  - r_hints=box
  - r_fore-color=brown
  - r_h-scale-x=1.1
  - r_h-scale-y=1.1
delete , at 3
  @move-comma
  - *log:="Cross ',' out after 'last'."
  - r_hints=diagonal-stroke-down
  - r_fore-color=brown
  - r_h-scale-x="2"
  - r_h-scale-y=0.7
  - r_h-offset-y=0.3th
add , after Thus
  @move-comma
  - *log:="Add ',' after 'Thus'."
  - r_fore-color=brown
  - r_t-position=e
  - r_t-displaced-span=54x1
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
  - r_h-scale-x="2"
  - r_h-scale-y=0.5
  - r_h-position=ne
  - r_h-offset-x=1tw
  - r_h-offset-y=0.75th
annotate "\"" at 1
  - *log:="Add collection marker."
  - r_hints=note-above
  - note="21"
  - r_fore-color=darkgreen
  - r_h-position=w
  - r_h-offset-x=-0.5tw
  - r_h-rotation=-40
  - *version:=AS5
```

## Side by Side

This table summarizes the operations of the two flavors sampled here:

| text-only                                    | hyperdiplomatic                |
| -------------------------------------------- | ------------------------------ |
| GREY                                         | GREY                           |
| 1 add "red" before "hat"                     | 1 add "red" before "hat"       |
| 2 replace "yours" with "ours"                | 2 delete "y" ("yours")         |
| 3 replace "green" with "gray"                | 3 replace "een" with "ey"      |
| RED                                          | RED                            |
| 4 replace ";" with ":"                       | 4 replace ";" with ":"         |
| 5 replace "yous" with "yours"                | 5 add "r" before "s" in "yous" |
|                                              | 6 annotate "i" (dotless)       |
| BROWN                                        | BROWN                          |
| 6 move "said" before "he"                    | 7 annotate "so" with "1"       |
|                                              | 8 annotate "said" with "2"     |
|                                              | 9 annotate "he" with "3"       |
|                                              | 10 move "said" after "so"      |
| 7 replace "So" with "Thus"                   | 11 annotate "So" (box)         |
|                                              | 12 replace "So" with "Thus"    |
|                                              | 13 annotate "Thus" (box)       |
| 8 move "," from after "last" to after "Thus" | 14 delete "," at 3             |
|                                              | 15 add "," after "Thus"        |
| 9 replace "the" with "his"                   | 16 replace "the" with "his"    |
| PINK                                         | PINK                           |
|                                              | 17 annotate "at" (nota bene)   |
| 10 add "RED" before "hat"                    | 18 add "RED" before "hat"      |
| GREEN                                        | GREEN                          |
| 11 delete "RED"                              | 19 delete "RED"                |
|                                              | 20 annotate last at 1 (orb)    |
|                                              | 21 annotate first at 1 (21)    |

There are 11 vs. 21 operations, but in both cases exactly the same 5 alteration stages, generated in slightly different ways and annotated with injected metadata. Alterations are just steps along a path leading to the next stage: here we are presenting two different paths, both leading through the same waypoints.

## Choosing your Strategy

So, if what we ultimately need is a set of alteration stages for each text one might ask what's the point of the yperdiplomatic choice. Even more generally, what's the point of this micro-genetic approach in defining text variations stemming from a single document? We carefully encode a sequence of operations generating alterations and stages even when all we need is those stages and we are not implying that operations were historically executed in that order.

Anyway, VE, which is the case study for building Hydra, chose a hyperdiplomatic approach because:

1. We design the model and its tooling for maximum flexibility and granularity. If a system can represent a hyperdiplomatic encoding natively, without workarounds or hacks, it reduces the risk of architectural dead ends when a project needs fine-grained genetic evidence. Reusable software is often stress-tested against extreme cases: if the model holds up there, it is more likely to generalize, though never automatically without trade-offs in authoring effort or editorial ergonomics. In Hydra, the hyperdiplomatic flavor is that upper bound, not a requirement. Scholars can pick a flavor suited to their goals, starting with a minimalist, text-only encoding, progressively enriching it, or stopping before full visual detail.
   - **When text-only is enough:** Clean fair copies, large-scale collation focused on variants rather than page layout, or teams without the bandwidth to curate visual annotations are better served by a text-only flavor.
   - **When hyperdiplomatic pays off:** Dense drafts with overlapping hands, ambiguous corrections, or paratextual marks, such as the Venetian Epigrams case study, where visual evidence helps justify editorial readings.

2. Many of VE manuscripts are genuinely difficult to read, and deciphering their marks is an act of interpretation. A single stroke can support competing hypotheses. Hydra is built to hold logically distinct layers of evidence within one coherent model while keeping them separable for querying and display:
   - **Surface evidence:** what is physically visible on the page;
   - **Interpretation:** what a mark is taken to mean in relation to a specific change;
   - **Textual consequence:** what alterations follow from that interpretation.

   > In Hydra, marks act as evidence for operations, which is why the model can attach rendition features directly to an operation; for example, recording that replacing `;` with `:` corresponds visually to a stroke on `,` and a dot above. This separation is conceptual and analytical rather than decoupled storage: rendition attributes (`r_*`, such as hints, offsets, or scaling) ride on the operation chain so they can be filtered or omitted in a text-only view, even when they are not core philological claims themselves. Likewise, shifting from a text-only replacement (`replace yours with ours`) to a hyperdiplomatic framing (`delete y` or `replace een with ey`) changes the _granularity of the edit_, not the underlying stage texts.

   Each operation transforms the text or its metadata along a chain built from a base text plus operations. Some resulting states are marked as alteration stages (versions), forming a document's constellation of versions, which can then be grouped with witnesses of the same epigram (an editorial abstraction).

   Even when our focus is that constellation and comparing versions across snapshots, we still need the micro-genetic layer. A compact chain of operations acts as the **recipe** that produces the versions and preserves their provenance. Without it, authoring and manually maintaining standalone TEI-style documents for every state would much more costly, and would still leave the editorial relationships between witnesses implicit.

   Crucially, encoding a sequence of operations does _not_ imply that Goethe (or any other scribe) executed every atomic edit in that order. At most, chronological claims apply to coarse alteration stages; individual edits are conventionally ordered (for instance, in reading order). It is safer to read the sequence as an analytical, information-adding progression: _a way to impose legible structure on dense revision states so readers can inspect how variants relate_.
