1. `Id`: `String!`
* Primary key
2. `Title`: `String!`
* To identify game
3. `Thumbnail`: `String`
* A brief view of area used for this game
4. `Location`: `String!`
* Location of this game takes place
5. `Difficulty`: `Number!`
* Difficulty of the game
6. `Capacity`: `Number!`
* Total Number of Players allowed to play at a time
7. `Story`: `String!`
* History about this game
8. `Available`: `Binary!`
* Indicate if this game available to play
9. `Players`: `Map{Capacity}`
* List of current players in the game
10. `Total_Questions`: `Number!`
* Number of questions going to be in the game
11. `Total_Hints`: `Number!`
* Number of hints player allowed to use
12. `Hints`: `Map{Total_Questions}!`
* Hints for each question if players stuck
13. `Game_Story`: `Map{Total_Questions}!`
* Questionnnn
14. `Question_Image`: `Map{Total_Questions}!`
* Image for each question as **visual aid**
15. `Answer_Type`: `Map{Total_Questions}!`
* Different ways for player to Enter their guesses.
16. `Answers`: `Map{Total_Questions}!`
* Right answer for each question