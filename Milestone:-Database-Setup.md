## Description
The Server is responsible to store the player name with their respective scores and sort them in a leaderboard. 
These creates a competition feeling for the user.

Go to the Milestone: [Database SetUp](https://github.com/DIT113-V22/group-08/milestone/3)
***
### Functional requirements


* The database shall store the player name.
  - The storage can be cloud-based or Local using Json Or Sql tables.
* The database shall store the time taken for the race.
* The database shall sort the data stored according to the least time taken.
* The database should allow stored data to be retrieved by the app.
  - The stored data needs to be retrieved,for example, to show the players on the leaderboard.
* The database should be capable of CRUD operations.
  - Example Scenario : The player might want to use the delete operation to reset the leaderboard and become Number 1 on his next try.

### Non-Functional requirements
* The server should ensure the accuracy of sorting the stored data, at least in 90% of the time. 