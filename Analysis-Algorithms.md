# Description
- To perform analysis on the similarities of chants, we attempted to apply algorithms from bioinformatics in sequence alignment. Here, we successfully implemented Needleman-Wunsch and Smith-Waterman algorithm.

# Needleman-Wunsch algorithm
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

# Smith–Waterman algorithm
- [Smith–Waterman algorithm](https://en.wikipedia.org/wiki/Smith%E2%80%93Waterman_algorithm) for local alignment:
  - To be developed