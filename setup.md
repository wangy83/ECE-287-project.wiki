****
This part of code is state our input and output.
****
`   library IEEE;
    use IEEE.STD_LOGIC_1164.ALL;
    use IEEE.STD_LOGIC_UNSIGNED.ALL;
    use IEEE.NUMERIC_STD.ALL;  
    entity TicTacToe is
    Port ( CLK : in  STD_LOGIC;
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
           RGB : out  STD_LOGIC_VECTOR (2 downto 0)
			   
		end TicTacToe	  );`



****
To list the signals,constants and import our keyboard and debounce codes.
****

`architecture Behavioral of TicTacToe is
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
	signal winner : std_LOGIC_VECTOR(1 downto 0);`