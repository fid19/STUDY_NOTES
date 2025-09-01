https://github.com/ventoy -> An open source tool to create bootable USB drive 

**Antivirus & Antimalware** 

```bash
sudo apt update
sudo apt install -y clamav clamav-daemon

# Updating the antivirus database
sudo systemctl stop clamav-freshclam
sudo freshclam
sudo systemctl start clamav-freshclam

# Performing a scan
clamscan -r -i /
clamscan -r -i --remove=yes /
```


**Telemetry**

```bash
sudo apt purge -y apport apport-symptoms ubuntu-report whoopsie
sudo apt autoremove -y
```


**System Cleaner** -> BleachBit

**Password Manager**

```bash
sudo add-apt-repository ppa:phoerious/keepassxc
sudo apt update && sudo apt install keepassxc
```

Linux VM installation
```bash
wget -O- https://www.virtualbox.org/download/oracle_vbox_2016.asc |
sudo gpg --dearmor --yes --output /usr/share/keyrings/oracle-
virtualbox-2016.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/oracle-virtualbox-
2016.gpg] http://download.virtualbox.org/virtualbox/debian
$(lsb_release -cs) contrib" | sudo tee
/etc/apt/sources.list.d/virtualbox.list
sudo apt update
sudo apt install virtualbox-7.0
sudo apt upgrade
```


VirtualBox VM Size & Shrinking
```bash
VBoxManage modifymedium disk Windows11.vdi --compact
```

![[Pasted image 20250704023240.png]]

![[Pasted image 20250704023204.png]]

