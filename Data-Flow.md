## Game Component
When user go to `/game`:

- `componentDidMount` is called:

  - It sends a query `ListGame` to the DB, and wait for the data.
    -  When data (list of games available) is received, it's assigned to `this.state.games` .
  - As it finished, it checks the current username and assign it to `this.state.gameUserName` to be used later.
  - At the same time a subscription model is generated to record all the changes made to the DB. (***)

- `this.state.games` is now passed to `gamePanel.js`, inside this file it will generate a card for each game in the system with given information:

  - <img src="https://i.gyazo.com/78cbfde7fa0871a95cb89481789d9788.png" alt="gamePanel">
  - The `START` button with `value={gameId}` is assigned with a function `getGameId(ev)`, which will do on click:
    1. Retrieve value of button.
    2. Then query `getGame` with given id.
    3. Store everything to states .
    4. Then query `updateGame` to assign `Finished` value of that game to false, so the game will be ready locally.

- With all the states ready locally, the app will now render the selected game content and display it to user as below:

  1. ![image-20191205010033052](https://i.gyazo.com/b066645fe92fc621190c3e871a553886.png)
  2. There is a `Play` button in the bottom of the page, if user are within radius of starting location, it will procced to next step, otherwise they have to find the right position. (With indicator of how far away they are from destination showed above the button)
  3. Once started:
     1.  `updateGame` is called to update new info of `Players` (list of players inside game) + `Capacity` (current - 1) (When it reaches 0, no more players can join)
     2.  All necessary info again is passed to `<Timer/> ` component

- Once the user inside game, the timer will start with set `Time_Limit` for that game.

- The `puzzle.js` now is called, it will do:

  - Slice piece of information it was received from `<Timer/>` and send it to `<Question/>` and `<Answer/>` to generate user interaction space. 
  - Depends on different type of answer, there are different ways to collect user answer.
  - Once user answer the question correctly, it will:
    - Case 1: If not the last question:
      - `updateGame` with new `At_Question`(current + 1) value (and `Time_Limit` with value of total - spent)
      - The new info after updated is catch by Subscription Model we set up earlier (***)
      - Subscription Model update new value for `At_Question` (and `Time_Limit`), it allows everyone in the same game to be moved on with same pace.
    - Case 2: If the question is the last question:
      - `updateGame` with new `At_Question`(0) and `Finished`(true) to render winning page for all other players in the same game. 
  - At the end of game (regardless of winning or losing), `gameEnding.js` is render, it received:
    - `gameId`
    - `gameUserName` which we defined earlier
    - `gameReviewCount` 
    - `gameAverageRating`
  - Player now can rate the game they played from 1 - 5 (bad to good) and leave the review about their experience or opinion about games. Once submitted:
    - The rating will be calculate based on: (`userRating` + `gameAverageRating` ) / ( `gameReviewCount` +1) (rounded up to 2 decimals)
    - `createReview`/`updateReview` is called to create/update review of a game
    - `gameUpdate` is also called to update new value for `Average_Rating` and `Review_Count`(current +1) 


## Edit Game Component
* When an admin choose to edit a game:
  * The `id` of the game is passed to `editGame.js` component
  * Inside this component:
    * The `id` is used to query data from backend.
    * Then data will be stored inside states of this component
    * With those information, the component is ready to render the edit game page:
    * ![editGame](https://i.gyazo.com/902c64145d8825e33359e30fed847731.png)
    * In this page, admin can change basic information of the game, and then they are moved to `editQuestions.js` page:
      * If they choose to decrease number of question, the previous questions still be kept inside the DB.
      * If they choose to increase number of question by `n`, then `n` questions will be added in the end. 
    * The `editQuestions` component receives list of all `Question` + `editAtQuestion`(to indicate which question they are editing):
      *  ![editQuestions.js](https://i.gyazo.com/c4cb6fef6c8508609aa77ea439eafe6b.png)


## Create New Game Component
* When an admin go to `/cc` page to create new game:
  * He/she first will be requested to enter basic information of the game. (There is no save button to save current progress)
  * ![create_new_game](https://i.gyazo.com/68c4c13a2770e327f2fc167deb2ff145.png)
  * After that they will be moved to the `createQuestion` page, in which they are required to fill in the form `Total_Questions` times that they have entered earlier.
  * ![create_question](https://i.gyazo.com/9bfe021e11ce8896b237c7c3e25117e6.png)


## Delete Game Component
* On click, the mutation `deleteGame` with `id` of the game will be sent to server and it will delete:
  * All questions connected to that game.
  * All reviews connected to that game.
  * All record of users connected to that game. 


## User Profile Component
* When a user go to his/her profile page at `/profile` when logged in:
  * If the user has not created any profile, a form will be rendered and the user have to fill out:
  * ![add profile](https://i.gyazo.com/2af06b1330077791f957cc186db66ecc.png)
  * Once the information is updated it will be displayed as below:
  * ![profile_page](https://i.gyazo.com/3a5d18b33f203ae5ab806238f07b4dbd.png)