# savebible-v2

Command-line tools for working with Bible texts in [USFM](https://ubsicap.github.io/usfm/) format:
search and read verses in English, Russian and Armenian, and convert the texts to other formats.

## Setup

You need Node.js 22.12 or newer and the [bibles](https://github.com/khayk/bibles) repository, which holds the texts.

```sh
npm install
cp config/config-etalon.json config/config.json
```

In `config/config.json`, set `data.input` to the absolute path of your `bibles` clone.
Git ignores this file, so every clone needs its own.

## Search

```sh
npm start
```

All three Bibles are searched at once. At the `ENTER>` prompt, type:

| Input          | Result                                                 |
|----------------|--------------------------------------------------------|
| `living water` | verses that contain both words                         |
| `* JHN 3:16`   | a single verse                                         |
| `* JHN 3`      | the first verse of a chapter                           |
| `EXIT`         | quits (uppercase only)                                 |

- Case is ignored, and a word also matches longer words that start with it: `liv` finds `living`.
- Other grammatical forms are not matched. In Russian and Armenian, search for the stem of the word.
- With 300 or more results, only their number is shown.
- Books are named by their USFM ids, such as `GEN`, `PSA` or `1CO`. See `lib/idsmap.js` for the full list.
- Psalm numbers differ between the Bibles: `* PSA 23:1` is a different psalm in English than in Russian and Armenian.

## Export

```sh
node app.js
```

Converts all three Bibles to plain text, formatted text, HTML and USFM, and counts their chapters and verses.
Each Bible gets its own folder in `output/bibles/`, with one file per book and one `.all` file per format.

## Other scripts

These are for development. What they save goes to `output/tmp/`.

| Script             | Purpose                                                           |
|--------------------|-------------------------------------------------------------------|
| `benchmarks.js`    | measures loading, rendering and searching                         |
| `parser.js`        | parses the English Bible and saves it as USFM and text            |
| `tools/myneeds.js` | exports the books listed in `bids` in all languages and formats   |
| `tools/temp.js`    | scratch file for experiments                                      |
| `gists.js`         | collection of code snippets, not runnable                         |

## Tests

```sh
npm test
```

The tests need `config/config.json`, but not the Bible texts.

## Code

| Path               | Contents                                                          |
|--------------------|-------------------------------------------------------------------|
| `bibles.js`        | list of the Bibles to search and export                           |
| `lib/bible.js`     | Bible, book, chapter and verse objects, USFM parser, load and save |
| `lib/renderers.js` | output formats                                                    |
| `lib/search-v2.js` | search index and queries                                          |
| `lib/search.js`    | previous search version, used only by `benchmarks.js`             |
| `lib/meta/`        | book names and alphabet for each language                         |
| `config/`          | paths and logging                                                 |
