# Stream's pros and cons

## Pros
* Total control on macroscopic caracteristics and phenomena
* Small number of parameters leading to easier calibration
* Calculation duration commensurate with the total number of nodes passed by vehicles during the simulation
* Direct access to travel times (per link, per O/D)
* Launch simulation from command line or by scripting (pip package)
* Adaptative 
* Easy to mod

## Cons
* Don't account explicitely for a number of microscopic phenomena like (speed variability, lane changing, etc...)
* No multi-lane links (but possibility to split links without lane changing)
* Diverges : FIFO behavior too pessimistic and non-FIFO behavior too optimistic
* No disaggregated video outputs