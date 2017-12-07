****
This part of code is state our input and output.
****
   https://github.com/wangy83/ECE-287-project/blob/34231cac9d26705f934947a027e9d0f979319baf/TicTacToe.vhd#L7-L21

****
To list the signals,constants and import our keyboard and debounce codes.
****
   https://github.com/wangy83/ECE-287-project/blob/34231cac9d26705f934947a027e9d0f979319baf/TicTacToe.vhd#L24-L63

********
This code is the logic we used to draw the circle and printed on the screen
********
https://github.com/wangy83/ECE-287-project/blob/34231cac9d26705f934947a027e9d0f979319baf/TicTacToe.vhd#L66-L73

************
This code is to display the colors of the squares and balls on screen,"111"represent color black, "000"represent color white, “011”as blue, "010"as green,when the reset button is pressed,the 9x9 matrix will display black,when reset is released it will turn white and when player press a button and move on the chessboard,once he/she choose a position it will appear blue ball,same logic as player 2,instead of displaying blue ball,player 2 will display green ball.
************
   https://github.com/wangy83/ECE-287-project/blob/34231cac9d26705f934947a027e9d0f979319baf/TicTacToe.vhd#L160-L259


************
To limit each player's steps not going out of the chessboard.(9x9)
************
       process(ps2_code1)
       begin
	
	
	if (ps2_code_new1'event and ps2_code_new1 = '1') then 
	
	if    player1x > 9 then
		   player1x <= 0;
	elsif player1x < 0 then
			player1x <= 9;
	end if;
	
	if    player1y > 9 then
		   player1y <= 0;
	elsif player1y < 0 then
			player1y <= 9;
	end if;
	
	if ps2_code1 = x"23" then
		player1x <= player1x + 1; 
		
	elsif ps2_code1 = x"1C" then
			player1x <= player1x - 1;
			
	elsif ps2_code1 = x"1D" then
		   player1y <= player1y - 1;
			
	elsif ps2_code1 = x"1B" then
		   player1y <= player1y + 1;
	end if;
	
	if    player1x > 9 then
		   player1x <= 0;
	elsif player1x < 0 then
			player1x <= 9;
	end if;
	
	if    player1y > 9 then
		   player1y <= 0;
	elsif player1y < 0 then
			player1y <= 9;
	end if;
	
	end if;
           end process;

****************   
Because our game's rule is whoever get three of their balls in a row horizontally,slant or vertically in the 9x9 matrix.We set a,b,c,d,e,f,g,h,i as variables in 3x3 matrix inside of our chessboard.We set x,y as coordinates A="00"=0,b="01"=1......to I="22",the logic inside each letter is that when player 1 have chosen his/her position and locked in,the square will appear a blue ball,same logic as player 2,instead of displaying blue ball,it displays green ball,we used elsif logic to complement the idea.
The last reset statement is to reset the game.
****************
                 process(CLK)
                 begin
			x <= player1x;
			y <= player1y;
		if x = 0 and y = 0  then
			if p2_button = '1'then
		      A <= 2;
			elsif p1_button = '1' then
				A <= 1;
			end if;
			x <= player1x;
			y <= player1y;
		elsif x = 0 and y = 1 then
			if p2_button = '1'then
		      B <= 2;
			elsif p1_button = '1' then
				B <= 1;
			end if;
			x <= player1x;
			y <= player1y;
		elsif x = 0 and y = 2 then
		   if p2_button = '1'then
		      C <= 2;
			elsif p1_button = '1' then
				C <= 1;
			end if;
			x <= player1x;
			y <= player1y;
		elsif x = 1 and y = 0 then
		   if p2_button = '1'then
		      D <= 2;
			elsif p1_button = '1' then
				D <= 1;
			end if;
			x <= player1x;
			y <= player1y;
		elsif x = 1 and y = 1 then
			if p2_button = '1'then
		      E <= 2;
			elsif p1_button = '1' then
				E <= 1;
			end if;
			x <= player1x;
			y <= player1y;
		elsif x = 1 and y = 2 then
			if p2_button = '1'then
		      F <= 2;
			elsif p1_button = '1' then
				F <= 1;
			end if;
			x <= player1x;
			y <= player1y;
		elsif x = 2 and y = 0 then
			if p2_button = '1'then
		      G <= 2;
			elsif p1_button = '1' then
				G <= 1;
			end if;
			x <= player1x;
			y <= player1y;
		elsif x = 2 and y = 1 then
			if p2_button = '1'then
		      H <= 2;
			elsif p1_button = '1' then
				H <= 1;
			end if;
			x <= player1x;
			y <= player1y;
		elsif x = 2 and y = 2 then
			if p2_button = '1'then
		      I <= 2;
			elsif p1_button = '1' then
				I <= 1;
			end if;
		end if;
		
	if (RST = '1') then
		A <= 0;
		B <= 0;
		C <= 0;
		D <= 0;
		E <= 0;
		F <= 0;
		G <= 0;
		H <= 0;
		I <= 0;
	end if;
	
		
        end process;

****************
This logic is to determine which player wins.Whoever get three of their balls in a row horizontally,vertically,or slant wins.Winner "01" represent as player 1,winner "10" represent as player 2. When reset button is pressed,the game is reset.
****************
               process(ClK)
               begin
		if    A = 1 and B = 1 and C = 1 then
			winner <= "01";
		elsif D = 1 and E = 1 and F = 1 then
			winner <= "01";
		elsif G = 1 and H = 1 and I = 1 then
			winner <= "01";
		elsif A = 1 and D = 1 and G = 1 then
			winner <= "01";
		elsif B = 1 and E = 1 and H = 1 then
			winner <= "01";
		elsif C = 1 and F = 1 and I = 1 then
			winner <= "01";
		elsif A = 1 and E = 1 and I = 1 then
			winner <= "01";
		elsif G = 1 and E = 1 and C = 1 then
			winner <= "01";
		end if;
		
		if A = 2 and B = 2 and C = 2 then
			winner <= "10";
		elsif D = 2 and E = 2 and F = 2 then
			winner <= "10";
		elsif G = 2 and H = 2 and I = 2 then
			winner <= "10";
		elsif A = 2 and D = 2 and G = 2 then
			winner <= "10";
		elsif B = 2 and E = 2 and H = 2 then
			winner <= "10";
		elsif C = 2 and F = 2 and I = 2 then
			winner <= "10";
		elsif A = 2 and E = 2 and I = 2 then
			winner <= "10";
		elsif G = 2 and E = 2 and C = 2 then
			winner <= "10";
		end if;	
		
		if RST = '1' then
		winner <= "00";
		end if;
		
                end process;
