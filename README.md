# The Holy Bible: American Standard Version (ASV)

![Source License](https://img.shields.io/badge/original%20text-Public%20Domain-blue)
![Repo License](https://img.shields.io/badge/repository-CC0--1.0-lightgrey)

A clean, searchable Markdown edition of the **American Standard Version (ASV)** of 1901, the classic early-twentieth-century revision of the King James tradition prepared by the American Revision Committee. Renowned for its close adherence to the Hebrew and Greek texts and its consistent rendering of the divine name as *Jehovah*, this repository provides the complete 66-book Protestant canon (`1,189` chapters, `31,086` verses) organized verse-by-verse in UTF-8 Markdown with Hugo-compatible YAML front matter for reading, study, software integration, and digital publishing.

## Metadata

| Field | Details |
| :--- | :--- |
| **Original Author** | American Revision Committee |
| **Composition Date** | 1901 |
| **Original Language** | English (translated from Hebrew, Aramaic, and Greek) |
| **Edition / Translator** | 1901 Standard Edition (66-book Protestant canon; Markdown digital edition) |
| **Repository Type** | Primary Text |

## File Structure

The 66 books of the Protestant canon are organized as lowercase hyphenated directories at the repository root (`1,256` Markdown content files excluding `README.md`: `67` `_index.md` files—root plus 66 books—and `1,189` chapter files comprising `1,039` `chapter-<N>.md` files and `150` `psalms/psalm-<N>.md` files):

```text
.
├── .gitattributes
├── CITATION.cff
├── LICENSE
├── README.md
├── _index.md
├── genesis/                     # Old Testament (39 books)
│   ├── _index.md
│   ├── chapter-1.md
│   └── ... (chapter-50.md)
├── ...
├── psalms/                      # 150 Psalms named psalm-<N>.md
│   ├── _index.md
│   ├── psalm-1.md
│   └── ... (psalm-150.md)
├── ...
├── matthew/                     # New Testament (27 books)
│   ├── _index.md
│   ├── chapter-1.md
│   └── ... (chapter-28.md)
├── ...
└── revelation/
    ├── _index.md
    ├── chapter-1.md
    └── ... (chapter-22.md)
```

## Original Sources

* **Primary Source Edition:** American Revision Committee, *The Holy Bible, Containing the Old and New Testaments, Translated out of the Original Tongues: Being the Version Set Forth A.D. 1611, Compared with the Most Ancient Authorities and Revised A.D. 1881–1885; Newly Edited by the American Revision Committee, A.D. 1901* (New York: Thomas Nelson & Sons, 1901).
* **Digital Facsimile / Upstream Corpus:** [eBible.org — American Standard Version (1901) (`eng-asv`)](https://ebible.org/details.php?id=eng-asv) (combined USFM, VPL/SQL, and plain-text distributions).

## Editorial & Transcription Methodology

* **Digitization Method:** Compiled into structured UTF-8 Markdown from the eBible.org `eng-asv` USFM, VPL/SQL, and plain-text distributions. Fifteen New Testament chapters previously truncated at critical-text verse omissions were restored verbatim from `eng-asv_vpl.txt` (with translator square brackets omitted to match existing repository style).
* **Spelling & Punctuation:** Reflects the ASV's modernized American English orthography (e.g., *honor*, *favor*, *labor*, *armor*, *behavior*, *neighbor*, *color*, *plow*, *show*, *judgment*) while retaining Early Modern verb forms (*maketh*, *leadeth*, *hath*) and select traditional spellings (*saviour*, *sceptre*, *fulness*). Renders the Tetragrammaton consistently as `Jehovah` (`6,885` occurrences; `LORD` `1` occurrence).
* **Pagination & Line Numbers:** Original print page numbers are not retained; Scripture is indexed by book directory, chapter file (`chapter-<N>.md` / `psalm-<N>.md`), and verse number.
* **Omissions & Alterations:** Contains the 66-book Protestant canon (`31,086` verses). In line with the critical Greek text followed by the ASV, `16` traditional Textus Receptus verses are omitted from the main verse numbering (Matt 17:21, 18:11, 23:14; Mark 7:16, 9:44, 9:46, 11:26, 15:28; Luke 17:36, 23:17; John 5:4; Acts 8:37, 15:34, 24:7, 28:29; Rom 16:24).

## Encoding & Structural Conventions

* **Format:** UTF-8 Markdown (CommonMark / GFM) with Unix (`LF`) line endings and Hugo-compatible YAML front matter (`title`, `linkTitle`, `description`, `weight`, plus `meta`, `year`, `cascade`, `group`, and `listStyle` on `_index.md` files).
* **Reference System:**
  * Each chapter file opens with a level-1 heading (`# <Book> <Chapter>`, e.g., `# Psalm 23`, `# John 1`).
  * Verses are placed one per paragraph and prefixed with **bold Unicode superscript verse numbers** (`**¹**`, `**²**`, ...), e.g. from `psalms/psalm-23.md`:

    ```markdown
    # Psalm 23

    **¹** A Psalm of David. Jehovah is my shepherd; I shall not want.

    **²** He maketh me to lie down in green pastures; He leadeth me beside still waters.
    ```

* **Annotations & Apparatus:**
  * Pure verse-per-paragraph Markdown: no footnotes (`[^1]`), italics (`*...*`), editorial square brackets (`[...]`), blockquotes (`>`), raw HTML tags, HTML entities, or hyperlinks are used.

## Citation

If you use this repository in research or another project, please cite both the repository and the underlying source edition:

```text
LyteWord. (2026). The Holy Bible: American Standard Version (Digital Edition). GitHub.
https://github.com/lyteword/asv
```

Machine-readable citation metadata is available in [`CITATION.cff`](./CITATION.cff).

## Licensing & Public Domain Status

* **Original Text:** The American Standard Version (1901) is in the **Public Domain** worldwide (published prior to 1931 in the United States and out of copyright globally).
* **Repository Contributions:** All formatting, markup, metadata, and editorial work created by LyteWord are dedicated to the public domain under **CC0 1.0 Universal** (see [`LICENSE`](./LICENSE)).

## Contributing & Errata

Spot a typo, OCR artifact, or broken link?
* Open an **Issue** with the file path, line number (or section heading), the incorrect text, and a screenshot or link to the corresponding page in the original source.
