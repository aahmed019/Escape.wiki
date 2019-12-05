When user go to /game:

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

  1. ![image-20191205010033052](C:\Users\lamtr\AppData\Roaming\Typora\typora-user-images\image-20191205010033052.png)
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

  

