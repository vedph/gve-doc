# Flavors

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
  - *version:=AS4
  - reason=proposal

$geist:hand
delete "RED "
  - *version:=AS5
  - reason=revert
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
