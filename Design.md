****
![](https://github.com/wangy83/ECE-287-project/blob/master/TicTacToe_diagram.jpg)
****
This part of code is state our input and output.
****
   https://github.com/wangy83/ECE-287-project/blob/34231cac9d26705f934947a027e9d0f979319baf/TicTacToe.vhd#L7-L21

****
To list the signals, constants and import our keyboard and debounce codes.
****
   https://github.com/wangy83/ECE-287-project/blob/34231cac9d26705f934947a027e9d0f979319baf/TicTacToe.vhd#L24-L63

********
This code is the logic we used to draw the circle and printed on the screen
********
https://github.com/wangy83/ECE-287-project/blob/34231cac9d26705f934947a027e9d0f979319baf/TicTacToe.vhd#L66-L73

************
This code is to display the colors of the squares and balls on screen,"111 "represent color black, "000" represent color white, “011” as blue, "010" as green, when the reset button is pressed, the 10*10 chessboard will display black, when reset is released it will turn white and when player press a button and move on the chessboard, once he/she choose a position it will appear blue ball,same logic as player 2,instead of displaying blue ball,player 2 will display green ball.
************
   https://github.com/wangy83/ECE-287-project/blob/34231cac9d26705f934947a027e9d0f979319baf/TicTacToe.vhd#L160-L259


************
To limit each player's steps not going out of the chessboard.(9x9)
************
  https://github.com/wangy83/ECE-287-project/blob/34231cac9d26705f934947a027e9d0f979319baf/TicTacToe.vhd#L355-L399

****************   
Because our game's rule is whoever gets three of their balls in a row horizontally, slant or vertically in the 10x10 board. We set A, B, C, D, E, F, G, H, I as variables in 3x3 board inside of our chessboard.We set x,y as coordinates A="00"=0,b="01"=1......to I="22", the logic inside each letter is that when player 1 have chosen his/her position and locked in, the square will appear a blue chess, same logic as player2, instead of displaying blue chess,it displays green chess, we used elsif logic to complement the idea.
The last reset statement is to reset the game.
****************
  https://github.com/wangy83/ECE-287-project/blob/34231cac9d26705f934947a027e9d0f979319baf/TicTacToe.vhd#L264-L353

****************
This logic is to determine which player wins.Whoever gets three of their balls in a row horizontally, vertically, or slant wins.Winner "01" represent as player1, winner "10" represent as player 2. When the reset button is pressed, the game is reset.
****************
  https://github.com/wangy83/ECE-287-project/blob/34231cac9d26705f934947a027e9d0f979319baf/TicTacToe.vhd#L402-L444
