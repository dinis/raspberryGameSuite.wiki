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

## BD structure: invites and players

In order to start a game, the user X invites a user Y to play.
User Y can accept (or refuse), and therefore start the game (or not).

Or, user X just wants to play a game, and therefore asks the server to play a game.
No one is invited.

| game - player | table |
| ------- | ----- |
| id | key of the table |
| game_id | id of the game |
| user_id | user invited ou inviting |
| status | status of user: inviting, invited, accept, refused |
| user_order | order used on the game | 
| invite_date | date of creation of the row |

This table should include all players (even if they refuse) for each game.
Also it determines playing order.

## Simple game: Tic Tac Toe

In order to save all the moves in Tic Tac Toe, we should use a moves' table.

| game_tictactoe_moves | table |
| ---- | ---- |
| id | key of the table |
| game_id | game been played |
| user_id | user playing the move |
| position_x | x coordinate of the move |
| position_y | y coordinate of the move |
| move_date | date of the move |

## Simple game: Quarto

This game is played in two steps, player X chooses one piece that Y places it.
Therefore a move, composed by the two steps, is assigned to the second player (Y in our example).

| game_quatro_moves | table |
| ----- | ---- |
| id | key of the table |
| game_id | game been played |
| first_user_id | player proposing the piece |
| second_user_id | player placing the piece | 
| piece | piece to be played |
| position_x | x coordinate for the move |
| position_y | y coordinate for the move |
| first_step_date | date for the first step |
| second_step_date | date for the second step |

## Simple game: Naval Battle

Naval Battle is also played in two parts, but now, at the beginning each player puts all the boats on place.
And in the second part they try to bomb the boats.

| game_navalbattle_preparation | table for preparation |
| ---- | ---- |
| id | key of the table |
| game_id | game to be played |
| user_id | player placing each piece |
| piece | information of the piece ... (not yet designed) |
| placing_date | date |

| game_navalbattle_moves | table of moves |
| ---- | ---- |
| id | key of the table |
| game_id | game been played |
| user_id | player bombing |
| position_x | x coordinate of the bombing |
| position_y | y coordinate of the bombing |
| result | water or fire |
| move_date | date |