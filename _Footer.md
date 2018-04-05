As of 2018-03-18, the functions appear to operate properly on two PC's. Ideally, there will be no conflicts accessing the server with many participants because all of the edits are done in-place using pure SQL.

Tests on 2018-03-26 demonstrate that too many transactions will prevent some users from accessing the table. I have implemented error handling on 2018-04-04, to be tested once again.

Test on 2018-04-05 demonstrated mostly proper behavior between two computers.

