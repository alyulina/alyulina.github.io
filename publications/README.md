# Adding a paper to the publications page

The bibliography is `_data/publications.json`. To add a paper, add a new entry.

## Fields

| Field | Description |
|---|---|
| `authors` | Author list, comma-separated. Use `*` for co-first/co-last, `**` for co-last when both symbols are needed. |
| `title` | Paper title. |
| `journal` | Journal name, written out in full (e.g. `"Nature Ecology & Evolution"`). For a preprint, `"bioRxiv"` or `"arXiv"`. Leave empty if not yet published. |
| `volume` | Volume number. Leave empty if unavailable. |
| `pages` | Page range or article number (e.g. `"2145–2160"` or `"iyae145"`). Leave empty if unavailable. |
| `year` | Publication year (e.g. `"2025"`). Leave empty (`""`) if not yet published. |
| `status` | Where the paper goes: `"published"` (papers and preprints), `"submitted"` or `"preparation"`. Any other value hides the paper, so check the spelling. |
| `selected` | `true` to highlight the paper as a selected publication (a light clay circle behind its number), `false` otherwise. Leaving it out is the same as `false`. |
| `paper` | Journal or preprint link. Leave empty if unavailable. |
| `code` | Code repository link. Leave empty if unavailable. |
| `thread` | Social media thread link. Not shown on the page for now. |
| `cover` | Journal cover link. Leave empty if unavailable. |
| `commentary` | Commentary or editorial link. Leave empty if unavailable. |
| `news` | News article link. Leave empty if unavailable. |
| `note` | Link to an accompanying note on this site (e.g. `"/notes/2025-02-05-heterozygosity"`). Leave empty if there is none. |
| `abstract` | Optional. Adds an *abstract* button that shows this text. |
| `remark` | Optional. The note under the paper. Leave it out for the automatic one (*not peer reviewed* for a preprint, *text available upon request* for a submitted paper without a preprint), set it to `""` for none, or write your own (e.g. `"accepted at Genetics"`). |

## How papers are displayed

- Papers are split by `status` into **Published**, newest first, and **Submitted and in preparation**, with submitted papers first and each group in file order.
- Each section is numbered in reverse and is hidden if empty.
- Your name (`publication_name` in `_config.yml`, here `Lyulina AS`) is bolded automatically.
- Author lists longer than 12 are collapsed automatically, with an "all authors" toggle button.
- A selected paper (`"selected": true`) gets a light clay circle behind its number, in either section.
- Footnotes at the end of the page explain the co-author and selected paper notation.

## Quick reference

| Case | `status` | `journal` | `year` | `paper` | Section | Note |
|---|---|---|---|---|---|---|
| Published | `"published"` | journal name in full | year | DOI link | Published | none |
| Preprint | `"published"` | `"bioRxiv"` or `"arXiv"` | year | DOI link | Published | *not peer reviewed* |
| Submitted | `"submitted"` | `""` | `""` | `""` | Submitted and in preparation | *text available upon request* |
| In preparation | `"preparation"` | `""` | `""` | `""` | Submitted and in preparation | none |

## Example entry

```json
{
  "authors": "Lyulina AS*, Doe J*",
  "title": "A new paper about something interesting",
  "journal": "Genetics",
  "volume": "231",
  "pages": "iyae001",
  "year": "2026",
  "status": "published",
  "selected": false,
  "paper": "https://doi.org/10.xxxx/xxxxxx",
  "code": "https://github.com/alyulina/new-paper",
  "thread": "",
  "cover": "",
  "commentary": "",
  "news": "",
  "note": ""
}
```

## Adding a preprint

A preprint is listed with the published papers, marked as not peer reviewed:

1. Set `status` to `"published"`.
2. Set `journal` to `"bioRxiv"` or `"arXiv"`, fill in `year`, and leave `volume` and `pages` empty.
3. Add the preprint's DOI link to `paper` (bioRxiv: `https://doi.org/10.1101/…`; arXiv: `https://doi.org/10.48550/arXiv.…`).

## Moving a paper from in preparation to published

1. Set `status` to `"published"`.
2. Fill in `journal`, `volume`, `pages` and `year`.
3. Add the DOI to `paper`.

When a preprint comes out in a journal, do steps 2 and 3 the same way; the "not peer reviewed" note then disappears.
