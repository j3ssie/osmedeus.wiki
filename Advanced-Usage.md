# Advanced Usage

If you have no idea what are you doing just type
```
./osmedeus.py -t example.com
```
Osmedeus will run as a quick speed: 
* Subdomain Scanning.
* ScreenShot the target.
* Subdomain TakeOver Scanning.
* Technology Detection.
* Scanning for CorsScan.
* Discovery IP space.
* SSL Scan.
* Port Scanning.
* Directory search.
* Vulnerable Scan.

Using `-T` option for a list of target from the file
```
./osmedeus.py -T list_of_domain.txt
```

## Continuous Scan
By default, Osmedeus will automatically detect which command was done and reduce time to run on the same target. If you really wanna run it again just delete the old workspace folder, using `-w new_workspace_folder name` or simply by using `-f` options to force rerun anything.

# Using specific module
### List all module 
```
./osmedeus.py -M
```



**_Tips: You can even specify more module in once time for example `-m "portscan, dir"` will run Port Scan and directory search._**

### Scanning subdomain and Subdomain TakeOver

```
./osmedeus.py -m subdomain -t example.com
```


### Port Scan and Vulnerable Scan on the target
_**Note: `-t result_folder_name` option in this case just create a folder under workspaces folder to store the output real input in this case is `-i <target>` or `-i <list_of_targets>` option.**_

```
./osmedeus.py -m portscan -i "1.2.3.4/24"
./osmedeus.py -m portscan -i "1.2.3.4/24" -t sample
./osmedeus.py -m portscan -I hosts_file.txt
```

### Vulnerable Scan on the target
```
./osmedeus.py -m vuln -i 1.2.3.4/24
./osmedeus.py -m vuln -I hosts_file.txt
```

### Doing directory search on the target 
```
./osmedeus.py -m dir -i example.com
./osmedeus.py -m dir -I hosts_file.txt
```


### Git repo scanning
```
python3 osmedeus.py -t sample2 -m git -i https://github.com/do_not/try_my_repo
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

## Profile Scan
By default, Osmedeus will run routine as quick speed but you can specific more on `core/rest/storages/commands.json`.
Running with slow speed **==** more results (not recommended unless you don't care about time)

```
./osmedeus.py -t example.com --slow
```
