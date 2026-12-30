## Task 5 · Find a dataset

| Source (kind) | Search term | Result |
|---|---|---|
| GovData API (national portal) | film | 179 hits; first: "Structural, electronic, and magnetic properties of europium films" (physics, not movies); licence CC BY 4.0, given per file under `resources`, `license_id` is empty |
| GovData API (national portal) | kino | 130 hits; first: "Kino" (Stadt Norderstedt, cinemas as places); licence dl-de/by-2-0, given per file under `resources`, `license_id` is empty |
| Zenodo (repository) | IMDb ratings | 8,111 hits; first: "Final seasons on TV: 189 series ranked by the change in IMDb episode ratings"; CC BY-NC-SA 4.0 for original contributions, and the archive excludes the IMDb ratings |

None of the hits is a usable film ratings dataset. The first Zenodo result is derived from IMDb and has a non-commercial licence, so I followed IMDb back to its original publisher.

**Chosen dataset:** IMDb `title.ratings.tsv.gz`, from the original publisher, https://datasets.imdbws.com/ (gzipped TSV, machine-readable).


## Task 6 · Profile the dataset

### Facts

| | |
|---|---|
| **Title** | IMDb Non-Commercial Datasets: `title.ratings.tsv.gz` |
| **Publisher** | IMDb (original publisher, no copy) |
| **Link** | https://datasets.imdbws.com/ |
| **Formats** | gzipped TSV (UTF-8), header in the first line, `\N` marks missing values |
| **Size** | 1 file of 8.5 MB compressed (30 MB unpacked): 1,747,137 rows, 3 columns |
| **Coverage** | all IMDb titles that have ratings, worldwide, one row per title (a snapshot, no time dimension) |
| **Last update** | downloaded on 2026-12-25; IMDb refreshes the files daily |
| **Licence** | IMDb terms: personal and non-commercial use, no republishing; not an open licence |

### Stars

0 stars. The first star needs an open licence, which IMDb's terms don't give. Apart from that, the file is structured (★★) and in an open format, TSV (★★★). Missing for the next star: an open licence.

### Open the data

Tools: `head`, `wc`, `grep` and `awk` in Git Bash. I didn't use a spreadsheet, because 1,747,137 rows are more than a spreadsheet's 1,048,576-row limit, so it would cut off rows without a warning.

| Column | Minimum | Maximum | Mean |
|---|---|---|---|
| `averageRating` | 1.0 | 10.0 | 6.97 |
| `numVotes` | 5 | 3,277,698 | 1,038.54 |

Empty cells: 0 lines contain `\N`, so no value is missing in this file.

Odd things:
- The file is plain UTF-8 and tab-separated, with no totals row.
- Every title has at least 5 votes (minimum 5).
- `numVotes` is very skewed: the mean is about 1,039 but the maximum is over 3 million, so a few titles have most of the votes. The median would describe a typical title better than the mean.
- Ratings have one decimal and run from 1.0 to 10.0.

### Data dictionary

| Column | Meaning | Type, unit | Example |
|---|---|---|---|
| `tconst` | unique ID of a title on IMDb | string | `tt0000001` |
| `averageRating` | weighted average of all individual user ratings | number with one decimal, scale 1.0 to 10.0 | `5.7` |
| `numVotes` | number of votes the title has received | integer, votes | `2250` |

The file has only three columns. The publisher documents them: https://developer.imdb.com/non-commercial-datasets

### Licence

Not open according to the Open Definition: use is limited to personal and non-commercial purposes and the data may not be republished. When reusing it, I must use it non-commercially only, credit IMDb with the notice from its terms, and not publish the file.

Attribution (TASL): "IMDb Non-Commercial Datasets (title.ratings)" by IMDb, https://datasets.imdbws.com/, IMDb non-commercial terms.

### People

No personal data: one row per title with an ID, an average and a count, and no names or user information.

## Task 7 · Review it with the FAIR principles

| Principle | Rating | Evidence |
|---|---|---|
| F1 | ~ | Titles have a persistent ID (`tconst`, e.g. `tt0000001`), and the file has a stable URL, https://datasets.imdbws.com/title.ratings.tsv.gz. The dataset itself has no DOI. |
| F2 | ~ | The columns are described at https://developer.imdb.com/non-commercial-datasets, but there is no metadata record with publisher, dates and keywords. |
| F4 | ✗ | Not in GovData, Zenodo or another data portal. I only found it through IMDb's own site. |
| A1 | ✓ | Downloaded with `curl` over HTTPS, no login. |
| I1 | ✓ | Gzipped TSV in UTF-8, readable with any tool. |
| I2, I3 | ~ | The IDs `tconst` link to IMDb titles and can be joined with TMDB (`imdb_id`) and Wikidata. There are no other standard codes, and the file itself contains no links. |
| R1 | ~ | The three columns are documented, but how the weighted average is calculated is not explained. |
| R1.1 | ✗ | The terms say personal and non-commercial use, in text on IMDb's site. There is no licence in machine-readable metadata, and it is not an open licence. |
| R1.2 | ~ | IMDb is the original publisher and the files are updated daily, but there is no description of how the ratings were collected. |
| R1.3 | ✗ | No community standard such as DCAT-AP is used. |

**Is it FAIR, open, or both?** It is neither fully. It is easy to find and download and is in a good format, so it is partly FAIR, but it is not open, because the licence forbids republishing and commercial use. The licence is also the weakest FAIR point.
