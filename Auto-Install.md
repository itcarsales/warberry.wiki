#### Note for SSH

In newer versions of Raspbian Jesse:
SSH access has been disabled by default.  If you are running a headless install, you can add any file named 'ssh' to the root of the SD card to temporarily enable it.  That allows you to access raspi-config via SSH after the initial boot. I prefer to use "ssh.txt".

#### Raspberry Pi Config

From a fresh install of Raspbian Jesse-Lite:

```sudo raspi-config```

Use this menu to enable SSH, change Hostname and Password, and then reconnect with ssh using the new password after the pi reboots.

#### Auto installation of WarBerry

```sudo apt-get -y install git```

```sudo git clone https://github.com/itcarsales/warberry.git```

```cd /home/pi/warberry```

```sudo bash warInstall.sh```

Follow the prompts to select options as the installer progresses.

#### Start Script
This allows you to start warberry.py in one of two modes for quick demos or testing.  Edit the file to modify either instance to better suit your needs.

```cd /home/pi/WarBerry/```

```sudo bash startWar.sh```

#### Report Script
If you chose to enable Apache Reporting during the install, you can now use this script to copy completed report and start Apache for viewing.

```cd /home/pi/WarBerry/```

```sudo bash warReport.sh```
