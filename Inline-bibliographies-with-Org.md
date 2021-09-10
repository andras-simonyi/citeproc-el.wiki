There are actually (at least) two means to have inline bibliographies in Org-mode documents right now: 

- The first, very general way is using an Org source block for the bibliography which is tangled to a separate bibliography file and produces no output during export.

- The second, perhaps more interesting solution is based on the fact that citeproc-el/oc-csl/citeproc-org have recently acquired the ability to directly use `org-bibtex` bibliographies (see, e.g., http://gewhere.github.io/org-bibtex) so one can have a non-exported section in the Org file in which all subheadings describe bibliography entries using attributes which is used as the bibliography when the file is exported.