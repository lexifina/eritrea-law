# Structure

| Folder | What it holds |
| --- | --- |
| `constitution/` | The Constitution of Eritrea as ratified on 23 May 1997 (never brought into effect) |
| `codes/<code>/` | The 2015 codes: `codes/penal-code/`, `codes/criminal-procedure-code/`, `codes/civil-procedure-code/`, and `codes/civil-code/`, which is split into blocks of 1,000 articles (`codes/civil-code/1001-2000/art-1417.md`) |
| `proclamations/<year>/<NNN>-<slug>/` | A Proclamation of the Gazette of Eritrean Laws, by its year and number, e.g. `proclamations/2001/118-labour-proclamation-of-eritrea/` |
| `legal-notices/<year>/<NNN>-<slug>/` | A Legal Notice (regulations), by its year and number, e.g. `legal-notices/1998/038-the-foreign-fishing-vessel-regulations/` |
| `treaties/`, `legal-system/` | Treaty actions (facts only) and legal-system facts |

Each law folder holds one file per article (`art-012.md` is Article 12), `preamble.md` for the text before Article 1
where there is one, and a `README.md` listing the articles. No folder holds more than 1,000 entries.

## Dates

Each version is one commit, dated 12:00 Africa/Asmara on the day it took effect, which its `In-force:` trailer repeats;
`In-force-basis:` says where that day comes from:

- a Proclamation or Legal Notice that enters into force on its publication in the Gazette of Eritrean Laws: the issue
  date printed in the Gazette masthead on the copy, or, where the copy has none, the date of text in the FAOLEX record,
  which for these records is the issue date;
- a law that names its own day of entry into force: that day;
- the 2015 codes: 15 May 2015, the date of the Minister of Justice's foreword to the 2015 edition (the codes enter
  into force on publication in the Gazette, a date the copies do not print);
- the Constitution: its ratification day, 23 May 1997.

A copy that gives no reliable day is held, not dated. No date in this repository is the day we downloaded anything.

## Text

Most copies are scans of the bilingual Gazette (Tigrinya and English, some with Arabic). Only the English pages are
used, and only the copy's own text layer (`Text-source: publisher OCR`); no OCR is run by us, so OCR errors in those
layers are kept as they are. Copies from FAOLEX or WIPO Lex carry `Source-status: secondary copy (...)`: the Government
of Eritrea publishes no official online copy of its laws.
