# Fawn-Write-up Cybersecurity-learning-journey
# HackTheBox

I just solved Fawn on Hack The Box! https://lnkd.in/ecUbt_k9 #HackTheBox #HTB #CyberSecurity #EthicalHacking #InfoSec #PenTesting


# Hack The Box - Starting Point Writeups

This repository contains my personal walkthroughs and notes for Hack The Box Starting Point machines.

## Machines Completed
- Fawn

## Disclaimer
These writeups are for educational purposes only.


## Target IP
10.129.166.88

## Enumeration
```bash
nmap -sV -sC 10.129.166.88
````

### Results

* Port 21: FTP
* Anonymous login enabled
* `flag.txt` available


## FTP Access

bash
ftp 10.129.166.88


### Credentials

* Username: anonymous
* Password: anonymous


## Download Flag

bash
get flag.txt

## Read Flag

bash
cat flag.txt

## Lessons Learned

* FTP anonymous login
* Basic enumeration with Nmap
* File retrieval using FTP



Hack The Box! https://lnkd.in/ecUbt_k9 #HackTheBox #HTB #CyberSecurity #EthicalHacking #InfoSec #PenTesting
