## Schema for Game Object
```
type Game @model {
  id: ID!			                                          # ID of this game	
  Title: String!		                                          # Title of this game
  Thumbnail: String!	                                                  # Thumbnail of this game
  Location: String!		                                          # Location this game takes place
  Difficulty: Int!		                                          # Difficulty of this game
  Capacity: Int!		                                          # Number of people allow to participate
  Story: String!		                                          # Background/History of the game
  Time_Limit: String!                                                     # Time allowed to play game
  Time_Left: String!                                                      # How many second left in the game
  Geo_Location: [String]                                                  # Geo Location to start the game
  Players(limit: Int = Capacity): [String]!				  # List of Players who are currently in this game
  Finished: Boolean!                                                      # true = win / false = not finished the game
  In_Progress: Boolean!                                                   # true = in progress/ false = not in progress
  Total_Questions(limit: Int = 15): Int!				  # Number of Questions
  Total_Hints(limit: Int = 5): Int!					  # Number of Hints player allowed to use
  Hint_Count: Int!                                                        # Number of hints used by player
  At_Question: Int!                                                       # Index to indicate what question the whole game at!
  Questions(limit: Int = 99): [Question]!  @connection(name:"GamePlay")   # List of Question of the game
  Review: [Review]!   @connection(name:"GamePlay")                        # Review Object (Rating + Feedback + username)
  ReviewCount: Int!                                                       # Number of reviews has been submitted
  Average_Rating: String!                                                 # Average Rating extracted from review count
  Aid_Stuffs: [String]                                                    # Additional Information(saved for future expansion)
  Record: [Record] @connection(name:"gameRecord")			  # To record username + time spent for this game
}
```
## Schema for Question Object
```
type Question @model{
  id: ID!                                                                 # ID of question
  game: Game  @connection(name:"GamePlay")                                # ID of game this question belongs to
  Instruction: String!                                                    # Guide to help players unlock the question
  Question_Geo: [String]!                                                 # GeoLocation to unlock the question
  Question: String!                                                       # Content of this question user have to answer
  Question_Aid: String                                                    # Image to aid answering the question
  Answer_Type: String!                                                    # Answer type to be rendered
  Answer: String!                                                         # Answer user have to guess right
  Answer_Aid0: [String]                                                   # For special type of answer
  Answer_Aid1: [String]                                                   # For special type of answer
  Answer_Aid2: [String]                                                   # For special type of answer
  Answer_Aid3: [String]                                                   # For special type of answer                          
  Hint: String!                                                           # When they don't know the answer
}
```
## Schema for Review Object
```
type Review @model{
  id: ID!                                                                 # ID of the review
  game: Game @connection(name:"GamePlay")                                 # ID of game this review belongs to
  rating(limit: Int = 5): Int!                                            # Rating part of the review (1-5)
  review: String!                                                         # Content of the review
  username: String!                                                       # Name of user who submitted the review
}
```

## Schema for User Profile Object
```
type UserProfile @model {
  id: ID!                                                                 # SUB (unique identifier) of the user
  Username: String!                                                       # Username of user
  Name: String!                                                           # Real name or fake name
  Bio: String!                                                            # Bio of the user
  ProfilePic: String!                                                     # Link to image that user want to be displayed
  isAdmin: Boolean                                                        # Check if this user belongs to admin group
  record: Record @connection(name:"gameRecord")                           # ID of record of game this user has finished
}
```
## Schema for Record Object
```
type Record @model{
  id: ID!                                                                 # ID of the record 
  game: Game @connection(name:"gameRecord")                               # ID of the game this record belongs to
  user: UserProfile @connection(name:"gameRecord")                        # ID of user whose the owner of this record
  time: String!                                                           # Time the owner spent to beat the game
}
```