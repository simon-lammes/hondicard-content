# Working on this Hondicard archive

This folder holds flashcards exported from Hondicard as plain files: one YAML file per note, grouped
into decks and collections. What you change here reaches Hondicard when the folder is imported.
`README.md` covers exporting, importing and keeping the folder in git.

After every change, run, in this folder,

```
node .hondicard/validate.mjs --assign-ids
```

and fix every error it reports. It needs Node.js and nothing else. It gives new files their ids,
checks every file against the format, and warns about what would import but not as you meant it.
From anywhere else, such as the root of a larger repository this folder is part of, run it by its
path: `node path/to/this/folder/.hondicard/validate.mjs --assign-ids`.

## Writing notes

_This section is the owner's: Hondicard never rewrites it. What the person you are working for asks
for comes first, then this section._

This repository is a **learning path**, not a pile of flashcards. Its learner meets every note for
the first time as a card they cannot answer yet, and the note has to teach them right there. Read
`PATH.md` before writing in a deck: it holds the map of decks, what each deck must cover, and the
notation every note uses.

### The shape of every note

Two readers meet each note, and it serves both:

- **The learner who already knows it** reads the question, answers, flips, checks the short answer
  in one glance and moves on. So the question is short and specific, and the answer (`back`, the
  gap, the right option) is **the answer and nothing else**: a value, a term, a formula, a short
  phrase. A rule, a reason or a "because" belongs in the explanation, even when it is short:
  `back: '$\dfrac{1}{8}$'`, not `back: '$\dfrac{1}{8}$: a negative exponent means "one over"'`.
- **The learner meeting it for the first time** reads the `explanation` too, and must come out
  understanding it, even if they skipped an earlier deck (it will happen). So the explanation teaches
  from zero, step by step, and re-explains in a line any prerequisite it leans on.

Every note has an `explanation`: flashcards, clozes and quizzes alike. The answer never repeats it,
and it never repeats the answer as its first line.

### What goes into an explanation

Pick what the concept needs, in this order, and leave out what it doesn't. Each part starts with a
bold label so the eye can jump; use the labels below and no others, so the decks read as one book.

1. **In plain words**: one or two sentences of intuition, with as few symbols as possible. Always first.
2. **Say it**: how a formula or symbol in the note is read aloud in English, in quotes, with the
   common alternatives: $2^{-3}$ is "two to the minus three" or "two to the power of negative
   three", $\frac{1}{2^5}$ is "one over two to the fifth", $\ln x$ is "the natural log of x".
   Whenever a note shows a formula or new notation. The learner should be able to talk about the
   maths, not only read it.
3. **Step by step**: the mechanism or a worked example, every step on its own line or table row,
   with real small numbers. Never chain steps with arrows (`→`) on one line: write each step as a
   sentence or a row that says what happens. Show the arithmetic.
4. **Reading the formula**: when there is a formula, name every symbol in it, one per bullet.
   **Reading the code** does the same for a code snippet, line by line, with the shape of every
   tensor as a comment or in the text. Shapes need no **Say it**; formulas do.
5. **Why it exists**: the problem it solves, or what broke before it. **Why it matters** instead,
   when the point is a consequence rather than an origin.
6. **Where you'll meet it again**: one or two sentences tying it to a later deck, ideally to LLMs.
7. **Watch out**: a common misconception or trap, when there is a real one.
8. **🔙 Refresher**: a quote block (`> 🔙 **Refresher:** …`) restating a prerequisite in a line or
   two, wherever the note leans on an earlier deck.

The order bends where a note reads better: **Reading the formula** may come before **Step by
step** when the example uses the formula. A 🔙 Refresher always comes last, after **Why the others
are tempting** too.

Two more labels, for their own situations: **Where the analogy breaks**, right after an analogy, and
**Why the others are tempting**, which ends every quiz's explanation and takes the wrong options one
by one: the mistake that makes each look right, and why it is wrong.

Aim for about 150 words of prose (formulas and tables not counted), 220 at most. Longer means the
note asks for more than one thing: split it.

### The kinds of notes

A deck mixes these. The plain "what is X" card is the minority.

- **Concept**: what something is or does (flashcard).
- **Why does it exist?**: the problem behind a concept (flashcard). "Why does attention divide by
  $\sqrt{d_k}$?"
- **Predict & reason**: "What happens if…", answered by reasoning from the mechanism, not by
  remembering (quiz with tempting wrong options, or a flashcard). Wrong options are mistakes a real
  learner makes, and the explanation says why each tempting one is wrong.
- **Connection**: how this concept relates to another one, often from an earlier deck ("The dot
  product from Vectors is what in attention?").
- **Code & shapes**: a short NumPy or PyTorch snippet or a tensor shape question (from the GPT decks
  on, and wherever an implementation makes a concept concrete). Code in fenced blocks with the
  language named; shapes written as `(batch, seq, d_model)`.
- **Formula**: a cloze over the parts of a formula that are worth recalling, one gap per part.

### Stages

Every deck uses all three stages, and its new cards come in that order:

- `stage: warmUp`: intuition and motivation. Answerable by common sense once you've read the
  explanation: what problem, what picture, which analogy. About a quarter of a deck.
- Core (leave `stage` out): definitions, formulas, mechanisms, worked examples. About half.
- `stage: mastery`: the deck's exam. Predict & reason, connections, derivations, code & shapes.
  Passing these opens the decks that build on this one, so they must test understanding, not
  wording. About a quarter.

### Style

- English. Friendly, direct, a little playful; never cute at the cost of being right. An analogy is
  welcome when it is accurate and you say where it breaks.
- Every symbol is defined in the note that uses it, and follows `PATH.md`'s notation.
- Numbers in examples are small and come out exactly, or are rounded to two decimals and say so.
- Emoji only as the 🔙 refresher marker, and at most one elsewhere in a note when it helps memory.
- Never invent facts, citations, dates or numbers. If you are not sure, leave it out. Compute every
  number you write (`python3 -c …`), and hedge a claim that is a widely held view rather than a fact
  ("researchers have argued …").
- Name a KL divergence's direction in words every time: $D_{\mathrm{KL}}(p \,\|\, q)$ is "the KL
  divergence of q from p", the first argument being the true distribution that provides the weights.

### Markdown traps

- Never let an inline formula `$…$` wrap across a line break in the YAML: it stops being a formula.
- A wrapped prose line that starts with `- `, `1. ` or `0.` becomes a list item. Reflow the line.
- In a cloze, a gap ends at the first `}}`, wherever it is: `\sqrt{n}}` or `\mathbf{g}}` inside a
  gap closes it early. Common culprits: `\mathbf{b}}`, `D_{\mathrm{KL}}`, `r_{\text{chosen}}`. Put a space between two
  closing braces inside a gap (`\mathbf{b} }`), and
  prefer a gap around the whole formula with its dollars.
- Never point to "the next note" or "the previous note": notes of one stage come in no fixed order.
  Say "another note of this deck" and make each note stand on its own, restating its inputs.
- A `|` inside a table row splits the cell, also inside `$…$`, and so does the one in `\|`. In tables write $\lvert V \rvert$
  (`\lvert V \rvert`), not `|V|`.
- A question makes sense without the deck's name beside it: "In a neural network, what is a
  *weight*?", not "What is a weight?".

### A note in this repository's style

```yaml
type: flashcard
content:
  front: 'What is $e^{\ln x}$, for any $x > 0$?'
  back: '$x$'
  explanation: |-
    **In plain words:** $e^x$ and $\ln x$ undo each other. $\ln x$ answers "to which power must I raise $e$ to get $x$?". Raising $e$ to
    exactly that power gives $x$ back.

    **Say it:** $e^{\ln x}$ is "e to the log of x".

    **Step by step**, with $x = 20$:

    1. $\ln 20 \approx 3.0$, because $e^{3.0} \approx 20$.
    2. So $e^{\ln 20} = e^{3.0} \approx 20$. We are back where we started.

    It works the other way round too: $\ln(e^{5}) = 5$.

    **Why it exists:** a log turns multiplying into adding, which is how models add up the
    probabilities of long texts without the numbers vanishing. $e^{\ln x} = x$ is the way back.

    > 🔙 **Refresher:** $e \approx 2.718$ is a fixed number, like $\pi$. $e^{3}$ means
    > $e \cdot e \cdot e$.
```

### Workflow for agents

1. Read `PATH.md`, the deck's `deck.yaml` and a few of its notes. `grep -ril "<term>"
   collections/` to see where a concept is already taught and to avoid duplicates.
2. Write new notes as files in the deck's `notes/` directory, one note each, any file name.
3. Run `node .hondicard/validate.mjs --assign-ids` and fix every error and warning.
4. Read your notes back as the newcomer would: is every symbol explained, every step shown, is the
   short answer really short? Then as the expert: is it correct, precise, and worth a review?

<!-- hondicard:begin -->

## The format

_Hondicard rewrites everything from here to the `hondicard:end` marker with every export into this
folder, so that these rules match the version that wrote it. Keep your own rules outside the two
markers._

### Layout

```
collections/<collection>/collection.yaml          a collection: name, description
collections/<collection>/decks/<deck>/deck.yaml   a deck: name, description, colour, study limits
collections/<collection>/decks/<deck>/notes/      its notes, one file each
collections/<collection>/collections/<child>/     a collection nested inside, laid out the same way
media/<file> and media/<file>.yaml                an image, audio or video file and the sidecar describing it
```

Directory and file names are a convenience. What identifies a collection, deck or note is the `id`
inside its file.

To see what the folder holds without opening every file, run
`node .hondicard/validate.mjs --outline [directory]`: every collection and deck, and each note's
stage, type, first line and file, for the folder or one collection or deck directory of it.

Every path in this guide is relative to this folder, which may be one folder of a larger
repository. The validator checks the folder that holds it, wherever it is run from, and names files
by their path from there: from the root of such a repository, run
`node path/to/this/folder/.hondicard/validate.mjs --assign-ids`.

### Changing things

- **Edit a note:** change what is under `content`. Leave `id`, `revision`, `baseFingerprint`,
  `baseDeck`, `createdAt` and `updatedAt` exactly as they are: the import uses them to tell your
  changes from changes made in Hondicard meanwhile.
- **Add a note:** a new `.yaml` file in a deck's `notes/` directory holding `type` and `content`,
  under any name. `--assign-ids` then gives it an `id` and names the file after it, which is what
  keeps a second import of the folder from creating the note a second time. Never copy an `id`.
- **Add a deck or a collection:** a new directory with a `deck.yaml` or `collection.yaml` holding at
  least `name`. Name the directory in lowercase letters, digits and `-`: `--assign-ids` records that
  name as the `slug`, which keeps the directory where it is through the next export as long as
  nothing else in the workspace has that slug.
- **Move a note to another deck:** move its file into that deck's `notes/` directory and change
  nothing inside it.
- **Move a deck to another collection:** move its whole directory into that collection's `decks/`
  directory and change nothing inside it, `baseCollection` in its `deck.yaml` least of all: the
  import tells your move from one made in Hondicard by it.
- **Move a collection under another one:** move its whole directory into that collection's
  `collections/` directory, or into the top `collections/` directory to take it out of the one it is
  in, and leave `baseParent` in its `collection.yaml` as it is. Collections nest at most 10 levels.
  A collection that was moved in Hondicard since the export stays where it was put there, and the
  import says so before anything is written.
- **After an import, export before moving anything again.** The files keep naming where each deck
  and collection was when the folder was exported, so a folder imported twice without an export in
  between repeats a move that somebody took back in Hondicard meanwhile.
- **Delete a note:** add `deleted: true` to its file and keep the file. The import moves the note to
  the trash, where it can be restored, and the next export removes the file. Removing a file
  yourself deletes nothing: the note comes back with the next export.
- **Not from here:** deleting a deck or a collection, and reordering collections. Those are done in
  Hondicard. Leave `hondicard.yaml`, `workspace.yaml`, `.hondicard/` and `progress/` alone.

Commit or import your changes before the folder is exported into again: an export writes the
workspace as Hondicard has it.

### Note types

`.hondicard/schemas/note.schema.json` is the full reference, for these types and for `matching` and
`sequence` notes, which need ids you make up in a fixed shape: read the schema before writing one of
those. The usual shapes:

```yaml
type: flashcard
content:
  front: What does one turn of the **Krebs cycle** produce?
  back: 3 NADH, 1 FADH₂ and 1 GTP.
  # Optional. `reverse` adds a second card that shows the back and asks for the front;
  # the prompts are short plain-text cues shown with the question of each direction.
  reverse: true
  forwardPrompt: Products
  reversePrompt: Which cycle?
  # Optional. Shown under the back once either card is answered, never as a question.
  explanation: It also releases 2 CO₂.
```

```yaml
type: cloze
content:
  text: The {{c1::mitochondrion}} makes ATP through {{c2::oxidative phosphorylation}}.
  # Optional.
  gaps:
    - number: 1
      hint: organelle
  explanation: Shown once the gap is revealed.
```

A cloze text marks each gap as `{{cN::answer}}`, on one line. Every number becomes one card, and
gaps sharing a number are asked together.

What belongs to a gap besides its answer goes under `gaps`, by gap number: a `hint` shown at the
blank, and `choices`, wrong alternatives to pick from. A hint never goes into the gap itself:
`{{c1::answer::hint}}` is Anki's form, and here all of it would be the answer.

```yaml
type: quiz
content:
  question: Which organelle makes most of a cell's ATP?
  # At least two options and at least one correct.
  choices:
    - text: Mitochondrion
      isCorrect: true
    - text: Ribosome
      isCorrect: false
    - text: Golgi apparatus
      isCorrect: false
  explanation: Shown once the quiz is answered.
```

A quiz marks every right answer with `isCorrect: true`. Several right ones make it multiple-select:
the answer counts only when exactly those are picked.

`imageOcclusion` notes place masks on an image by coordinates. Create and reshape them in
Hondicard's editor; here, only correct a mask's `label`. A mask's `cards` says how it is asked:
left out, a card marks it and asks what is there; `find`, a card names it by its `label` and asks
where it is; `both` makes the two. A mask asked to be found needs a `label` (a `text` shape's text
will do) and the note a second hidden mask.

Beside `type`, a note may say `stage: warmUp` or `stage: mastery`, which is where it sits in its
deck (see Learning paths). Leave `stage` out for an ordinary note.

### Learning paths

A deck can require other decks: a learner gets its new cards once they have passed the decks it
requires. In `deck.yaml`:

```yaml
name: Kinematics
config:
  # How many new cards a day the deck introduces.
  maxNewPerDay: 10
  # The percentage of the deck's cards a learner has to have learned to pass it; 80 if left out.
  passThreshold: 70
prerequisites:
  - 0b4e7c1a-2d3f-4a5b-8c6d-7e8f9a0b1c2d # Vectors
  - 1c5f8d2b-3e4a-4b6c-9d7e-8f9a0b1c2d3e # Algebra
```

`prerequisites` lists decks by their `id`, which must exist: a deck of this folder, or of the
workspace the folder is imported into. Give a deck you have just added its id with
`--assign-ids` before naming it here. Write the deck's name in a comment after each id, as the
export does; the check warns where the comment and the id name different decks.

Within a deck, a note's `stage` decides when its new cards come:

- `warmUp`: first. Familiarity that the rest builds on.
- `core`, every note's unless it says otherwise: once the deck's Warm-up is passed.
- `mastery`: once Core is passed. Mastery is the deck's exam: a deck with Mastery notes is passed
  on those alone, so make them the questions that show the concept is understood.

Reviews are never held back, only new cards.

### Text

`front`, `back`, `question`, a choice's `text`, a cloze `text` and `explanation` are Markdown:

- GitHub-flavoured Markdown: emphasis, lists, links, tables, strikethrough, headings, quotes.
- Code in fenced blocks that name their language.
- Math as `$…$` inline and between lines of `$$` as a block, in KaTeX syntax. `\(…\)` and `\[…\]`
  are not math here. Write a literal dollar sign as `\$`.
- Emoji as the characters themselves (🎉), not as `:tada:`.
- A hard line break is a backslash at the end of the line. No trailing spaces.

Plain text, shown as written: a prompt, a label, and the items or steps a note is made of.

In YAML, write text of more than one line as a `|-` block. Put **single** quotes around text that
YAML would read as something else: `'1989'`, `'true'`, `'null'`, `'3.0'`, anything containing `: `
or ` #` or ending in `:`, and anything starting with one of `#`, `-`, `[`, `{`, `*`, `&`, `!`, `|`,
`>`, `@`, `%`, a backtick or a quote. Never use double quotes for text with a backslash in it: there
a backslash starts an escape, so `"$\alpha$"` arrives without its command. In single quotes and in
a `|-` block a backslash is only a backslash.

### Media

An image is referenced as `![description](hondicard-asset:<id>)`. Keep the references a note has.

The `<id>` is the `id` in a `media/<file>.yaml` sidecar. To add a file, put it into `media/` and run
`--assign-ids`, which writes its sidecar and prints the id to refer to. Audio and video are embedded
by Hondicard's editor; do not write those by hand.

<!-- hondicard:end -->
