# Reason

Making the first game's strusture and learn how to do graphic interfaces using the same example isn't a good idea.
So, we will create a simple game using the console and in another branch start to introduce the graphic interface.

# Possible games

* Tic Tac Toe ([Wikipedia](https://en.wikipedia.org/wiki/Tic-tac-toe))
* Quarto ([Wikipedia](https://en.wikipedia.org/wiki/Quarto_(board_game)))
* Battle Shipt ([Wikipedia](https://en.wikipedia.org/wiki/Battleship_(game)))

# The chosen one
The chosen example was Tic Tac Toe, know by Galo in our country.

# Steps to create a game
1. Invite a player
   1. Create messages
   1. The client has to understand the messages
   1. The server has to understand the messages
1. BD's structure
   1. General structure (invites, games won)
   1. Game specific structure to Galo
1. Game's messages
   1. Think about all games implementation
   1. Implement only Galo
   1. The client has to understand the messages
   1. The client has to understand the messages
1. Game's Logic

# Programming steps
* Create tasks
* Make code

# General structure
A specific game is represented by a string in the BD and a enumerate in Java, something like: TicTacToe.
This information should be omnipresent in the communication and useful to understand which game are we playing.

## BD structure: games
Each past, present or (possibly) future game should be an entry on table *games*:

|game | table |
| ---- | ---- |
| id | key or the table |
| user_id | user that created the game |
| game_type | string representing the game, like TicTacToe |
| status | status of invitation: inviting; rejected; running; finish |
| creation_date | date of creation |

