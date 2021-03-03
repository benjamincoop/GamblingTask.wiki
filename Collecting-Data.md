While running trials, data is collected about the state of the slots, which buttons are pressed, and the number of seconds elapsed between button presses. This data can be exported in a comma-separated values (CSV) format that looks like this:

    SlotValues,SlotsSeconds,ButtonPresses,ButtonSeconds,ReinforcementType
    [ 0 0 0 ],9,Roll,1,skip,
    [ 1 1 1 ],2,Roll,1,reward,
    [ 1 1 0 ],1,Collect,1,timeout,

    ...

The first line gives the names of each value. SlotValues shows the state of each slot, with 1 being "lit" and 0 being "unlit". SlotsSeconds gives the total number of seconds spent pressing the slots, ButtonPresses shows which button was pressed after all the slots had been set, ButtonSeconds gives the number of seconds spent pressing a button after having set all the slots, and ReinforcementType shows whether the trial ended with a reward, a timeout, or a skip to the next trial.

To save the collected data to a file, click File > Export Data on the toolbar, while trials are stopped. This will bring up a dialog that will let you choose where to save the file. Alternatively, if you use this option before starting trials, the filesystem path you selected will be used to automatically export the data as each Phase is completed.