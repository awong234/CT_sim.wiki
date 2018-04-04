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

By default, the number of tasks taken will equal the number of cores on the computer, indicated by `parallel::detectCores()`. The function also automatically frees up previously reserved, but not completed tasks (`inProgress == 1 & completed == 0 & owner == NAME`), because this is a case where tasks may have been reserved but the analysis ended prematurely. Note that this will only change tasks reserved by your machine, so you're not tampering with other people's reservations.

As of 2018-03-18, the functions appear to operate properly on two PC's. Ideally, there will be no conflicts accessing the server with many participants because all of the edits are done in-place using pure SQL.

Tests on 2018-03-26 demonstrate that too many transactions will prevent some users from accessing the table. I have implemented error handling on 2018-04-04, to be tested once again.