# STRUCTURE ANALYSIS

The code is structured into three different parts depending on the type of function: board displacement functions, token position functions and checking position functions. 

The board displacement functions are the ones that allow the code to create the matrix of the board and also show it in the console of the program. 

`def crear_matriu():` and `def mostrar_tauler(M):` are this type of function. We can see that the showing function (mostrar tauler) takes in M as an argument, this is the empty matrix that `def crear_matriu():` remodels with the correct dimensions. 

Then, we find the token position functions: 

`def jugador_funcio ():`

`def random_jugada ():`

This two functions describe the player move and the random move of the computer. Here we establish the piece of each player, giving the user the token 'O' and the program gets the token 'X', just as the instructions indicated. 

Last, but not least, we have the checking position functions, the ones that in every move will check if there is a 4 in a row or not. 

`def quatre_horitzontal ():`

`def quatre_vertical ():`

`def diagonal_positiva():`

`def diagonal_negativa():`

`def comprovar ():`


For instance, if the token 'O' gets a 4 position row, the user wins, but if the token 'X' is the one that gets it first, the user loses. 
With this functions, the game finishes with a conclusive message. 

Play to find it out!