> Mode detection, especially for Square music script chants, is a complicated process; hence, it has its own page :)

# Aquitanian Music Script
## Description
We want to recognize the mode of the chant if there is any semitonal information available in the notation. We can detect this by looking at the **_finalis_** and the placement of the _**rhomboidal punctum**_.

## Summary
| IF | AND | THEN: | comments |
| -- | -- | -- | -- |
| **last note** | **for every nc with tilt="se"** |  |  |
| loc = -2 | loc = -1   OR  loc = +3 | mode = 1 |  
loc = 0 | loc = +1  OR  loc = -2 | mode = 2 |  
loc = -2 | loc = -2   OR  loc = +2 | mode = 3 |  
loc = -1 | loc = -1   OR  loc = +3 | mode = 4 |  
loc = 0 | loc = 0    OR  loc = +4  OR  loc = -3 | mode = 4 | (rare case, earlier chants)
loc = -2 | loc = +1  OR  loc = -3 | mode = 5 |  
loc = 0 | loc = -1   OR  loc = +3 | mode = 6 |  
loc = -2 | loc = 0    OR  loc = +3 | mode = 7 |  
loc = 0 | loc = +2  OR  loc = -2 | mode = 8 |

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

it might be good (for the future interface) to provide the mode information accompanied by:
* **(for aquitanian)** final note's position in staff
* **(for aquitanian)** frequency of rhombuses in each position of the staff
* **(for square)** pitch of the most repeated note in the staff OR **(for aquitanian)** position in the staff of the most repeated note
* **(for square)** range
So that the user can judge if there are scribal errors (and the mode is different because of them) or if there is something else going on. I will show you the example at our weekly meeting and then edit this comment accordingly.

---

# Square Music Script
> See [Issue #10](https://github.com/ECHOES-from-the-Past/mei-analyser/issues/10) for the original discussion & context.

## Mode detection logic flow (New instructions)
New instructions to be able to provide a mode with an associated probability by taking into consideration: 
1. finalis
2. repercussio
3. ambitus (or range)

Each of these three features will contribute to the percentage of certainty of the predicted mode. The finalis gives us two possible modes, providing us with two possible repercussio notes and two possible ranges (as indicated in the following table). We will evaluate these two features, repercussio and range, independently from one another (see steps 2 and 3, respectively) and combine the results at the end (step 4). 

As you will see, the way to evaluate the repercussio will change a bit from what we have done so far (i.e., we won't assume that it is always the most repeated note on a piece). And we will always evaluate the range too, regardless of which note is the most repeated on a piece, since we will treat these two features (range and repercussio) as independent from one another.

The process will be the following:

1. Check the finalis and, based on it, determine the two possible modes:

    | Finalis | Authentic mode | Plagal mode |
    | ------ | ---------------- | ------------ |
    | D   | **1st mode** with ambitus D-D (almost all notes are above the D finalis) and repercussio A  | **2nd mode** with ambitus A-A (notes lie above and below the finalis) and repercussio F |
    | E    | **3rd mode** with ambitus E-E (almost all notes are above the E finalis)  and repercussio C or B  | **4th mode** with ambitus B-B  (notes lie above and below the finalis) and repercussio A |
    | F    | **5th mode** with ambitus F-F (almost all notes are above the F finalis)  and repercussio C | **6th mode** with ambitus C-C  (notes lie above and below the finalis) and repercussio A |
    | G   | **7th mode** with ambitus G-G (almost all notes are above the G finalis)  and repercussio D  | **8th mode** with ambitus D-D  (notes lie above and below the finalis) and repercussio C |

    This provides a `34%` probability of the mode being correct.

2. The other 33% comes from the repercussio. 
  After Step 1, we have two possible modes (the authentic and plagal modes based on the finalis). Therefore, we have two (in one occasion three) possible repercussio notes. We evaluate the following scenarios for the two expected repercussio notes:
    1. If one of the two expected repercussio notes is the most repeated note: `33%`
    2. If one of the two expected repercussio notes is the second most repeated note after the finalis: `25%`
    3. If one of the two expected repercussio notes is the second most repeated note after a note other than the finalis: `17%`
    4. If one of the two expected repercussio notes is the third most repeated note: `12%`
    5. If one of the two expected repercussio notes is the fourth most repeated note: `6%`

    And we store the predicted mode based on this (_mode_from_repercussio_).

3. Finally, we consider the range or ambitus:
  Like the repercussio, here we have two expectations for the range (based on the authentic and plagal modes figured out in Step 1). Therefore, we will:
    1. Calculate the percentage of notes in each range (authentic and plagal)
    2. Favor the mode with the highest percentage (_mode_from_ambitus_)

4. Final step, where we combine the information about the previous two features, repercussio and ambitus, to determine which mode we choose (authentic or plagal):
    - If the mode suggested by the range matches the mode suggested by the repercussio, we add `33%` to our percentage of certainty and provide the result of the mode
    - If the mode suggested by the range does not match the mode suggested by the repercussio (so one indicates the authentic mode and the other the plagal mode, or vice-versa), we add `17%` to our percentage of certainty ~~and provide both the authentic and plagal modes as results~~
    - If the mode suggested by the range is any other mode, we add `0%` to the percentage of certainty

5. Provide the mode gathered by the analysis along with the percentage of certainty. The one gathered by the analysis...

## Update on the heuristic process for predicting the mode and providing a percentage of certainty:

The _finalis_ won't contribute at any part of the final percentage, while the _ambitus_ and the _repercussio_ will contribute 50% each to the final percentage as indicated by the heuristic below:

#### Finalis:
The _finalis_ will just allow us to select the two modes (authentic and plagal) whose ambitus and repercussion will be analyzed. It won't provide a percentage by itself.

#### Ambitus:
Calculate the percentage of the notes in the _ambitus_ for both authentic and plagal versions of the mode. Then divide by two.
- **Authentic:** `Percentage in authentic range / 2` (Max. 50%)
- **Plagal:** `Percentage in plagal range / 2` (Max. 50%)

#### Repercussio:
Calculate the percentage for the _repercussio_ by using the same heuristic as we did before (with the cases _i_ to _v_ that you have implemented, but with different percentages—the **maximum is 50%** rather than 100%)

- **Authentic**
  i. If the expected repercussio note is the most repeated note: 50%
  ii. If the expected repercussio note is the second most repeated note after the finalis:  37.5%
  iii. If the expected repercussio note is the second most repeated note after a note other than the finalis: 25%
  iv. If the expected repercussio note is the third most repeated note:  12.5%
  v. If the expected repercussio note is the fourth most repeated note:  6.25%

- **Plagal**
  i. If the expected repercussio note is the most repeated note: 50%
  ii. If the expected repercussio note is the second most repeated note after the finalis:  37.5%
  iii. If the expected repercussio note is the second most repeated note after a note other than the finalis: 25%
  iv. If the expected repercussio note is the third most repeated note:  12.5%
  v. If the expected repercussio note is the fourth most repeated note:  6.25%

----------------------------------------------------------------------------------------------

The final probability of the authentic and plagal modes is the sum of the probability given by the ambitus and the one given by the repercussio (each of them account for 50%):

* Probability of authentic = auth_ambitus + auth_repercussion (max. 100%)
* Probability of plagal = plag_ambitus + plag_repercussion (max. 100%)


The highest **probability** will be shown with that **mode** in the **table**. While the whole set of four percentages will be shown in the “Mode Description” field of the "Chant Information" panel.

## Update on the heuristic process for predicting the mode and providing a percentage of certainty:
The finalis won't contribute at any part of the final percentage, while the ambitus and the repercussio will contribute 50% each to the final percentage as indicated by the heuristic below:

Finalis:
The finalis will just allow us to select the two modes (authentic and plagal) whose ambitus and repercussion will be analyzed. It won't provide a percentage by itself.

Ambitus:
Calculate the percentage of the notes in the ambitus for both authentic and plagal versions of the mode. Then divide by two.

Authentic: Percentage in authentic range (Max. 100%)
Plagal: Percentage in plagal range (Max. 100%)
Repercussio:
Calculate the percentage for the repercussio by using the same heuristic as we did before (with the cases i to v that you have implemented).

Authentic
i. If the expected repercussio note is the most repeated note: 100%
ii. If the expected repercussio note is the second most repeated note after the finalis: 75%
iii. If the expected repercussio note is the second most repeated note after a note other than the finalis: 50%
iv. If the expected repercussio note is the third most repeated note: 25%
v. If the expected repercussio note is the fourth most repeated note: 12.5%

Plagal
i. If the expected repercussio note is the most repeated note: 100%
ii. If the expected repercussio note is the second most repeated note after the finalis: 75%
iii. If the expected repercussio note is the second most repeated note after a note other than the finalis: 50%
iv. If the expected repercussio note is the third most repeated note: 25%
v. If the expected repercussio note is the fourth most repeated note: 12.5%

The final probability of the authentic and plagal modes is the average of the probability given by the ambitus and the one given by the repercussio:

Probability of authentic = (auth_ambitus + auth_repercussion) / 2 (max. 100%)
Probability of plagal = (plag_ambitus + plag_repercussion) / 2 (max. 100%)
The highest probability will be shown with that mode in the table. While the whole set of four percentages will be shown in the “Mode Description” field of the "Chant Information" panel.

## Summary (old instructions)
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
