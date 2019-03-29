Osmedeus
============
Automatic Reconnaisance and Scanning in Penetration Testing

# Installation in detail

## For Kali Linux
```
git clone https://github.com/j3ssie/Osmedeus
cd Osmedeus
./install.sh
```

## For *nix OS
Check out default shell and package manager in the install and you will be fine
```
git clone https://github.com/j3ssie/Osmedeus
cd Osmedeus
./install.sh
```


## For MacOS
Install golang [official](https://golang.org/dl/) or using [homebrew](https://ahmadawais.com/install-go-lang-on-macos-with-homebrew/) and nmap, masscan.
Setup your GOPATH like in the install file and you're good to run. Most of those tools are work fine on MacOS but to install massdns you gonna need to change options to install it from `make` to `make nolinux` in install.sh.

```
git clone https://github.com/j3ssie/Osmedeus
cd Osmedeus
./install.sh
```


