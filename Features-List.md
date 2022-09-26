## MVP Features
1. Users
* New users can sign-up
* Users can log in and log out
* Users without an account can only access the puzzle of the day
* Users with an account have a settings and stats page
2. Word-gon
* Each user can only complete each puzzle once
* Logged in users can create new Word-gon puzzles
* Logged in users can delete puzzles that they have created
3. Puzzle Session
* Logged in users can start a puzzle session by opening a specific puzzle
* Once a user has started a session and before they have submitted it, they can edit their guesses
* Once a user has submitted a puzzle, it cannot be editted
* Users can delete a submitted session
4. Comments
* Logged in users can see all comments and create comments for puzzles that they have completed.
* Users can reply to comments which are not themselves replies.
* Users can edit their past comments
* Users can delete their past comments
## Bonus Features
5. Internal Word Storage and External Words API
* When a user makes a guess, their word is first checked against the internal word storage
* [The Words API](https://www.wordsapi.com/) is used for checking the validity of all guessed words not found in the database
* If a word guessed by a user is found in the Words API, it is added to the local storage

6. Light and Dark Color Themes
* Users can change their choice of theme on their settings page
* All component background and text colors are dependent on choice of theme