****
This part of code is state our input and output.
****
  
    `Port ( CLK : in  STD_LOGIC;
	   VGA_CLOCK : out STD_LOGIC;
           RST : in  STD_LOGIC;
	   p1_button,p2_button : in STD_LOGIC;
	   PS2_CLK : in STD_LOGIC;
	   PS2_DAT : in STD_LOGIC;
	   move_left : in std_LOGIC;
	   move_right: in std_LOGIC;
	   move_up   : in std_LOGIC;
	   move_down : in std_logic;
           HSYNC : out  STD_LOGIC;
           VSYNC : out  STD_LOGIC;
           RGB : out  STD_LOGIC_VECTOR (2 downto 0)`
    
	   

****
To list the signals,constants and import our keyboard and debounce codes.
****

        architecture Behavioral of TicTacToe is
        component ps2_keyboard is
	GENERIC(
        clk_freq              : INTEGER := 50_000_000; --system clock frequency in Hz
        debounce_counter_size : INTEGER := 8);         --set such that (2^size)/clk_freq = 5us (size = 8 for 50MHz)
	PORT(
        clk          : IN  STD_LOGIC;                     --system clock
        ps2_clk      : IN  STD_LOGIC;                     --clock signal from PS/2 keyboard
        ps2_data     : IN  STD_LOGIC;                     --data signal from PS/2 keyboard
        ps2_code_new : OUT STD_LOGIC;                     --flag that new PS/2 code is available on ps2_code bus
        ps2_code     : OUT STD_LOGIC_VECTOR(7 DOWNTO 0)); 
	end component;
	signal clk25 : std_logic := '0';
	constant HD : integer := 639;  --  639   Horizontal Display (640)
	constant HFP : integer := 16;         --   16   Right border (front porch)
	constant HSP : integer := 96;       --   96   Sync pulse (Retrace)
	constant HBP : integer := 48;        --   48   Left boarder (back porch)
	constant VD : integer := 479;   --  479   Vertical Display (480)
	constant VFP : integer := 10;       	 --   10   Right border (front porch)
	constant VSP : integer := 2;				 --    2   Sync pulse (Retrace)
	constant VBP : integer := 33;       --   33   Left boarder (back porch)
	signal hPos : integer := 0;
	signal vPos : integer := 0;
	signal videoOn : std_logic := '0';
	signal player1x : integer:=1;
	signal player1y : integer:=1;
	signal ps2_code1 : std_logic_vector(7 downto 0);
	signal ps2_code_new1 : std_logic;
	signal  x,y  : integer;
	signal  A,B,C,D,E,F,G,H,I : integer := 0;
	signal button_counter : integer;
	signal winner : std_LOGIC_VECTOR(1 downto 0);

********
This code is the logic we used to draw the circle and printed on the screen
********
        impure function circle(rx, ry, x, y, r : integer) return std_logic is
	begin	
        if (rx - x)**2 + (ry - y)**2 < r*r then
        return '1';
	else
	return '0';
	end if;
	end circle;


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
