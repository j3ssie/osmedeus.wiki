# Advanced Usage

If you have no idea what are you doing just type
```
./osmedeus.py -t example.com
```
Osmedeus will run only theses module: 
* Subdomain Scanning
* ScreenShot the target
* Subdomain TakeOver Scanning
* Port Scanning and Vulnerable Scan

Using `-T` option for list of targer from the file
```
./osmedeus.py -T list_of_domain.txt
```

# List all module 
```
./osmedeus.py -M
```


# Using specific module

### Scanning subdomain and Subdomain TakeOver

```
./osmedeus.py -m subdomain -t example.com
```

### Screenshot the target
```
./osmedeus.py -m portscan -t example.com
```

### Port Scan and Vulnerable Scan on the target
```
./osmedeus.py -m portscan -t example.com
```

### Vulnerable Scan on the target
```
./osmedeus.py -m vuln -t example.com
```

### Doing directory search on the target 
```
./osmedeus.py -m dir -t example.com
```

### Doing brute force on the service result from scanning service
```
./osmedeus.py -m brute -t example.com
```

### Git repo scanning
```
./osmedeus.py -m git --git https://github.com/whatever/repo
```


### Doing some stuff with Burp State file
```
./osmedeus.py -m burp -t example.com --burp yourburpstate.xml
```