Syntax is:
cut -d "specifiy the delimiter" -f a_number_or_multiple_ones

delimiter is the separator 
after the f flag, we can specify which sections we want to be included in the output

to use with [[tcpdump]], the syntax is:

sudo tcpdump -nn -i wlan0 | cut -d ' ' -f 3