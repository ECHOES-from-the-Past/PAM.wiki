# Description
- To perform analysis on the similarities of chants, we attempted to apply algorithms from bioinformatics in sequence alignment. Here, we successfully implemented Needleman-Wunsch and Smith-Waterman algorithm.
- To run the algorithm test files, run the following command: (assume the developer is in root directory of the repository)
```bash
npm test
```
- To run a single test files, run the script with `node`, `deno`, `bunx` (or any other JavaScript runtime of choice) with the file name. For example:
```bash
deno run src/analysis/test-algorithm.js
``` 

# Needleman-Wunsch algorithm
## Implementation
- [Needleman-Wunsch algorithm](https://en.wikipedia.org/wiki/Needleman%E2%80%93Wunsch_algorithm) for global alignment:
  - Parsing MEI files into a list of NeumeComponents
  - Extract `@loc` attribute of Aquitanian neumes, and septenary values from `@pname` and `@oct` of Square notation neumes.
  - Construct two arrays of contour (melodic intervals) based on the extracted values.
  - Construct a matrix of scores based on the two arrays.
  - Retrace the matrix to find the optimal path (Alignment step)
    - Append the contour value, gaps, and mismatch to the result array.
  - Align the resulting contour values using its index to obtain the `@xml:id` of the neumes.
    - Account for the gaps and mismatch in between the two resulting contour arrays and the NeumeComponent arrays.
  - Highlight notes in the MEI files based on the `@xml:id` obtained, including:
    - Mismatches
    - Gaps
## Testings
- To verify the algorithm, we use the following examples:
### nw_test01()
```md
Input list A: [2, 5, 7, 9, 3, 1, 2, 4] 
Input list B: [2, 3, 5, 7, 9, 5, 2, 1, 4]
Match score: 1
Mismatch score: -1
Gap score: -2
```

- Expected matrix (using https://github.com/drdrsh/Needleman-Wunsch):
![nw_test01](https://github.com/ECHOES-from-the-Past/mei-analyser/blob/main/images/nw_test01.png)

# Smith–Waterman algorithm
## Implementation
- [Smith–Waterman algorithm](https://en.wikipedia.org/wiki/Smith%E2%80%93Waterman_algorithm) for local alignment:
  - To be developed

## Testings
### sw_test01()
```md
Input list A: [2, 5, 7, 9, 3, 1, 2, 4]
Input list B: [2, 3, 5, 7, 9, 5, 2, 1, 4]
```
