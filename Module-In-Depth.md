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

# Screenshot the list of domain and do Port Scan on it
```
./osmedeus.py -m portscan -t example.com
```
Osmedeus will run these tools below 
* **aquatone** for screenshot the target
* **Eyewithness** for screenshot the target
* **masscan** for portscanning