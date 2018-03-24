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

| Type         | plain BibTeX | natbib   | biblatex    | org (wip-cite) | org (proposal) |
|--------------|--------------|----------|-------------|----------------|----------------|
| Default      | \cite        | \citep   | \parencite  | (cite)         | cite           |
| Bare         | N/A          | \citealt | \cite       | cite           | bcite          |
| Textual      | N/A          | \citet   | \textcite   | N/A            | tcite          |
| Def. + s.a.  | N/A          | N/A      | \parencite* | N/A            | cite*          |
| Bare. + s.a. | N/A          | N/A      | \cite*      | N/A            | bcite*         |
