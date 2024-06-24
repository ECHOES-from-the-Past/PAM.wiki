> Mode detection, especially for Square music script chants, is a complicated process; hence, it has its own page :)

# Aquitanian Music Script
## Description
We want to recognize the mode of the chant if there is any semitonal information available in the notation. We can detect this by looking at the **_finalis_** and the placement of the _**rhomboidal punctum**_.

> Referecing the ECHOES - Project Report 2023

## Details
- 1st mode:
  - The last note(D) is placed two steps below the line (the note on the line is F).
  - The rhomboidal punctum can be found exclusively one step below the line (E) or three steps above the line (B)

- 2nd mode:
  - The last note (D) is placed on the line.
  - The rhomboidal punctum can be found exclusively one step above the line (E) or two steps below the line (B)

- 3rd mode
  - The last note (E) is placed two steps below the line (the note on the line is G).
  - The rhomboidal punctum can be found exclusively two steps below the line (E) or two steps above the line (B)

- 4th mode
  - The last note (E) is placed one step below the line (F).
  - The rhomboidal punctum can be found exclusively one step below the line (E) or three steps above the line (B)

- 4th mode, special case (showing greater antiquity)
  - The last note (E) placed on the line.
  - The rhomboidal punctum can be found exclusively on the line (E) or four steps above the line (B), or three steps below the line (B).

- 5th mode
  - The last note (F) is placed two steps below the line (A).
  - The rhomboidal punctum can be found exclusively one step above the line (B) or three steps below the line (E)

- 6th mode
  - The last note (F) is placed on the line.
  - The rhomboidal punctum can be found exclusively one step below the line (E) or three steps above the line (B)
  - It is rare, but occasionally in the 6th mode the rhomboidal punctum is used for the pitch A. The rhomboidal punctum signals the lower note of the semitone and, in this case, hints that the B is flat. In other words, the distance between A and B is a semitone. In the 6th mode the repercussio (=most repeated note) is A.

- 7th mode
  - The last note (G) is placed two steps below the line (B).
  - The rhomboidal punctum can be found exclusively on the line (B) or three steps above the line (E)

- 8th mode
  - The last note (G) is placed on the line.
  - The rhomboidal punctum can be found exclusively two step above the line (B) or two steps below the line (B)

## Further things to keep in mind

- It is rare, but occasionally in the 6th mode the rhomboidal punctum is used for the pitch A. The rhomboidal punctum signals the lower note of the semitone and, in this case, hints that the B is flat. In other words, the distance between A and B is a semitone. In the 6th mode the repercussio (=most repeated note) is A.
- Liquescence may be occasionally used to signal the lower note of the semitone (that is, E or B).

## Implementation
| IF | AND | THEN: | comments |
| -- | -- | -- | -- |
| **last note** | **rhombus (for every nc with tilt="se")** |  |  |
| loc = -2 | loc = -1   OR  loc = +3 | mode = 1 |  
loc = 0 | loc = +1  OR  loc = -2 | mode = 2 |  
loc = -2 | loc = -2   OR  loc = +2 | mode = 3 |  
loc = -1 | loc = -1   OR  loc = +3 | mode = 4 |  
loc = 0 | loc = 0    OR  loc = +4  OR  loc = -3 | mode = 4 | (rare case, earlier chants)
loc = -2 | loc = +1  OR  loc = -3 | mode = 5 |  
loc = 0 | loc = -1   OR  loc = +3 | mode = 6 |  
loc = -2 | loc = 0    OR  loc = +3 | mode = 7 |  
loc = 0 | loc = +2  OR  loc = -2 | mode = 8 |

---

# Square Music Script
> See [Issue #10](https://github.com/ECHOES-from-the-Past/mei-analyser/issues/10) for the original discussion & context.

## Heuristic process for predicting the mode and providing a percentage of certainty:
We check the following features:
1. finalis
2. ambitus (expected rangę based on the finals)
3. expected repercussio (expected "most repeated note" based on the finalis)

#### 1. Finalis:
The _finalis_ gives us with two possible modes (authentic and plagal), providing us with two possible "expected repercussio" notes and two possible ambitus (as indicated in the following table). We will evaluate these two features, repercussio and range, independently from one another (see steps 2 and 3, respectively) and combine the results at the end. 

    | Finalis | Authentic mode | Plagal mode |
    | ------ | ---------------- | ------------ |
    | D   | **1st mode** with ambitus D-D (almost all notes are above the D finalis) and repercussio A  | **2nd mode** with ambitus A-A (notes lie above and below the finalis) and repercussio F |
    | E    | **3rd mode** with ambitus E-E (almost all notes are above the E finalis)  and repercussio C or B  | **4th mode** with ambitus B-B  (notes lie above and below the finalis) and repercussio A |
    | F    | **5th mode** with ambitus F-F (almost all notes are above the F finalis)  and repercussio C | **6th mode** with ambitus C-C  (notes lie above and below the finalis) and repercussio A |
    | G   | **7th mode** with ambitus G-G (almost all notes are above the G finalis)  and repercussio D  | **8th mode** with ambitus D-D  (notes lie above and below the finalis) and repercussio C |

The _finalis_ won't contribute to the a percentage of certainty. This percentage will only depend on the independent features of _ambitus_ and _repercussio_, each of them will contribute 50% each to the final percentage as indicated by the heuristic below.

#### 2. Ambitus:
Calculate the percentage of the notes in the _ambitus_ for both authentic and plagal versions of the mode. Then divide by two.
- **Authentic:** `Percentage in authentic range` (Max. 100%)
- **Plagal:** `Percentage in plagal range` (Max. 100%)

#### 3. Repercussio:
Calculate the percentage for the _repercussio_ by using this heuristics for the following cases:

- **Authentic**
  i. If the expected repercussio note is the most repeated note: 100%
  ii. If the expected repercussio note is the second most repeated note after the finalis:  75%
  iii. If the expected repercussio note is the second most repeated note after a note other than the finalis: 50%
  iv. If the expected repercussio note is the third most repeated note:  25%
  v. If the expected repercussio note is the fourth most repeated note:  12.5%

- **Plagal**
  i. If the expected repercussio note is the most repeated note: 100%
  ii. If the expected repercussio note is the second most repeated note after the finalis:  75%
  iii. If the expected repercussio note is the second most repeated note after a note other than the finalis: 50%
  iv. If the expected repercussio note is the third most repeated note:  25%
  v. If the expected repercussio note is the fourth most repeated note:  12.5%

#### Final probability of authentic and plagal

The final probability of the authentic and plagal modes is the average of the probability given by the ambitus and the one given by the repercussio:

* `Probability of authentic = (auth_ambitus + auth_repercussion) / 2` (max. 100%)
* `Probability of plagal = (plag_ambitus + plag_repercussion) / 2` (max. 100%)

The highest **probability** will be shown with that **mode** in the **table**. While the whole set of four percentages will be shown in the “Mode Description” field of the "Chant Information" panel.

## Summary:
- 1st mode
  - The last note is D
  - The pitch range is D-D
  - The most repeated pitch should be A

- 2nd mode
  - The last note is D
  - The pitch range is A-A
  - The most repeated pitch should be F

- 3rd mode
  - The last note is E
  - The pitch range is E-E
  - The most repeated pitch should be C (or, occasionally, B)

- 4th mode
  - The last note is E
  - The pitch range is B-B
  - The most repeated pitch should be A

- 5th mode:
  - The last note is F
  - The pitch range is F-F
  - The most repeated pitch should be C

- 6th mode:
  - The last note is F
  - The pitch range is C-C
  - The most repeated pitch should be A

- 7th mode:
  - The last note is G
  - The pitch range is G-G
  - The most repeated pitch should be D

- 8th mode:
  - The last note is G
  - The pitch range is D-D
  - The most repeated pitch should be C

# Future work:

It might be good (for the future interface) to provide the mode information accompanied by:
* **(for aquitanian)** final note's position in staff
* **(for aquitanian)** frequency of rhombuses in each position of the staff
* **(for square)** pitch of the most repeated note in the staff OR **(for aquitanian)** position in the staff of the most repeated note
* **(for square)** range
So that the user can judge if there are scribal errors (and the mode is different because of them) or if there is something else going on. I will show you the example at our weekly meeting and then edit this comment accordingly.
