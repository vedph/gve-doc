---
title: "Editor - Snapshot Part"
layout: default
parent: Usage
nav_order: 3
---

- [Editor - Snapshot Part](#editor---snapshot-part)
  - [Key Concepts](#key-concepts)
    - [Base Text and Characters](#base-text-and-characters)
    - [Operations](#operations)
    - [Versions](#versions)
    - [Features](#features)
    - [Sources, Rank, and Groups](#sources-rank-and-groups)
  - [Editor UI](#editor-ui)
  - [Simple Editor](#simple-editor)
    - [Text Pane](#text-pane)
    - [Operations Pane](#operations-pane)
    - [How Your Edits Are Kept](#how-your-edits-are-kept)
  - [Advanced Editor](#advanced-editor)
    - [Text Tab](#text-tab)
    - [Operations Tab](#operations-tab)
    - [Operation Editor](#operation-editor)
    - [Features Editor](#features-editor)
    - [Result](#result)
  - [Text Views](#text-views)
  - [Rendition](#rendition)
  - [Keyboard Shortcuts](#keyboard-shortcuts)
  - [DSL Reference](#dsl-reference)
    - [Lines](#lines)
    - [Text Values](#text-values)
    - [Operation Lines](#operation-lines)
    - [References](#references)
    - [Source Lines](#source-lines)
    - [Feature and Group Lines](#feature-and-group-lines)
    - [A Complete Example](#a-complete-example)
  - [Messages and Troubleshooting](#messages-and-troubleshooting)

# Editor - Snapshot Part

The snapshot part is the core of a GVE edition. It implements the [snapshot model](../model/snapshot.md): a **base text**, plus the **operations** which transform it into its later versions. Each operation carries metadata describing it, including its visual appearance on the document.

You can edit a snapshot in two ways, which work on the same data and can be freely alternated:

- the **simple editor**, where you write operations as short lines of text, like `replace "sample" with "test"`, while seeing the text they apply to. This is the fastest way for most of the work.
- the **advanced editor**, where you edit operations one at a time in forms, and inspect the result of each operation in detail.

Below both editors there is always the **rendition**, an animated view of the text changing through its versions.

## Key Concepts

### Base Text and Characters

The **base text** is the text you start from, usually entered once, as the first thing. Every character in it has a numeric **ID**, starting from 1, shown below the character. IDs never change and are never reused:

- characters added by operations get new IDs, following the highest one.
- deleted characters keep their IDs. Even if the same character is later added again in the same place, it is a new character, with a new ID. This mirrors a sheet of paper, where whatever is written stays there, even when crossed out.

So, IDs are progressive in the base text, but later versions may have gaps, or IDs out of order: never assume that they are consecutive.

The end of each line is a line feed character, shown as `↓`.

### Operations

Each operation takes a text (its **input**) and produces another one (its **output**). There are 8 types:

| type        | simple editor     | what it does                                              |
| ----------- | ----------------- | --------------------------------------------------------- |
| annotate    | `annotate`        | attaches metadata to a span of text, or to the whole text |
| replace     | `replace`         | replaces a span with a new text                           |
| delete      | `delete`          | deletes a span                                            |
| add-before  | `add ... before`  | adds a new text before a character                        |
| add-after   | `add ... after`   | adds a new text after a character                         |
| move-before | `move ... before` | moves a span before a character                           |
| move-after  | `move ... after`  | moves a span after a character                            |
| swap        | `swap`            | swaps two spans                                           |

⚠️ **Annotate is the only type which does not change the text.** Choose the type by this rule, whatever the visual appearance:

- if the text does not change, it is an annotation, even when the sign looks like text: e.g. numbers written above some words to reorder them, or a letter numbering an epigram in a collection.
- if the text changes, even by a single character, it is not an annotation.

### Versions

Each version of the text has a **tag**: `v0` is the base text, `v1` the output of the first operation, `v2` that of the second, and so on. Normally, each operation takes as its input the output of the previous one.

Most outputs are just alterations, steps towards a meaningful state of the text. The alterations which represent a real [alteration stage](../model/snapshot.md#alteration-stages) are marked as such by adding to its operation a global `version` feature, with the stage label as its value (e.g. `AS1`). You can jump directly to staged versions in the result and in the rendition.

> In rare cases you may want several changes to start from the same text, rather than following each other. You can then set the **input tag** of an operation to an earlier version (branching). The output tag is assigned automatically: set it only in special cases.

### Features

Features are the metadata of an operation: name=value pairs which describe its meaning (e.g. an editorial comment) and its visual layer (e.g. color, position, hints drawn on the text). Your project defines the names, and for many of them a list of values to pick from.

When an operation runs, its features are injected into its output: into the characters it affects, or, for global features, into the output text as a whole. How they combine with the features already present depends on:

- the **set policy**:
  - _multiple_: the feature is added, even when a feature with the same name is already present.
  - _single_: the feature replaces any feature with the same name.
  - _single-first_: the first value replaces any feature with the same name; the next values are added.
- the **flags**:
  - _negated_: removes the feature with that name (and value, if given), instead of adding it.
  - _global_: applies to the whole output text, rather than to the characters.
  - _short-lived_: applies only to this operation's output, and is removed by the next operation.

See [operations](../model/snapshot.md#operations) for more details, and the [conventions](gve-conventions.md) for the features used in GVE projects. Two features are worth knowing from the start:

- `log`: a global feature summarizing in plain words what the operation does. It is shown while playing the rendition.
- `version`: the global feature marking an alteration stage (see above).

### Sources, Rank, and Groups

- **Sources**: who or what made the change. Each has a type (e.g. a hand) and an ID (e.g. the author), plus an optional rank and note.
- **Rank**: how certain the operation is. 0 means not specified; by convention, 1 is sure, 2 probable, 3 dubious, and so on.
- **Group ID**: a short label you choose to bind logically connected operations. For instance, when numbers written above 3 words mean that they must be reordered, you have 3 annotations (the numbers) and a move (the reordering): you can give all of them the group `reorder`.

## Editor UI

![the snapshot editor](img/ed-snapshot-overview.png)

The editor fills a fixed height in the page. At the top are the tabs of the two editors (_simple_ and _advanced_), and a toolbar with:

- **maximize** (↗): fills the whole browser window with the editor; click it again to restore it.
- **swap panes** (⇄, only in the simple editor): swaps the text and operations panes, putting the operations at the left and the text at the right (or the operations on top, when the editor is narrow); click it again to restore them. Your choice is remembered by the browser.
- **close**: closes the editor, discarding your unsaved changes.
- **save**: saves the snapshot. It is disabled while the snapshot is not valid (e.g. it has no base text) or while operations are running. It is not shown when you are not allowed to edit.

The **rendition** is at the bottom. Drag the bar between the editors and the rendition to resize them (or click it and use the arrow keys); the size is remembered.

A thin progress bar moving along the top edge means that the operations are running on the server.

Only the save button saves your changes; switching tabs keeps them.

**Quick Start**:

1. Open the _simple_ tab. If the snapshot is new, type or paste the base text in the box at the left, and click _set base text_.
2. In the pane at the right, write one operation per line, e.g. `replace ; at 4 with :`. The text at the left shows the text the operation applies to, highlighting what it refers to.
3. Below each operation, add its features, one per line, starting with `-`: e.g. `- r_fore-color=orange`. Press **Ctrl+Space** whenever you want a list of choices.
4. Run the operations with the ▶ button (or **Alt+Shift+R**), and check the result in the rendition.
5. Click **save**.

Switch to the advanced editor when you prefer forms, need to add features or sources to many operations at once, or want to inspect each character of a result.

> In the simple editor, adding features to many operations at once can be easily done by just copy-pasting them. As for sources, they precede the list of operations they apply to, so they can be specified just once.

---

## Simple Editor

![the simple editor](img/ed-snapshot-simple.png)

The simple editor has two panes side by side (one above the other when the editor is narrow): the text pane at the left, and the operations pane at the right. Drag the bar between them to resize them. To have the operations at the left, click the **swap panes** button (⇄) in the toolbar.

### Text Pane

The text pane shows any version of the text in a [text view](#text-views). When the snapshot has no base text yet, it shows instead a box where you type or paste it, with a _set base text_ button.

When the caret is on an operation in the operations pane, the text pane shows the operation's input version, highlighting the text the operation refers to. For a move or a swap, the destination or the second span is highlighted too. In the figure above, the caret is on the `replace` operation, and the semicolon it replaces is highlighted.

The status bar below the text has:

- the **version** selector, with buttons for the previous and next version. You can look at any version, but the highlights appear only in the input version of the current operation. Versions are computed in your browser as you type, so they are up to date even before you run the operations.
- **new base text**: opens a box with the current base text, to change it. ⚠️ _Setting a new base text removes all the operations_ (after asking for confirmation), because they depend on the text. To keep your work:
  1. copy all the operations text (Ctrl+A, then Ctrl+C in the operations pane);
  2. set the new base text;
  3. paste the operations back. As they find their text by searching it, most of them will still work; those which no longer find their text are flagged as errors.
- **run operations** (▶): runs the operations on the server, updating the rendition and the result.

### Operations Pane

The operations pane is a code editor where you write the operations in the language described in the [DSL reference](#dsl-reference). For instance:

```txt
replace ; at 4 with :
  - r_hints=diagonal-stroke-down
  - r_fore-color=orange
  - *log:="Replace semicolon with colon."
```

You can use the usual commands of code editors (e.g. Ctrl+Z to undo, Ctrl+F to find). The pane also helps you as you type:

- **colors** distinguish keywords, texts, features, sources, and comments.
- **completions** appear automatically, or when you press **Ctrl+Space**. They offer:
  - operation verbs and keywords;
  - the words of the input text, to refer to them;
  - feature names, with their labels (picking a name also inserts its usual operator);
  - feature values, with a preview of hints;
  - source IDs and types, group IDs, and version tags.

  Press Enter or Tab to accept a completion.

  ![completions](img/ed-snapshot-completion.png)

- **hover** with the mouse on any part of a line to get an explanation of it.
- **next:** in the status bar lists what can follow the caret: click an item to insert it. Items like `N`, `"text"`, or `"value"` just tell you what to type there.

At its right end, the status bar also has:

- **zoom** (🔍): drag the slider to enlarge or reduce the text of the operations (from 50% to 300%); the reset button (↺) brings it back to 100%.
- **supply logs** (☰+): adds a log to each operation which has none. The log is a `*log` feature whose text is the operation itself, with its texts in single quotes, a capital first letter, and a final dot. It is added as the first line below the operation, or below its group line, if any. E.g.:

  ```txt
  add "the " before "red"
    @my-group
    - r_fore-color=brown
  ```

  becomes:

  ```txt
  add "the " before "red"
    @my-group
    - *log:="Add 'the' before 'red'."
    - r_fore-color=brown
  ```

  Operations which already have a log, or which have errors, are left untouched. Edit the added logs as you like; to remove them all at once, just undo (Ctrl+Z).
- the **position** of the operation where the caret is, among all the operations: e.g. `2/5` means that you are on the second of 5 operations. When the caret is not on an operation (e.g. on a comment before the first one), you see `-/5`.

Problems are **underlined**: in red for errors, in yellow for warnings. Hover on an underline to read the message. The status bar shows the caret position (line and column) and the count of errors and warnings. Click the counts (or press F8) to go to the next problem.

![a problem](img/ed-snapshot-problem.png)

Errors include both mistakes in writing a line (e.g. a missing keyword) and operations which cannot work. For example, in the figure the text `Goethe` is not found in the operation's input version. A warning is e.g. a text found more than once, where the first occurrence is used (see [references](#references)).

### How Your Edits Are Kept

- A moment after you stop typing, valid operations are stored in the snapshot, so you see them immediately in the advanced editor. If _auto-run_ is on (in the advanced editor), they are also run. Remember that nothing is saved until you click save.
- Your text keeps its comments, blank lines, and layout as long as you edit the operations here. If you change the operations in the advanced editor, the text is rewritten from them.
- Operations keep their identity while you edit them, so their data which cannot be shown in the text are preserved.
- While the text has errors, it is not stored. If you switch to the advanced tab or click save in this state, you are asked whether to **discard** your changes (going back to the last valid operations, and losing comments) or **stay** to fix them. Running the operations is not possible until you fix the errors.

---

## Advanced Editor

The advanced editor has two tabs, _text_ and _operations_, followed by the [result](#result) of the last run.

### Text Tab

The text tab has the collapsible **base text** panel. Expand it to:

- click _base text_ to type or paste the base text in a dialog. ⚠️ As in the simple editor, setting the base text removes all the operations.
- copy the base text.
- see the base text in a [text view](#text-views). The coordinates of the span you select there (like `7×2`) are used as the coordinates of the next operation you add.

### Operations Tab

![operations list](img/ed-snapshot-adv-ops.png)

The toolbar contains, from left to right:

- **feat. details**: shows the features (name=value) of each operation in the list, instead of their count and the input and output tags.
- **auto-run**: runs the operations after each change. It also previews the operation you are editing.
- **copy DSL**: copies all the operations as text in the [backend DSL](../model/snapshot.md#operations-dsl), a language different from that of the simple editor. You can paste it in the batch dialog of another snapshot.
- **copy JSON**: copies the base text and the operations in JSON format, for technical uses.
- **clear**: removes all the operations, after asking for confirmation.
- **batch**: opens a dialog where you paste operations written in the backend DSL, to append them to the list.
- **operations range**: type the numbers of some operations, like `2, 5-7, 9`. Then click the people icon to add a source to all of them, or the pen icon (or press Enter) to add features. The targeted operations are highlighted. The new items are added even when an operation already has them, so check the result.
- **run** (Alt+Shift+R): runs all the operations.
- **operation** (Alt+Shift+N): adds a new operation at the end of the list (once the base text is set).

The list has one row per operation, in execution order. Its columns are:

- **nr.**: the position of the operation, which changes when you move or delete operations.
- the action buttons: edit, delete, run up to this operation, duplicate, move up, move down.
- **ID**: assigned automatically.
- **type**.
- **at** and **run**: the coordinates of the operation (see [below](#operation-editor)).
- **value**: the new text of a replace or add.
- **itag** and **otag**: the input and output tags, when set explicitly.
- **gid**: the group ID.
- **feats**: the count of features. For an operation marking a staged version, a badge shows the stage label.
- **src**: the count of sources. Hover on it to see them.

### Operation Editor

Click the edit button of an operation, or add a new one, to open its editor.

![operation editor](img/ed-snapshot-adv-op.png)

Its _general_ tab has:

- the operation's **ID**, for your reference.
- **type**: pick it first, as the other fields depend on it.
- **at** and **run**: the first character and the number of characters the operation applies to. For move operations there is also **to** (the destination), and for swap operations also **to run**.
  - `at` is normally a character ID: e.g. at 7 with run 2 means the character with ID 7 and the one following it in the text. When the IDs you need are not consecutive, check **idx** to use instead the 0-based position of the character in the text.
  - while you edit an operation, selecting a span in the text view of the [result](#result) sets these coordinates.
- **value**: the new text, for replace and add operations.
- a **peephole**, showing the characters selected by the coordinates. Drag or scroll it to see more text, or use the arrows at its edges (the numbers count the characters before and after it). Double click it to recenter it.
- **rank**, **group ID**, **input tag** (blank: the output of the previous operation), and **output tag** (blank: automatic).
- the **operation features**, in a [features editor](#features-editor).

Its _sources_ tab lists the sources of the operation. Add one with the _source_ button (Alt+Shift+S), and edit or delete it with its buttons. Each source has a type, an ID, an optional rank, and an optional note.

The buttons at the bottom are:

- **discard**: closes the editor without changing the operation.
- **preview**: runs the operations up to this one, with your unsaved changes (not available for new operations).
- **edit previous/next operation**: moves to the previous or next operation. If you made changes, you are asked whether to discard them: save them first if you want to keep them.
- **save**: saves the operation into the list. As with all changes, it is saved to the database only with the editor's save button.

### Features Editor

The features editor lists the features with their name, value, set policy, and flags (shown as icons). Above the list there are:

- **filter**: shows only the features whose name includes the text you type.
- **+ feature** (Alt+Shift+F): adds a feature.
- **copy**: copies the features you checked. The checkbox in the list header checks all the listed features.
- **paste**: adds the copied features, also in another operation or snapshot. They follow their set policy: a _multiple_ feature is added; a _single_ one replaces the feature with the same name; for _single-first_, the first one replaces, and the others are added.

Each feature has an edit and a delete button. Editing it opens the feature editor:

![feature editor](img/ed-snapshot-adv-feature.png)

- **name**: pick it from the list. This also sets the set policy and the flags usually required by that feature, so you rarely need to change them.
- **value**: type it, or pick it from the list when the feature has a closed set of values.
- **set policy** and the flags **negated**, **short-lived**, and **global**.
- a **preview**, for hints.

Some features, like hints, can have **multiple values**, separated by spaces. For them, pick a value in _select value_, and click **+** to append it to the _composite value_.

Hint properties can target only some of the hints of their operation with a **prefix** (in the feature editor, type it in the _prefix_ field): `@`, followed by a space-separated list of targets, and `:`. A target is either:

- a hint **key**: e.g. `@alpha beta:` targets all the hints with key `alpha` or `beta`.
- a 1-based **ordinal**: e.g. `@1:` targets only the first hint listed in the hints feature, even if other hints have the same key.

Targets can be mixed, like `@1 beta:`. Without a prefix, the value applies to all the hints. When more values target the same hint, an ordinal wins over a key, and a key over a value without prefix. See [hints](hints.md) for more.

### Result

![result](img/ed-snapshot-adv-result.png)

After running the operations, the advanced editor shows their result:

- at the right, a **map** of all the steps, like `v0 ▶ v1`, each with its output text. Click a text to show it in detail, or use its copy button to copy it.
- at the top left, pick a **stage** (a staged version) or a **tag** (any version) to show it in detail.
- the detail shows the version in a [text view](#text-views), where the characters the operation worked on are in orange. Click a character to see its features and the version which introduced it; select a span to see the features shared by its characters. The global features of the version (like its `log`) are shown below.

## Text Views

The base text, the versions, and the results are all shown in the same kind of text view: one box per character, with its ID below it. Lines are numbered at the left.

- **select**: click a character, drag over more characters, or Shift+click to extend the selection. With the keyboard (after clicking the view):
  - arrows move the selection (with Shift, they extend it);
  - Home/End go to the start/end of the line, Ctrl+Home/End to the start/end of the text;
  - Ctrl+A selects all, Esc clears the selection, Ctrl+C copies the selected text.
- **zoom**: use the slider or Ctrl+mouse wheel. Reset it with the button next to the slider.
- **find**: type in the find box to highlight all the matches, and move through them with the arrow buttons (or Enter and Shift+Enter). Search ignores case, unless you toggle **Aa**. Keep the link toggle on to find words; when off, it finds only single characters. Matches never span more lines.
- **coordinates**: shows the selection, like `7` or `7×2` (the ID of the first character, and the count of characters). You can also type coordinates there to select them.
- **copy** buttons: copy the selected text, or its coordinates.
- **#**: shows the 0-based position of each character in the text, instead of its ID.
- **collected IDs**: double click characters to collect their IDs in a list, which you can copy or clear.

## Rendition

![rendition](img/ed-snapshot-rendition.png)

The rendition shows the text as it changes from one version to the next, with the visual signs described by the features (see [rendition](../model/rendition.md)). It is updated whenever the operations run, from either editor.

Its toolbar has, from left to right:

- **navigation**: first version (Home), previous staged version, previous version (←), next version (→), next staged version, last version (End). You can also type a digit to jump to a version.
- **play** the versions as a slideshow; **reverse** its direction; **auto-forward on group**, to play together the operations of the same group; **time mode** (⚡), which cycles at each click among three modes:
  - _normal_ (button not highlighted): animations and intervals are played.
  - _compressed_ (highlighted): animations are skipped, so each version appears at once in its final state; the slideshow and auto-forward still pause between versions.
  - _zero_ (highlighted, with a small `0`): no time at all. Whatever you do (play, next or previous, clicking a version), you get at once to the final rendition you asked for: play goes straight to the last version, and auto-forward straight to the end of the group. This is the quickest way to check the result of the operation you are editing.
- **zoom in** (+), **zoom out** (-), **fit to view**; **download SVG**, to save the current picture; **reset layout**, to restore the default size of the panels.
- the **log** of the current operation, and the current version with its position, like `v5 (6/24)`.

Its panels are:

- **Versions**: all the versions, with their colors and groups. Click the color of a version to highlight its signs in the picture (up to the current version), and its arrow to go to it. Check _staged only_ to list only the staged versions.
- **Text Rendition**: the picture. Drag it to move it, and use the mouse wheel to zoom it.
- **Version Text**: the current text (A) and the previous one (B), with their differences. Its buttons copy the text, toggle word wrap, change the font size, pin the B text (to compare the next versions with it), and swap the direction of the comparison.
- **Details**: the current operation, and the features of the version. Hover on a character to see its features, and lock them to keep them. Check _hidden features_ to also see the technical ones.

Drag the borders between the panels to resize them.

The keys shown above work after you click the rendition picture or one of its buttons, so they do not interfere with the keys you press in the editors.

## Keyboard Shortcuts

| keys        | action                                                                      |
| ----------- | --------------------------------------------------------------------------- |
| Alt+Shift+R | run the operations (in the simple editor, only when its text has no errors) |
| Alt+Shift+N | add a new operation (advanced editor)                                       |
| Alt+Shift+F | add a new feature (features editor)                                         |
| Alt+Shift+S | add a new source (operation editor)                                         |
| Ctrl+Space  | show completions (simple editor)                                            |
| F8          | go to the next problem (simple editor)                                      |

See also the keys of the [text views](#text-views) and of the [rendition](#rendition).

## DSL Reference

This is the language of the operations pane in the [simple editor](#simple-editor).

### Lines

Each line is one of these, according to its first character (ignoring spaces):

| first character | line                                                         | example                 |
| --------------- | ------------------------------------------------------------ | ----------------------- |
| `#`, or blank   | a comment, ignored                                           | `# line 4`              |
| `$`             | a [source](#source-lines)                                    | `$goethe:hand`          |
| `-`             | a [feature](#feature-and-group-lines) of the operation above | `- r_fore-color=orange` |
| `@`             | the [group](#feature-and-group-lines) of the operation above | `@reorder`              |
| anything else   | an [operation](#operation-lines)                             | `delete "," at 3`       |

Spaces separate the parts of a line; their number does not matter. By convention, feature and group lines are indented by 2 spaces.

### Text Values

A text (`STRING` below) is either a single word, like `sample`, or a text in double quotes, like `"hab ich gekannt "`. Use quotes when the text:

- contains spaces, quotes, or backslashes, or is empty (`""`);
- is one of the keywords: `annotate add replace delete move swap before after with in at from end`;
- is a number (which would be read as an ordinal), or starts with `(`, `[`, or `^`.

Inside quotes, write `\"` for a quote, `\\` for a backslash, `\n` for a line feed, and `\t` for a tab.

### Operation Lines

```txt
annotate [REF]
add STRING before|after REF
replace REF with STRING
delete REF
move REF before|after REF
swap REF with REF
```

`REF` is a [reference](#references) to the text the operation works on. For example:

- `annotate W at 2`: annotates the `W` in line 2.
- `annotate`: annotates the whole text.
- `replace ; at 4 with :`
- `delete 1 "biſt "`
- `add ſt before 1 en`. `before` refers to the first character of the reference, and `after` to its last character: so, `add "." after lines` adds a dot after the `s` of `lines`. The same holds for the destination of `move`.
- `move "hab ich gekannt " before und at 5`
- `swap alpha with beta`

An operation line can also have:

- at its start, **version tags** in parentheses: `(v2)` sets the input version (for branching); `(v2:v9)` also sets the output version, and `(:v9)` only the output version. These are rarely needed.
- at its end, the **rank**: `^` followed by a number, e.g. `delete "," at 3 ^2`.

### References

A reference finds a span of text in the operation's input version:

```txt
[ORDINAL] STRING [in [ORDINAL] STRING] [at|from LINE] [from end]
```

- `STRING` is the text to find. The search is case-sensitive, and finds any text, not only whole words: e.g. `e` is found in `sample`.
- `ORDINAL` picks one of its occurrences: `2 and` is the second `and`. A number is an ordinal only when a text follows it: `delete 12` deletes the text `12`, while `delete 2 "12"` deletes its second occurrence.
- `in` finds the text inside another, larger text: `e in sample` is the `e` of `sample`. The ordinal of the first text counts inside the container, which can have its own ordinal.
- `at LINE` searches only in that line (1-N); `from LINE` searches from that line on.
- `from end` counts the occurrences from the end of the text: `1 and from end` is the last `and`.
- with `in`, the line and `from end` apply to the container.
- `at`, `from`, and `from end` can be in any order.

For example, in this text:

```txt
This is a sample text,
used to provide some lines
and not meaningful at all,
counting four lines and a
half.
```

`2 and`, `1 and from end`, and `and at 4` all refer to the `and` of line 4, and `e in sample` to the last letter of `sample`.

When a text is found more than once and you give no ordinal, the first occurrence is used (the last one with `from end`), with a warning: add an ordinal, a line, or a container to make it unambiguous.

Rarely, a reference cannot be expressed by searching text: e.g. when annotating characters which are no longer in the input version. You can then use **coordinates** in square brackets: `[ATxRUN]` with character IDs, like `[65x3]`, or `[@ATxRUN]` with 0-based positions, like `[@0x4]`. The run can be omitted, e.g. `[65]`. The editor writes coordinates by itself when needed.

### Source Lines

```txt
$ID:TYPE[:RANK][:NOTE]
```

For example, `$goethe:hand` or `$goethe:hand:1:A note about the source.`:

- quote the ID or the type if they contain `:` or spaces.
- `RANK` is a number (0 = none); `NOTE` is the rest of the line.

Sources apply to **all the operations below them**, until you change them:

- consecutive source lines form a set of sources;
- the next source lines after an operation replace the set;
- a `$` alone clears it.

### Feature and Group Lines

```txt
- [!][*]NAME[^][=|:=|==VALUE]
```

- the operator sets the set policy: `=` multiple, `:=` single, `==` single-first. When you pick a name from the completions, the usual operator of that feature is inserted for you.
- the flags are `!` before the name for negated, `*` before the name for global, and `^` after the name for short-lived. Unlike in the advanced editor, flags are not set automatically: write them yourself.
- the value is a [text value](#text-values): quote it when it has spaces, like `- *log:="Indent lines."`. A feature without operator and value has an empty value, like `- !color`, which removes the `color` features.

For example, `- *version^:=AS1` is a global, short-lived `version` feature with value `AS1`, replacing any other `version` feature: this marks a staged version.

A group line is `@` followed by the group ID, like `@reorder`. An operation can have only one group.

### A Complete Example

```txt
# sources for all the operations below
$goethe:hand:1

replace "sample" with "test"
  - r_fore-color=red
  - *log:="Replace \"sample\" with \"test\"."
  @my-group
add "." after lines
  - r_fore-color=blue

# no sources from here on
$
delete "," at 3 ^2
  - r_fore-color=blue
  - *version^:=AS1
```

## Messages and Troubleshooting

- **Invalid operations: discard or stay?** You are leaving the simple editor, or saving, while its text has errors. Choose _stay_ to fix them, or _discard_ to go back to the last valid operations (see [how your edits are kept](#how-your-edits-are-kept)).
- **The operations do not run** when you press ▶ or Alt+Shift+R in the simple editor: its text has errors, so fix them first.
- **Text not found** (simple editor): the text is not in the operation's input version. Remember that each operation sees the text as changed by the operations above it, and that the search is case-sensitive. Check the input version in the text pane.
- **Ambiguous reference** (simple editor warning): the text is found more than once. Add an ordinal, a line, or a container.
- **Unknown input version in operation(s) ...**: an operation's input tag refers to a version which does not exist at that point. Fix or clear the input tag of the listed operations.
- **The versions simulated in the browser differ from the backend ...**: the simple editor computes the versions in your browser, and after each run they are compared with those computed by the server. When they differ, the references of the simple editor may be wrong: report the problem to the technical staff, with the snapshot.
- **The editor is too small**: use the maximize button, or drag the bar above the rendition.
