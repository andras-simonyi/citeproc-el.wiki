### Citation types
| Type                   | Author-date | Numeric  | Note                                   |
|------------------------|-------------|----------|----------------------------------------|
| Default                | (Doe 2018)  | [12]     | Note: John Doe, My Life (2018).        |
| Bare                   | Doe 2018    | 12       | Text: John Doe, My Life (2018)         |
| Textual                | Doe (2018)  | Doe [12] | Text: John Doe ; Note: My Life (2018). |
| Def. + suppress author | (2018)      | [12]     | Note:  My Life (2018).                 |
| Bare + suppress author | 2018        | 12       | Text:  My Life (2018)                  |

Note-type citations behave differently in a note:

| Type    | Note-type citation in a note |
|---------|------------------------------|
| Default | John Doe, My Life (2018).    |
| Bare    | John Doe, My Life (2018)     |
| Textual | John Doe (My Life [2018])    |

### Citation commands

| Type         | plain BibTeX | natbib   | biblatex   | org (wip-cite) | org (proposal) |
|--------------|--------------|----------|------------|----------------|----------------|
| Default      | \cite        | \citep   | \autocite  | (cite)         | cite           |
| Bare         | N/A          | \citealt | \cite      | cite           | cite-          |
| Textual      | N/A          | \citet   | \textcite  | N/A            | citet          |
| Def. + s.a.  | N/A          | N/A      | \autocite* | N/A            | cite*          |
| Bare. + s.a. | N/A          | N/A      | \cite*     | N/A            | cite*-         |
| Literal      | N/A          | N/A      | \mancite   | N/A            | cite=          |
| Add to bib.  | N/A          | N/A      | \nocite    | N/A            | nocite         |

