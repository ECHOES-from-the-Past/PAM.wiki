# Description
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
  - The rhomboidal punctum can be found exclusively two step above the line (B) or two steps below the line (E)

## Further things to keep in mind

- It is rare, but occasionally in the 6th mode the rhomboidal punctum is used for the pitch A. The rhomboidal punctum signals the lower note of the semitone and, in this case, hints that the B is flat. In other words, the distance between A and B is a semitone. In the 6th mode the repercussio (=most repeated note) is A.
- Liquescence may be occasionally used to signal the lower note of the semitone (that is, E or B).

# Implementation

| IF | AND | THEN: | comments |
| -- | -- | -- | -- |
| **last note** | **rhombus (for every nc with tilt="se")** |  |  |
| `loc = -2` | `loc = -1` or `loc = +3` or loc = +2 | `mode = 1` |  
| `loc = 0` | `loc = +1` or `loc = -2` or loc = -3 | `mode = 2` |  
| `loc = -2` | `loc = -2` or `loc = +2` or loc = +1 | `mode = 3` |  
| `loc = -1` | `loc = -1` or `loc = +3` or loc = +2 | `mode = 4` |  
| `loc = 0` | `loc = 0` or `loc = +4` or `loc = -3` or loc = +3 | `mode = 4` | (rare case, earlier chants)
| `loc = -2` | `loc = +1` or `loc = -3` or loc = 0 | `mode = 5` |  
| `loc = 0` | `loc = -1` or `loc = +3` or loc = +2 | `mode = 6` |  
| `loc = -2` | `loc = 0` or `loc = +3` or loc = -1 | `mode = 7` |  
| `loc = 0` | `loc = +2` or `loc = -2` or loc = +1 | `mode = 8` |

# Future work

It might be good (for the future interface) to provide the mode information accompanied by:

- [x] **(for aquitanian)** final note's position in staff
- [ ] **(for aquitanian)** frequency of rhombuses in each position of the staff
- [x] **(for aquitanian)** position in the staff of the most repeated note
- [ ] **(for aquitanian)** range?
So that the user can judge if there are scribal errors (and the mode is different because of them) or if there is something else going on. I will show you the example at our weekly meeting and then edit this comment accordingly.