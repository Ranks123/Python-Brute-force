# Python Brute‑Force Toolkit

**Purpose:** Demonstrate brute‑force and password spraying attacks on web login forms (for authorised testing). Includes rate limiting and request throttling to avoid lockouts.

**Ethical Use Only:** Only use against systems you own or have explicit permission to test.

## Installation

```bash
git clone https://github.com/Ranks123/Python-Brute-force
cd Python-Brute-force
pip install -r requirements.txt
```
Usage
```bash
python brute_force.py -u "http://target.com/login" -w wordlist.txt -U admin
```
Features

Configurable delay between attempts

Proxy support (for Burp Suite)

Custom request headers

Requirements

Python 3.6+

requests

Responsible Disclosure
Do not use this against any system without authorisation.
