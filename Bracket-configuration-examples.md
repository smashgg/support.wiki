#### Round robin pools into double elimination final bracket
In this example we will set up 32 pools with 2 entrants progressing from each pool to a double elimination bracket.  Before starting, you must have [**enabled the events**](https://github.com/smashgg/support/wiki/Event-Setup) you will be running.

1.  Begin by changing the default phase's title to "Pools" and choose Round Robin as the pool type.  This will be the first phase.
2.  Add a phase titled "Bracket" and choose Double Elimination as the pool type.  This will be the second phase.
3.  Enter the following settings for the Pools phase:
 - **Pools**: Number of Pools - 32
 - **Entrants**:  Make sure that the checkbox for "Automatically add entrants as they are added to the event" is checked. 
 - **Progressions**: Number Progressing - 2.  Destinations Phase - Bracket 
4.  Enter the following settings for the Bracket phase:
 - **Pools**: Number of Pools - 1
 - **Entrants**:  For this example, all entrants progressing from pools will start on winners side of brackets.  Make sure that the seeds from both Pools 1st place and Pools 2nd place are under the winners bracket section.  You may use the arrows or the drop-down list to move the seed groups.  Your Entrants section should look like this:  
![phase-2-entrants-example](https://cloud.githubusercontent.com/assets/12819715/13313999/95d8f132-db5f-11e5-8f2f-efaea1783736.png)  
 - **Progressions**: Number Progressing - 1.  Destinations Phase - empty.  
5.  Your phases should look like this:  
![both-phases-example-1](https://cloud.githubusercontent.com/assets/12819715/13314101/601828c8-db60-11e5-8b5b-76d9f8ccd767.png)  
Notice that the Pools phase shows progressions going into Bracket, and the Bracket phase shows entrants coming from Pools. 

#### Double elimination pools into Top 64 into Top 8
In this example we will set up 16 double elimination pools progressing into the Top 64 bracket.  We will have a separate phase for Top 8 so that it may be run independently.  Winners and losers will be preserved, essentially making this one giant bracket.  We will also seed out the top 16 seeds, placing them directly into the Top 64 phase.  Before starting, you must have [**enabled the events**](https://github.com/smashgg/support/wiki/Event-Setup) you will be running.

1.  Begin by changing the default phase's title to "Pools" and choose Double Elimination as the pool type.  This will be the first phase.
2.  Add phases titled "Top 64" and "Top 8" and choose Double Elimination as the pool type for each.  These will be the second and third phases.
3.  Enter the following settings for the Pools phase:
 - **Pools**: Number of Pools - 16  
 - **Entrants**:  Here we need to remove the top 16 seeds from the phase.  To do this, click edit next to the Direct entrants group:  
![direct-entrants-edit](https://cloud.githubusercontent.com/assets/12819715/13314929/04937836-db65-11e5-9c4e-7c1a574c0c55.png)  
Uncheck the top 16 seeds from the list.  Also make sure that the checkbox for "Automatically add entrants as they are added to the event" is checked. 
 - **Progressions**: Number Progressing - 3.  Destinations Phase - Top 64.  Only 48 total entrants will progress from Pools since we will be adding the top 16 seeds directly into the Top 64 phase.
4.  Enter the following settings for the Top 64 phase:
 - **Pools**: Number of Pools - 1  
 - **Entrants**:  Now we need to add the top 16 seeds to this phase.  Do this by clicking add entrant group:  
![add-entrant-group](https://cloud.githubusercontent.com/assets/12819715/13315748/ec45d42c-db69-11e5-9799-2f7cf03ab235.png)  
This will add the Direct entrants group.  Again click edit and select the top 16 entrants that were removed from the Pools phase.  The winners bracket should have the Direct entrants followed by Pools 1st place groups.  Move the Pools 2nd place and Pools 3rd place down to the losers bracket.  Your Entrants section should look like this:  
![top-64-entrants](https://cloud.githubusercontent.com/assets/12819715/13315858/7e7398de-db6a-11e5-8028-c3690bdc40d4.png)  
 - **Progressions**: Number Progressing - 8.  Destinations Phase - Top 8 
5.  Enter the following settings for the Top 8 phase:
 - **Pools**: Number of Pools - 1  
 - **Entrants**:  Make sure the Top 8 Winners are in the winners bracket and the Top 8 Losers are in the losers bracket.  For each group choose keep previous matchups from the drop-down in order to preserve the continuity of the bracket.  
 - **Progressions**:  Number Progressing - 1.  Destinations Phase - empty.
6.  Your phases should look like this:  
![example-2-phases](https://cloud.githubusercontent.com/assets/12819715/13316181/18cb3ad0-db6c-11e5-88ab-de6e37709487.png)
