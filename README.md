# packages to install
Create a default raspberry pi and install some extra packages.
Flash een SD kaart
in de boot partitie zet de volgende files
- een lege file met de naam 'ssh'
- een file met de naam 'userconf' en de inhoud
```
pi:$6$c70VpvPsVNCG0YR5$l5vWWLsLko9Kj65gcQ8qvMkuOoRkEagI90qi3F/Y7rm8eNYZHW8CY6BOIKwMH7a3YYzZYL90zf304cAHLFaZE0
```
Start nu de pi aan een lan kabel
ssh pi@raspberrypi.local
pw: raspberry

Installeer nu de extra software 
```
sudo apt-get install -y gcc-arm-linux-gnueabi

```
