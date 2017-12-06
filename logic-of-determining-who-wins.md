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