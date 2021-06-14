# Welcome to the cybersecurity wiki!

All ports even beyond 1000, whats running on those ports 
>nmap -A -p- 1.1.1.11

Whats going on on port 21 
>nmap -A -p21 
 
Generate payload for reverse shells 
>msfvenom

Tool for bruteforcing passwords for supported services, here ftp is being bruteforced for user dale from password list rockyou.txt
>hydra -t 4 -l dale -P /usr/share/wordlists/rockyou.txt -vV 10.10.10.6 ftp  