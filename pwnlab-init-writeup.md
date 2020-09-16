**pwnlab-init-writeup**

### # Nmap -A -T4 -p- $ip
### # Ports 111, 48170,51403, and 3306 (mysql)
### # Dirb $ip
### # Tried sql injection and basic LFI
### # Tried LFI base 64 bypass on upload page
### # Page refers to config page
### # LFI base 64 on config page
### # Username and password formysql
### # Mysql -h $ip -u root – p
### # Show databases;
### # Use $database;
### # Select * from $database;
### # Password base64 decode pass fields
### # Login then upload reverse shell

