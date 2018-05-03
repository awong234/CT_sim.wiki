We want to be sure that the `extract` function is passing the correct settings to the simulators, passing the correct taskID to select the correct row from the settings table, and finally assigning each of those columns as a variable in the scope of the function environment. Since parallel environments are sometimes a little different than ordinary serial ones, it is a good idea to see that it's all done correctly.

<hr>

*Anecdotally, I have already observed correct settings passed, but a proof is desirable.*