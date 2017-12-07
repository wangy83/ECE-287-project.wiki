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
