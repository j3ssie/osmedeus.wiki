# Advanced Usage

If you have no idea what are you doing just type
```
./osmedeus.py -t example.com
```
Osmedeus will run as a quick speed: 
* Subdomain Scanning
* ScreenShot the target
* Subdomain TakeOver Scanning
* Scanning for CorsScan
* Discovery IP space
* SSL Scan
* Port Scanning and Vulnerable Scan

Using `-T` option for a list of target from the file
```
./osmedeus.py -T list_of_domain.txt
```

Running with slow speed == more results (not recommended unless you don't care about time)

```
./osmedeus.py -t example.com --slow
```

## Custom routine
You can even custom your routine and speed for specific modules. For example HeadersScan module only works on **slow** speed but you don't want slow the entire tool down just simply modify the `core/routine.py` file.

```
...
def normal(options):
    ...

    #Change the speed to slow for the next module
    options['SPEED'] == 'slow'

    ###Headers Scan
    headers.HeadersScan(options)

    #Change the speed to quick for the next module
    options['SPEED'] == 'quick'

    ...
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