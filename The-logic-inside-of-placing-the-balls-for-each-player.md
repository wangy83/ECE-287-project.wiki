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
