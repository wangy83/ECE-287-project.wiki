************
This code is to display the colors of the squares and balls on screen,"111"represent color black, "000"represent color white, “011”as blue, "010"as green,when the reset button is pressed,the 9x9 matrix will display black,when reset is released it will turn white and when player press a button and move on the chessboard,once he/she choose a position it will appear blue ball,same logic as player 2,instead of displaying blue ball,player 2 will display green ball.
************

      raw:process(clk25, RST, hPos, vPos, videoOn)
      begin
	if(RST = '1')then
		RGB <= "111";
	elsif(clk25'event and clk25 = '1')then
		if(videoOn = '1')then
			if((hPos >= 120 and hPos <= 540) AND (vPos >= 30 and vPos <= 32))then
				tHRGB <= "000";
			elsif((hPos >= 120 and hPos <= 540) AND (vPos >= 72 and vPos <= 74))then
				RGB <= "000";
			elsif((hPos >= 120 and hPos <= 540) AND (vPos >= 114 and vPos <= 116))then
				RGB <= "000";
			elsif((hPos >= 120 and hPos <= 540) AND (vPos >= 156 and vPos <= 158))then
				RGB <= "000";
			elsif((hPos >= 120 and hPos <= 540) AND (vPos >= 198 and vPos <= 200))then
				RGB <= "000";
		   elsif((hPos >= 120 and hPos <= 540) AND (vPos >= 240 and vPos <= 242))then
				RGB <= "000";
			elsif((hPos >= 120 and hPos <= 540) AND (vPos >= 282 and vPos <= 284))then
				RGB <= "000";
			elsif((hPos >= 120 and hPos <= 540) AND (vPos >= 324 and vPos <= 326))then
				RGB <= "000";
			elsif((hPos >= 120 and hPos <= 540) AND (vPos >= 366 and vPos <= 368))then
				RGB <= "000";
			elsif((hPos >= 120 and hPos <= 540) AND (vPos >= 408 and vPos <= 410))then
				RGB <= "000";
			elsif((hPos >= 120 and hPos <= 540) AND (vPos >= 450 and vPos <= 452))then
				RGB <= "000";
			elsif((vPos >= 30 and vPos <= 452) AND (hPos >= 120 and hPos <= 122))then
				RGB <= "000";
			elsif((vPos >= 30 and vPos <= 452) AND (hPos >= 162 and hPos <= 164))then
				RGB <= "000";
			elsif((vPos >= 30 and vPos <= 452) AND (hPos >= 204 and hPos <= 206))then
				RGB <= "000";
			elsif((vPos >= 30 and vPos <= 452) AND (hPos >= 246 and hPos <= 248))then
				RGB <= "000";
			elsif((vPos >= 30 and vPos <= 452) AND (hPos >= 288 and hPos <= 290))then
				RGB <= "000";	
			elsif((vPos >= 30 and vPos <= 452) AND (hPos >= 330 and hPos <= 332))then
				RGB <= "000";	
			elsif((vPos >= 30 and vPos <= 452) AND (hPos >= 372 and hPos <= 374))then
				RGB <= "000";	
			elsif((vPos >= 30 and vPos <= 452) AND (hPos >= 414 and hPos <= 416))then
				RGB <= "000";
			elsif((vPos >= 30 and vPos <= 452) AND (hPos >= 456 and hPos <= 458))then
				RGB <= "000";
			elsif((vPos >= 30 and vPos <= 452) AND (hPos >= 498 and hPos <= 500))then
				RGB <= "000";
			elsif((vPos >= 30 and vPos <= 452) AND (hPos >= 540 and hPos <= 542))then
				RGB <= "000";
			elsif(circle(hpos, vpos, 142 + 42 * player1x, 52 + 42 * player1y, 20) = '1') then
				RGB <= "011";		
		   elsif A = 1 and (circle(hpos, vpos, 142 + 42 * 0, 52 + 42 * 0, 20) = '1')then
				RGB <= "011";
			elsif B = 1 and (circle(hpos, vpos, 142 + 42 * 0, 52 + 42 * 1, 20) = '1')then
				RGB <= "011";
			elsif C = 1 and (circle(hpos, vpos, 142 + 42 * 0, 52 + 42 * 2, 20) = '1')then
			   RGB <= "011";
			elsif D = 1 and (circle(hpos, vpos, 142 + 42 * 1, 52 + 42 * 0, 20) = '1')then
			   RGB <= "011";
			elsif E = 1 and (circle(hpos, vpos, 142 + 42 * 1, 52 + 42 * 1, 20) = '1')then
			   RGB <= "011";
			elsif F = 1 and (circle(hpos, vpos, 142 + 42 * 1, 52 + 42 * 2, 20) = '1')then
			   RGB <= "011";
			elsif G = 1 and (circle(hpos, vpos, 142 + 42 * 2, 52 + 42 * 0, 20) = '1')then
			   RGB <= "011";
			elsif H = 1 and (circle(hpos, vpos, 142 + 42 * 2, 52 + 42 * 1, 20) = '1')then
			   RGB <= "011";
			elsif I = 1 and (circle(hpos, vpos, 142 + 42 * 2, 52 + 42 * 2, 20) = '1')then
			   RGB <= "011";
			elsif A = 2 and (circle(hpos, vpos, 142 + 42 * 0, 52 + 42 * 0, 20) = '1')then
				RGB <= "010";
			elsif B = 2 and (circle(hpos, vpos, 142 + 42 * 0, 52 + 42 * 1, 20) = '1')then
				RGB <= "010";
			elsif C = 2 and (circle(hpos, vpos, 142 + 42 * 0, 52 + 42 * 2, 20) = '1')then
			   RGB <= "010";
			elsif D = 2 and (circle(hpos, vpos, 142 + 42 * 1, 52 + 42 * 0, 20) = '1')then
			   RGB <= "010";
			elsif E = 2 and (circle(hpos, vpos, 142 + 42 * 1, 52 + 42 * 1, 20) = '1')then
			   RGB <= "010";
			elsif F = 2 and (circle(hpos, vpos, 142 + 42 * 1, 52 + 42 * 2, 20) = '1')then
			   RGB <= "010";
			elsif G = 2 and (circle(hpos, vpos, 142 + 42 * 2, 52 + 42 * 0, 20) = '1')then
			   RGB <= "010";
			elsif H = 2 and (circle(hpos, vpos, 142 + 42 * 2, 52 + 42 * 1, 20) = '1')then
			   RGB <= "010";
			elsif I = 2 and (circle(hpos, vpos, 142 + 42 * 2, 52 + 42 * 2, 20) = '1')then
			   RGB <= "010";
			elsif winner = "01" and ((vPos >= 30 and vPos <= 452) AND (hPos >= 120 and hPos <= 540)) then
				RGB <= "011";
			elsif winner = "10" and ((vPos >= 30 and vPos <= 452) AND (hPos >= 120 and hPos <= 540)) then
				RGB <= "010";
				
			else
				RGB <= "111";
			end if;
		else
			RGB <= "000";
		end if;
	end if;
     end process;