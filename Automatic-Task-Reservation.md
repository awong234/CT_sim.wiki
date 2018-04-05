# Automatic Task Assignment

For smooth, distributed operation of simulation analyses across all participants' computers, functions have been created within R to reference a web-hosted SQL database hosting a table of task assignment. 

## Task Assignment Table

An example of the table appears as such:

| taskID  | inProgress  | completed  | owner  |
|---|---|---|---|
| 1  | 1  | 0  | Ben  |
| 2  | 1  | 0  | Ben  |
| 3  | 0  | 1  | Cat  |
| 4  | 0  | 0  | NA  |

Above, the table reads as follows: 

* Ben has reserved tasks 1 and 2 for analysis.
* Task 3 has been completed by Cat.
* Task 4 is free for analysis.

The function created automatically queries free tasks (`inProgress == 0 & completed == 0`) and reserves them for analysis. The reservation is noted on the SQL server immediately by switching `inProgress = 1` and `owner = NAME` for the reserved tasks. At the moment, the names are the names of the computer that queried the table, so that a participant may use any number of their computers for analysis. 

By default, the number of tasks taken will equal the number of cores on the computer minus 1, indicated by `parallel::detectCores() - 1`. The function also automatically retries previously reserved, but not completed tasks (`inProgress == 1 & completed == 0 & owner == NAME`), because this is a case where tasks may have been reserved but the analysis ended prematurely. Note that this will only change tasks reserved by your machine, so you're not tampering with other people's reservations.

# Table for Simulation Settings 

In order for all participants to perform the analyses, each task ID must represent a **unique** realization of the population setting, the capture process, as well as the trapping design. Therefore I envision the creation of a table from which all parameters relevant to that particular simulation realization -- once all have been decided upon. 

![taskassigndemo](https://user-images.githubusercontent.com/37594391/38390227-ac1f84f8-38ee-11e8-9c72-5e6914541afd.jpg)

Under this format, any number of tasks can be drawn, generated locally, and analyzed at will. At any time we may inspect those simulations by drawing those parameters from this list.

