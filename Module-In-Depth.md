This page gonna explain what exactly each module are doing

# Scanning subdomain and Subdomain TakeOver

```
./osmedeus.py -m subdomain -t example.com
```
Osmedeus will run these tools below 
* **amass**
* **subfinder**
* **massdns** for brute force domain
* Join the result and unique it

# Screenshot and Port Scan
```
./osmedeus.py -m portscan -t example.com
```
Osmedeus will run these tools below 
* **aquatone** for screenshot the target
* **Eyewithness** for screenshot the target
* **masscan** for portscanning

# Doing directory search on the target 
```
./osmedeus.py -m dir -t example.com
```
Osmedeus will run these tools below 
* **dirhunt** for discovery and spider the target
* **dirsearch** for common directory search
* **gobuster** for brute force directory 

# Brute-force Services
Brute-force the services from result we got from portscan module.
```
./osmedeus.py -m brute -t example.com
```
Osmedeus will run these tools below 
* **nmap** for detect services
* **brutespray** for brute-force common password on the service

*Note that if run these module directly it will scan the target from beginning*

# Git repo scanning
Scanning the repo for sensitive data.
```
./osmedeus.py -m git --git https://github.com/whatever/repo
```
Osmedeus will run these tools below 
**truffleHog** for scanning repo

# Scanning with Burp State file
Doing some stuff like link finding, SQL Injection scan from your burp state file.
```
./osmedeus.py -m burp -t example.com --burp yourburpstate.xml
```
Osmedeus will run these tools below 
* **linkfinder** for finding URL
* **sqlmap** for scanning sqli in burp state
* **SleuthQL** for detect sqli in burp state