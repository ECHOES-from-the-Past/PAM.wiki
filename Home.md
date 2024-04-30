# Introduction
`mei-analyser` is a search and cross-comparison tool for MEI-encoded music chants from the Portuguese Early Music (PEM) database. It is a part of the [ECHOES project](https://echoes.fcsh.unl.pt).

## Main features
### Corpus Search
- The Graphical User Interface (GUI) allows user to search and filter chants by their features, including:
    - Music script (notation type)
    - Mode
    - Containing ornamental figures (liquescence, quilisma, oriscus, etc.)
    - Containing specific melodic patterns
- It also provides the ability to view the chant's scanned picture in the PEM database, or as a MEI-encoded music score.

### Cross-comparison
> Under development
- The GUI allows user to compare two chants side-by-side, highlighting the differences in their melodic patterns.

---

## For developers
- General guide to developing the application, abstractions, and terminologies: [Developer Guide](./Developer-Guide.md).
- Everything about interface design: [Developer: Interface Design](./Developer:-Interface-Design.md).
- Feature-specific guides:
    - [Corpus Search](./Developer:-Corpus-Search.md)
    - [Cross Comparison Analysis](./Developer:-Cross-Comparison-Analysis.md)