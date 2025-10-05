# I. Introduction

`mei-analyser` is a search and cross-comparison tool for MEI-encoded music chants from the Portuguese Early Music (PEM) database. It is a part of the [ECHOES from The Past project](https://echoes.fcsh.unl.pt).

A guide to the development can be found in [Developer - General Guide](https://github.com/ECHOES-from-the-Past/mei-analyser/wiki/Developer-%E2%80%90-General-Guide). If you wish to use your `.mei` files, you can follow [this guide here](https://github.com/ECHOES-from-the-Past/mei-analyser/wiki/Working-with-your-own-%60.mei%60-files)

# II. Quick Guide: Corpus Search

## A. Search Options

From the website, users can see and access the search panel on the left side of the screen.

![Search Panel Overall](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/66bef162-09fe-4c66-bc56-7dccff8c504e)

The search panel allows several search options for musicologists to **filter** chants by their properties and **marking** certain features (through the use of highlighted text, or different font colours and underlines). These options of filters and markings are detailed below:

### 1. Markings

#### a. Melisma highlight
Highlight melismas: Highlight the syllables with at least `xx` notes, this allows to distinguish more melismatic passages from those more syllabic. The filter to highlight melismas can go from two notes per syllable to twenty notes per syllable

![Melisma](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/6f535edf-b861-49ca-9b20-287cbf8e4552)

#### b. Ornamental shapes markings

The syllables that have ornamental neumes are always shown in a different font color and underline: blue with single solid underline for liquescent, mustard with wavy underline for quilisma, and dark magenta with dashed underline for oriscus. 

![Ornamental neumes](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/2ba6af1a-202b-4812-abae-b19536585508)

### 2. Filters

#### c. Music script filter

Filter chants by its music script, being **Aquitanian** and/or **Square**

![music_script](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/466f4fb2-22c2-4cbf-9349-7dcc21e05e3a)

#### d. Mode filter

Filter chants by their detected mode. The heuristics to compute the mode based on the chants notes are explained on their own pages: see the [mode detection for Aquitanian script](./Mode-Detection-for-Aquitanian-Script) and the [mode detection for Square script](./Mode-Detection-for-Square-Script) pages. **Mode undetected** chants can also be displayed when `Undetected` is selected.

![Filter my mode](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/a5f529ff-f86d-494a-8e99-aef0183f7356)

#### e. Ornamental shapes filter

Filter chants by the presence of the ornamental shapes of liquescent, quilisma, and oriscus when their corresponding checkboxes are selected. For example, if the liquescent checkbox is selected, it will show all chants that contain liquescent (they could also contain the other two ornamental shapes of not, but the chants that are missing liquescent will be filtered out). Also, if the three checkboxes are selected, the results will show the chants that have all three liquescent, quilisma, and oriscus shapes. On the other hand, if no option is selected, all chants will be shown. Regardless of the selected checkbox, the syllables that have ornamental neumes are always shown in a different font color and underline: blue with single solid underline for liquescent, mustard with wavy underline for quilisma, and dark magenta with dashed underline for oriscus.

![Ornamental neumes](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/2ba6af1a-202b-4812-abae-b19536585508)

#### f. Melodic pattern search

Melodic Pattern Search. You can search by using a pitch-based sequence (e.g., `c e g e`) or a contour-based sequence (e.g., `+3 +2 -3`). See more detail by clicking on the information icon ⓘ.

![Melodic Pattern Search](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/88a872db-f7d9-4fb0-b527-279ccde1aba5)

To perform a search, click on the `Search` button below the melodic pattern section.

![Search Button image](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/0c00fad4-3f2a-47d1-aeec-ecea0e264c94)

#### g. Contour Search

You can search using letters d (down), u (up), and s (same/unison). E.g., u d s would return all results where there's a 3 note pattern the 1st to 2nd note goes up, the second to third note goes down, and the third and fourth note are the same. 

For Old Hispanic notation, q (quilisma) and n (null/non existing) can be used. 
- n will appear when intm is null (e.g. first nc of a neume because there's no nc to reference for the direction) or not defined
- q will be any nc with a quilisma child (does not have an intm element to reference)

## B. Search Results

After clicking on the `Search` button (below the melodic pattern section), the results will appear as a table **on the right-side of the screen**.

For the example search query above:

- Note that **ornamental shape marking** will always show on the result table. When an option is selected, the table will show all available chants with the selected ornamental shapes.

  ![Search Result table](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/85c8fc99-35fb-44df-be64-fde7fe30bf8a)

- Example with different modes, ornamental neumes, and **melodic pattern** selected:

  ![Search Result table 2](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/c4ae9dd1-e187-4710-a7ac-9d50b8dc0c4a)

- When viewing the result table, user can choose to:
  - 1. **`Display Chant xx_xx`**: Show the chant's metadata and its rendering (see next bullet point). The chant is encoded in MEI and rendered through [Verovio](https://www.verovio.org/index.xhtml), the rendering engine developed by Laurent Pugin for [MEI](https://music-encoding.org)).
  - 2. **`View image on PEM`**: See the full image of the chant on the webpage of the [Portuguese Early Music (PEM) Database](https://pemdatabase.eu)

  ![Options](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/cd0a3db1-c87d-423e-a5d0-9f5e40c1cca3)

- Example of a chant when select **`Display chant`**:

  It shows the metadata at the top (with the exception of the mode, which is computed by the machine as indicated [before](#d-mode-filter)) and it displayed the encoded chant at the bottom.

  ![Chant Display](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/33f5f842-8bbf-4a83-b45b-a565165dd722)