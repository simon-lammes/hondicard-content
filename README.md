# Hondicard content

A learning path from school maths to large language models, written as Hondicard notes: 4
collections, 32 decks, wired into a path so each deck opens once the decks it builds on are learned.
`PATH.md` is the map and syllabus, `AGENTS.md` the house style every note follows.

## Studying it

On iPhone or Android, without an account: open Hondicard, choose **Add Content**, and enter this
repository's GitHub address (`github.com/<owner>/hondicard-content`; it must be public). The app
downloads the repository, and **Check for Updates** on the library brings later commits in while
keeping your progress. A zip of this folder from the Files app works too.

On the web, import the folder or its zip on a workspace's import page (see below).

## Writing more

Ask a coding agent such as Claude Code to work here: it reads `AGENTS.md`, which holds the house
style, the format and the workflow. In short: read `PATH.md` and the deck, add one YAML file per
note in the deck's `notes/` directory, then run `node .hondicard/validate.mjs --assign-ids` and fix
what it reports.

---

This folder is a Hondicard archive: collections of the workspace "Hondicard content", each with its
decks and notes, and the media those notes reference, as a plain directory tree.

- `hondicard.yaml` names the format and its version.
- `workspace.yaml` holds the workspace's settings, including the order of its collections.
- `collections/*/collection.yaml` and `collections/*/decks/*/deck.yaml` hold the collection and
  deck settings.
- `collections/*/collections/*/` holds the collections nested inside a collection, each laid out
  exactly like the folder holding it.
- `collections/*/decks/*/notes/<note id>.yaml` holds one note per file, named by the note's id so
  that editing a note never moves its file. The `id` inside a file is what identifies the note;
  the file name may be changed freely.
- `media/` holds the referenced images, audio and video once for the whole archive, named by asset
  id, each with a `<file>.yaml` beside it holding the asset's id, original file name, content type,
  size, checksum and description.
- `progress/` holds the exporting user's own study progress when it was included. It is personal,
  changes after every review, and is ignored by git through the generated `.gitignore`.
- `.hondicard/` holds the JSON Schemas of these files and the tool that checks the folder against
  them. Every export writes it anew.

Note content is canonical Markdown: LF line endings, hard line breaks written as a trailing `\`,
no trailing whitespace. Editors that trim trailing whitespace cannot damage it.

## Editing by hand or with an agent

`AGENTS.md` has the rules for changing the files, with an example of every common kind of note, and
a section on how notes should be written. That section is yours: coding agents such as Claude Code
and Codex read the file on their own, so what you write there is how they will write your notes.
Hondicard keeps the part between the two `hondicard` markers current with every export into this
folder and leaves the rest of the file alone.

In short: change what is under `content`; leave `id`, `revision`, `baseFingerprint` and `baseDeck`
as they are; add a note as a new file holding `type` and `content`; move a note by moving its file
into another deck's `notes/` directory; delete one by adding `deleted: true` to its file. A deck or
a collection moves the same way, by moving its directory into another collection.

To check the folder, run, in this folder,

```
node .hondicard/validate.mjs --assign-ids
```

which needs Node.js 18 or later and nothing else: no install, no network. From anywhere else, give
the script's path; it checks the folder that holds it. It gives new notes, decks,
collections and media files their ids, which is what lets the folder be imported more than once
without creating anything twice, and a note file that lost its id the one its name carries. Then
it checks every file and warns about what would import but not as it was meant. Without `--assign-ids` it only checks. The import preview checks a little more and
has the last word.

Every YAML file also names its JSON Schema in its first line, so an editor with a YAML language
server completes its keys, explains them on hover and marks mistakes as they are made; in VS Code
that is the YAML extension this folder recommends.

## Importing

To import, open the workspace's import page and drop the folder's zip on it (the zip must contain
exactly this one top-level directory), or, in a browser that can read folders, pick the folder
itself. Importing into the workspace the archive came from offers to merge each collection into the
one it came from; anywhere else the collections are created. The preview says what would change
before anything does, and asks about every note that changed both here and in Hondicard.

Removing a note file deletes nothing. A note is deleted by adding `deleted: true` to its file, which
moves it to the trash in Hondicard on the next import, where it can be restored.

## Tracking the folder in git

Export the whole workspace each time, straight into the repository: in a browser that can write to
folders, the export page can save as a "Folder", which replaces `collections/`, `media/`,
`.hondicard/` and (when included) `progress/`, so deleted notes disappear and the working tree is
ready to commit. The export writes the workspace as Hondicard has it, so import or commit edits made
here before exporting again, and export again after an import, which writes the ids and revisions
the import gave things.

This README, `AGENTS.md`, `CLAUDE.md`, `.gitignore`, `.gitattributes`, `.editorconfig` and `.vscode/`
are only written where they are missing, so they are the repository's to change; delete one to have
the next export write it afresh. Of `AGENTS.md`, only the part between its two markers is rewritten.

Extracting a zip over the folder works too, but `media/` and `progress/` describe only the
collections the archive holds, so a partial export must not be extracted over a full one, and
extracting never deletes files: when notes or collections were deleted, remove everything in this
folder but `.git` first, then put the contents of the zip's one top-level directory here and stage
all changes. A zip also carries this README, `AGENTS.md` and the other
helper files as Hondicard writes them, so extracting one replaces what you made of them: restore
yours from git afterwards (`git checkout -- AGENTS.md README.md`). The folder export does not.

The generated `.gitignore` keeps this folder's `progress/` out of the repository and `.gitattributes` keeps the
text files at LF on every platform and the media files binary, so a checkout on Windows does not
rewrite line endings and git never tries to merge an image.

A media file never changes once it is written, so media grows the repository only by what is added.
Should that become too much, Git LFS can hold it: track the media by type, with lines such as
`media/*.png filter=lfs diff=lfs merge=lfs -text` at the end of this folder's `.gitattributes`,
never as `media/*`, which would take the `.yaml` sidecars along. A clone without its LFS files has
pointer files in their place, which the import refuses.

## Inside a larger repository

This folder does not have to be a repository of its own. It can be one folder of a larger one, the
flashcards about a codebase kept beside its code, say, and the export page writes into it and the
import page reads from it the same way. Nothing in it refers to the repository's root:
`.gitignore` and `.gitattributes` apply to this folder only, `.editorconfig` stops the search for
settings here, and `AGENTS.md` and `CLAUDE.md` are read by coding agents working on files in it.

- Run the check from the root by the script's path, for example in CI:
  `node docs/cards/.hondicard/validate.mjs`. It checks only this folder, names files by their path
  from where it was run, and exits with 1 when there are errors.
- Leave the folder out of the repository's own formatters and linters: the export decides how its
  files look and writes them again every time, so a formatter would only fight it. With Prettier,
  add the folder to the root's `.prettierignore`; with ESLint, to `ignores` in its config.
  `.hondicard/validate.mjs` is generated, and tells ESLint so in its first line.
- VS Code reads `.vscode/` only in the folder it has open. Opened at the repository's root, its YAML extension still
  checks every exported file against its schema through the line naming it at the top; open this
  folder on its own, or as a folder of a multi-root workspace, for the rest of the settings.
- Export and import this folder, never the repository's root: an export into a folder that holds
  something else asks before replacing everything in it.
