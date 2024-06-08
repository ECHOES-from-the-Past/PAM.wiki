# Introduction
`mei-analyser` is a search and cross-comparison tool for MEI-encoded music chants from the Portuguese Early Music (PEM) database. It is a part of the [ECHOES project](https://echoes.fcsh.unl.pt).

# Quick guide
- From the website, users can see and access the search panel on the left side of the screen.
![Search Panel Overall](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/66bef162-09fe-4c66-bc56-7dccff8c504e)

- The search panel allows several search options for musicologists to filter chants by their properties. Those properties are:

| Feature | Panel |
| - | ---- | 
| Music script: a chant can be in either **Aquitanian**, or **Square** notation | ![Music Script](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/466f4fb2-22c2-4cbf-9349-7dcc21e05e3a) |
| Mode: Most chants have a mode detected by the system. The user can select all chants with detected mode (from `1` to `8`) with both music script types. Chant with **undetected mode** can also be display if the option `Undetected` is selected | ![Filter my mode](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/a5f529ff-f86d-494a-8e99-aef0183f7356) |
| Ornamental Neumes | ![Ornamental Neumes](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/2ba6af1a-202b-4812-abae-b19536585508) |
|  Melisma highlighting | ![Melisma](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/6f535edf-b861-49ca-9b20-287cbf8e4552) |
| Melodic Pattern | ![Melodic Pattern Search](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/88a872db-f7d9-4fb0-b527-279ccde1aba5) |


## Corpus Search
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