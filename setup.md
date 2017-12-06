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