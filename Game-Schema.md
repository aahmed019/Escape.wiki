## Schema
```
type Game @model {
  id: ID!			                                          #ID of game	
  Title: String!		                                    #Title of game
  Thumbnail: String!	                                  #Link to thumnail image
  Location: String!		                                  #Location this game takes place
  Difficulty: Int!		                                  #Difficult of the game (rated by admins)
  Capacity: Int!		                                    #Number of people allow to participate
  Story: String!		                                    #Story of the game
  Time_Limit: String!                                   #Time allowed to play game
  Geo_Location: [String]                                #Geo Location to start the game
  Players(limit: Int = Capacity): [String]!						  #List of Players who are currently in this game
  Finished: Boolean!                                    #true = win / false = not finished the game
  Total_Questions(limit: Int = 15): Int!						    #Number of Questions
  Total_Hints(limit: Int = 5): Int!								      #Number of Hints player allowed to use
  At_Question: Int!                                     #Index to indicate what question the whole game at!
  Questions(limit: Int = 99): [Question]!  @connection(name:"GamePlay")  #List of Question of the game
  Rating(limit: Int = 5):Int									          #Rating user leave when finish the game
  Review: String												                #Review user leave when finish the game
  Aid_Stuffs: [String]											            #Aid stuffs for different type of answer
}
# define Question model/object
type Question @model{
  id: ID!                                       #ID of question
  game: Game  @connection(name:"GamePlay")      #What game this question belongs to
  Instruction: String!                          #To indicate how the player can unlock the question
  Question_Geo: [String]!                       #GeoLocation to unlock the question
  Question: String!                             #Question user have to answer
  Question_Aid: String                          #Image to aid answering the question
  Answer_Type: String!                          #Type of answer used to render the way user input answer
  Answer: String!                               #Answer user have to guess right
  Answer_Aid0: [String]                         #For special type of answer
  Answer_Aid1: [String]                         #For special type of answer
  Answer_Aid2: [String]                         #For special type of answer
  Answer_Aid3: [String]                         #For special type of answer                          
  Hint: String!                                 #When they don't know the answer
}

```

## List of Queries / Mutations/ Subscriptions
```
mutation CreateGame{
  createGame(input:{
    id: 2
    Title: "Hero of the Angle"
    Thumbnail: "https://cdn.discordapp.com/attachments/629102063107964961/644893758793449494/image0.jpg"
    Location: "CCNY"
    Difficulty: 3
    Capacity: 15
    Story: "The once general of the Civil War Alexander S. Webb, who received a Medal of Honor for his battle of Gettysburg, is trapped. The general who was a president of CCNY was made into a statue where his soul is contained. General webb is trapped in a prison forever to watch time continue as he cannot move on himself. We need to free the hero from his prison by connecting his legacy to those who have already been freed."
    Time_Limit: "1800"
    Geo_Location: [
      "40.820583",
      "-73.949105"
    ]
    Players: []
    Finished: false
    Total_Questions: 11
    Total_Hints: 3
    At_Question: 0
    Rating: 0
  }){
    id
    Title
    Thumbnail
    Location
    Difficulty
    Capacity
    Story
  }
}


mutation CreateQuestion{
  createQuestion(input:{
    id:"002006"
    Instruction: "Pull out your calculator"
    Question_Geo: [
      "40.820772",
      "-73.948758"
    ]
    Question:"Finley, Horace, Harleston, and Marshak are arguably so old, that no one could remember the order of these presidents."
    Question_Aid: "#"
    Answer_Type: "Ordering"
    Answer:"1,2,3,4"
    Hint: "Order the given picture by their presidential order"
    Answer_Aid0:["2","3","1","4"]
    Answer_Aid1:[
      "https://cdn.discordapp.com/attachments/161254058957602818/646571469467418644/Horace.jpg",
      "https://cdn.discordapp.com/attachments/161254058957602818/646571486932500480/Finley.jpg",
      "https://cdn.discordapp.com/attachments/161254058957602818/646571499691573258/Marshak.jpeg",
      "https://cdn.discordapp.com/attachments/161254058957602818/646571510986702852/Harleston.jpg"
    ]
    Answer_Aid2:[]
    Answer_Aid3:[]
    questionGameId: 2
  }){
    Question
    Answer
    Hint
  }
}


query GetQuestion{
  getQuestion(
    id:"0203"
  ){
    id
    Answer_Aid0
    
  }
}


query ListGames{
  listGames{
    items{
      id
      Title
      Thumbnail
      Location
      Difficulty
      Capacity
      Story
      Time_Limit
      Rating
      Questions{
        items{
          id
        }
      }
    }
  }
}
```