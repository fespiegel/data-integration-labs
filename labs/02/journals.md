# Task 3 · Mine half a million journal articles

Data downloaded with the commands from the lecture (slide 35).

## 1. Shape

### 1a. Column names of `2014-01_JA.tsv` with their numbers

```bash
head -n 1 2014-01_JA.tsv | tr "\t" "\n" | cat -n
```

```text
     1  File
     2  Creator
     3  Issue
     4  Volume
     5  Journal
     6  ISSN
     7  ID
     8  Citation
     9  Title
    10  Place Labe
    11  Language
    12  Publisher
    13  Date
```

**Answer:** The file has 13 columns.

### 1b. Which name is cut off?

No extra command needed, the answer is in the output of 1a.

**Answer:** Column 10 is cut off: "Place Labe" (probably "Place Label").

### 1c. Do all four TSV files have the same header?

```bash
head -n 1 *.tsv
```

```text
==> 2014-01-31_JA-africa.tsv <==
File	Creator	Issue	Volume	Journal	ISSN	ID	Citation	Title	Place Labe	Language	Publisher	Date

==> 2014-01-31_JA-america.tsv <==
File	Creator	Issue	Volume	Journal	ISSN	ID	Citation	Title	Place Labe	Language	Publisher	Date

==> 2014-01_JA.tsv <==
File	Creator	Issue	Volume	Journal	ISSN	ID	Citation	Title	Place Labe	Language	Publisher	Date

==> 2014-02-02_JA-britain.tsv <==
File	Creator	Issue	Volume	Journal	ISSN	ID	Citation	Title	Place Labe	Language	Publisher	Date
```

To check it exactly, I saved the header line of each file and compared the files with `diff`:

```bash
head -n 1 2014-01_JA.tsv > header_jan.txt
head -n 1 2014-01-31_JA-africa.tsv > header_africa.txt
head -n 1 2014-01-31_JA-america.tsv > header_america.txt
head -n 1 2014-02-02_JA-britain.tsv > header_britain.txt

diff header_jan.txt header_africa.txt
diff header_jan.txt header_america.txt
diff header_jan.txt header_britain.txt
```

```text
(no output)
```

**Answer:** Yes, all four files have the same header. `diff` prints nothing when two files are equal, so the three other headers are identical to the one in `2014-01_JA.tsv`.

### 1d. How many articles does each file contain?

```bash
wc -l *.tsv
```

```text
   13712 2014-01-31_JA-africa.tsv
   27392 2014-01-31_JA-america.tsv
  507732 2014-01_JA.tsv
    5375 2014-02-02_JA-britain.tsv
  554211 total
```

**Answer:** `wc -l` counts lines, and the first line of each file is the header, not an article. So the files contain 13,711 (africa), 27,391 (america), 507,731 (2014-01_JA) and 5,374 (britain) articles.

## 2. Missing values

```bash
cut -f 11 2014-01_JA.tsv |  # take column 11 (Language) from every line
  sort |                    # sort alphabetically so identical values are neighbours
  uniq -c |                 # merge identical neighbours and put the count in front
  sort -nr                  # sort by that count, largest first
```

```text
 403284 eng
  40155 fre
  36100
  28192 ger
      1 Language
```

**Answer:** 36,100 articles have no language (the line with a count and no value). The languages are English (403,284), French (40,155) and German (28,192). The line "Language" with count 1 is the header, not an article.

## 3. Years

### Date format

To see how the date is written, I looked at the first lines of column 13:

```bash
head -n 10 2014-01_JA.tsv |     # take the first 10 lines
  cut -f 13                     # keep column 13 (Date)
```

```text
Date
1993
1993
1993
1993
1994
1994
1994
1994
1994
```

**Answer:** The Date column contains only the four-digit year, so nothing has to be cut out. We can count by year directly.

### Which year has the most articles?

```bash
cut -f 13 2014-01_JA.tsv |      # take column 13 (Date) from every line
  sort |                        # sort so identical values are neighbours
  uniq -c |                     # merge identical neighbours and put the count in front
  sort -nr |                    # sort by that count, largest first
  head -n 5                     # keep the top five
```

```text
  30813 1997
  28215 1998
  27968 1996
  27916 2002
  27335 2001
```

**Answer:** The year with the most articles is 1997 (30,813 articles).

### Which year cannot be right?

```bash
cut -f 13 2014-01_JA.tsv |      # take column 13 (Date) from every line
  sort |                        # sort by year
  uniq -c                       # count each year
```

```text
  22370
      1 1987
      ...
   8430 2013
     20 2077
      1 Date
```

(In the file the whole list is shown. Here it is shortened with `...`.)

**Answer:** 22,370 articles have no year (missing values). The year 2077 cannot be right, because the data is from 2014. 20 articles have it. The line "Date" with count 1 is the header.

### Which journal do the 2077 articles come from?

```bash
cut -f 5,13 2014-01_JA.tsv |    # keep Journal and Date
  grep "2077$" |                # keep lines that end with 2077
  sort | uniq -c                # count per journal
```

```text
     20 FRANCAIS DANS LE MONDE  2077
```

**Answer:** All 20 articles with the year 2077 come from the journal FRANCAIS DANS LE MONDE.

### Which year was probably meant?

```bash
cut -f 5,13 2014-01_JA.tsv |
  grep "FRANCAIS DANS LE MONDE" |
  sort | uniq -c
```

```text
     68 FRANCAIS DANS LE MONDE  1995
    170 FRANCAIS DANS LE MONDE  1996
    ...
     77 FRANCAIS DANS LE MONDE  2013
     20 FRANCAIS DANS LE MONDE  2077
```

**Answer:** The other articles of FRANCAIS DANS LE MONDE are from 1995 to 2013, so 2077 is outside the range of the journal and the data (2014). Among the years that differ from 2077 in one digit, only 2007 lies in that range (226 articles). So 2007 was probably meant, most likely a typo.

## 4. Lines are not fields

### How many lines contain "africa" in any case?

```bash
grep -c -i africa 2014-01_JA.tsv    # count lines containing africa, ignoring case
```

```text
33577
```

### How many titles contain "africa" in any case?

```bash
cut -f 9 2014-01_JA.tsv |           # take column 9 (Title) from every line
  grep -c -i africa                 # count titles containing africa, ignoring case
```

```text
13711
```

**Answer:** 33,577 lines contain "africa" in any case, but only 13,711 titles do. The first command searches the whole line, so it also finds "africa" in the other columns (Creator, Journal, Citation, Place, Publisher and so on). `cut -f 9` limits the search to the title.

## 5. Where does a file come from?

```bash
# Africa
cut -f 9 2014-01_JA.tsv | grep -i africa > from-original.txt
cut -f 9 2014-01-31_JA-africa.tsv > from-extract.txt
diff from-original.txt from-extract.txt

# America
cut -f 9 2014-01_JA.tsv | grep -i america > from-original.txt
cut -f 9 2014-01-31_JA-america.tsv > from-extract.txt
diff from-original.txt from-extract.txt
```

Africa:
```text
0a1
> Title
```
America:
```text
0a1
> Title
12280c12281
< British Trade with Spanish America, 1763Ã¯Â¿Â½1808 - by Pearce, A. J.
---
> British Trade with Spanish America, 1763ï¿½1808 - by Pearce, A. J.
```

**Answer:** The claim holds for both files: the titles match, in the same order.

- Title is the header line of each extract.
- One America title differs only because of an encoding error: the character between the years is garbled differently in the two files.

Only the titles were compared here, so other columns can still differ

## 6. Spreadsheet damage

File: `2014-01_JA.tsv` (507,731 articles plus one header line)

### What are the most frequent values of `Issue`?

```bash
cut -f 3 2014-01_JA.tsv | sort | uniq -c | sort -nr | head -n 20
```

```text
  99743 1
  96514 2
  75421 3
  58325 4
  30668
   9650 5
   5325 6
   4219 01-Feb
   3157 03-Apr
   2736 7
   2077 8
   2035 10
   2009 12
   1965 11
   1829 9
   1731 02-Mar
    793 SUM
    781 AUT
    732 WIN
    707 SPR
```

**Answer:** Not issue numbers are the dates `01-Feb`, `03-Apr` and `02-Mar`, the labels `SUM`, `AUT`, `WIN` and `SPR` (apparently seasons), and 30,668 empty fields.

### What does `Citation` say in the same rows?

```bash
cut -f 3,8 2014-01_JA.tsv | grep '^01-Feb' | head -n 1
cut -f 3,8 2014-01_JA.tsv | grep '^02-Mar' | head -n 1
```

```text
01-Feb	WASHINGTON MONTHLY 28(1/2), 4-9. (1996)
02-Mar	NORTHEAST AFRICAN STUDIES 1(2/3), 7-18. (1994)
```

**Answer:** A spreadsheet program read double issue numbers as dates. `1/2` became `01-Feb` and `2/3` became `02-Mar`: the day is the first issue and the month is the second.

### How many rows are affected?

```bash
cut -f 3 2014-01_JA.tsv |
  grep -c -E '^[0-9]{2}-[A-Z][a-z]{2}$'   # two digits, hyphen, month
```

```text
11632
```

**Answer:** 11,632 of 507,731 articles (about 2.3%). The original numbers can still be read from `Citation`.
