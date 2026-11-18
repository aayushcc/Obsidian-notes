By default it uses whitespaces as field separators
Can handle multiple spaces naturally unlike [cut]

Syntax:
awk '{print $1}'
this gives us the first field 

for multiple use:
awk '{print $3, $5}'

to use alongside [[tcpdump]] use:
sudo tcpdump -nn -i wlan0 | awk '{print $3, $5}'

$NF refers to the number of fields, so it can be used to print only the last field and $(NF-x) for the (x+1)th field from the end, such as awk ‘{print $(NF-2)}’ for the third last field.