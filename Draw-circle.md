********
This code is the logic we used to draw the circle and printed on the screen
********
       `impure function circle(rx, ry, x, y, r : integer) return std_logic is
	begin	
        if (rx - x)**2 + (ry - y)**2 < r*r then
        return '1';
	else
	return '0';
	end if;
	end circle;`