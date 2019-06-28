This page gonna explain what exactly each module are doing

# Scanning subdomain and Subdomain TakeOver

```
./osmedeus.py -m subdomain -t example.com
```
Osmedeus will run these tools below 
* **amass**
* **subfinder**
* **gobuster** for brute force domain
* **goaltdns** for create permutation domain
* **massdns** for brute force domain
* Join the result and unique it

# Screenshot
```
./osmedeus.py -m screenshot -t example.com
```
Osmedeus will run these tools below 
* **aquatone** for screenshot and footprinting the target
* **gowitness** for screenshot the target

# Git repo scanning
Scanning the repo for sensitive data.

```
./osmedeus.py -m git -i https://github.com/whatever/repo
```

Osmedeus will run these tools below 
* **truffleHog** for scanning repo
* **gitleaks** for scanning repo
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
./osmedeus.py -m portscan -i 1.2.3.4/24
./osmedeus.py -m portscan -I list_target.txt
```
* **massdns ptr script**  for create ip from list of domain for masscan 
* **masscan** for quick portscanning
* **nmap** for more accurate result 
* **vulners nmap script** for vulnerable scan based on version 
* **nmap-bootstrap** for create beautify HTML report
* **csvlook** for create beautify console report
* **gowitness* for screen new port found

# Vulnerable Scan
```
./osmedeus.py -m vuln -i example.com
./osmedeus.py -m vuln -I list_target.txt
```
* **vulners nmap script** for vulnerable scan based on version 
* **nmap-bootstrap** for create beatify report
* **csvlook** for create beautify console report
* **gowitness* for screen new port found

# Doing directory search on the target 
```
./osmedeus.py -m dir -i example.com
./osmedeus.py -m dir -I list_target.txt
```
Osmedeus will run these tools below 
* **wfuzz** for common directory search
* **dirsearch** for common directory search
* **gobuster** for brute force directory 
