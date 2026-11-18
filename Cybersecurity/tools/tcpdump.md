A cli packet capture tool. 
Must run with sudo.

-n     Don't convert addresses (i.e., host addresses, port numbers, etc.) to names., -nn for extra
-v, -vv, -vvv: for verbose, more v means more verbosity(details)

-r file_name to read a file
-D to list interfaces
-i interface_name to read an interface and ctrc+c to stop the scanning
-c limit_number to stop the scan after capturing limit_number packets
-A Print each packet in ASCII, handy for capturing webpages, to tryly use this feature, convert what we are searching for into ascii, eg PK(local file header of zip files when converted into ascii) for zip files
-s number, truncate number bytes of data, 0 means allk


just add protocol name to filter by those protocols

to filter by specific flags of tcp, we use:
tcp\[tcpflags] == tcp-ack/tcp-syn/tcp-fin/tcp-push/tcp-urg/tcp-rst option. For example, tcp\[tcpflags] == tcp-pushdisplays packets with only the PSH flag set.

In order to match packets with multiple TCP flags, you must first calculate the decimal value of the flag section of the TCP header. The 8 flags are ordered as shown below.
![[Pasted image 20261106165116.png]]

If you want to match packets with multiple flag bits on, convert the flags into a decimal value and use this number in tcp[tcpflags] == x. For example, for packets with the PSH and ACK flags set, the decimal value becomes 00011000 = 24, and the expression becomes tcp[tcpflags] == 24, as shown below.


Can be paired with [[cut]] or other text manipulation tools to filter efficiently.

example: sudo tcpdump -nn -i wlan0 | cut -d ' ' -f 3
here space is the delimiter, so it used empty space in the output to separate sections in each line and the output is the 3rd separated component


Another flexible altenative to [[cut]] is [[awk]]

Also see [[grep]]

use "wc -l" to count the number of lines
use:  rg --passthru --color=always -i -F 'TTL'   to highlight any terms containing TTL

**checksums** are stored in hexadecimal formats