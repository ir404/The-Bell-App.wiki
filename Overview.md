I created this application during my time at high school. The idea popped up in school when I realised that our management rang the bell for the end of each lesson manually.

I used JavaFX to build this application as I was learning it at that time. The application does not use a database to save states of each bell, instead they are saved locally on the user's computer. 

A bell has only 4 states:
1. RUNNING - when the current time is within the set start and end times of the bell.
2. STOPPED - when the current time is not within the set start and end times of the bell.
3. PAUSED - when the user has chosen to pause a bell that's running.
4. INTERRUPTED - this is triggered when the set media file is missing (or has changed locations).



