****************
To limit each player's steps not going out of the chessboard.(9x9)
****************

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