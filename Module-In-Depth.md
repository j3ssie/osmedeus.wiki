This page gonna explain what exactly each module are doing

# Scanning subdomain and Subdomain TakeOver

```
./osmedeus.py -m subdomain -t example.com
```
Osmedeus will run these tools below 
* **amass**
* **subfinder**
* **gobuster** for brute force domain
* ~~**massdns** for brute force domain~~ 
* Join the result and unique it

# Screenshot
```
./osmedeus.py -m screenshot -t example.com
```
Osmedeus will run these tools below 
* **aquatone** for screenshot and footprinting the target
* ~~**Eyewithness** for screenshot the target~~

# Git repo scanning
Scanning the repo for sensitive data.
```
./osmedeus.py -m git --git https://github.com/whatever/repo
```
Osmedeus will run these tools below 
* **truffleHog** for scanning repo
* **gitrob** for scanning entire repo of that account

_Make sure you already run this `export GITROB_ACCESS_TOKEN=deadbeefdeadbeefdeadbeefdeadbeefdeadbeef`_

# IPSpace
```
./osmedeus.py -m ip whatever_company
```
Discover IP Address of the target from a great resource without register or any API key [Details](https://github.com/j3ssie/IPOsint)

# CorsScan and SSL Scan
It's all in the name 

# Port Scan
```
./osmedeus.py -m portscan -t example.com
./osmedeus.py -m portscan -T list_target.txt
```
* **massdns ptr script**  for create ip from list of domain for masscan 
* **masscan** for quick portscanning
* **nmap** for more accurate result 
* **vulners nmap script** for vulnerable scan based on version 
* **nmap-bootstrap** for create beatify report

# Vulnerable Scan
```
./osmedeus.py -m vuln -t example.com
./osmedeus.py -m vuln -T list_target.txt
```
* **vulners nmap script** for vulnerable scan based on version 
* **nmap-bootstrap** for create beatify report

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

# Scanning with Burp State file
Doing some stuff like link finding, SQL Injection scan from your burp state file.
```
./osmedeus.py -m burp -t example.com --burp yourburpstate.xml
```
Osmedeus will run these tools below 
* **linkfinder** for finding URL
* **sqlmap** for scanning sqli in burp state
* **SleuthQL** for detect sqli in burp state

