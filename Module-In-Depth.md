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

