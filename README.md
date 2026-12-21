# Algebraic Structure of Quantum Controlled States and Operators

## JLAMP revision for coauthor review

- [Highlighted manuscript](Source%20for%20Revision/main.pdf)
- [R1 and the revision side by side](Source%20for%20Revision/Comparison-with-R1.pdf)
- [Clean manuscript](Source%20for%20Revision/clean.pdf)

Yellow marks revised text and diagrams. In Appendix E, blue shading in the highlighted copy identifies the part of a diagram being rewritten. The comparison repeats a few pages to keep related passages together.

The main changes are in Section 6.1, Theorem 7.1 and the proof of Lemma C.5. Theorem 7.1 treats controlled matrix boxes as opaque and takes (CM0) as an axiom. The former Proposition 6 on minimality has been withdrawn.

## Building the manuscript

The current sources are in [Source for Revision](Source%20for%20Revision/). From that directory, run `latexmk -pdf main.tex` for the highlighted copy or `latexmk -pdf clean.tex` for the clean copy. Both use the same text and figures.
