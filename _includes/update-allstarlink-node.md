after change callsign on allsarlink node, this error when run alltune SQLite3 Class not found. Try running update script, update your OS and php-sqlite3 package, and check that pdo_sqlite and sqlite3 extensions are enabled (uncommented) in php.ini.
13 December 2026
To fix the SQLite3 Class not found error in AllTune (AllScan) on your AllStarLink node, you need to install and enable the PHP SQLite3 module, then restart your web server.
Changing your callsign likely triggered a configuration refresh or update script that now relies on SQLite3, or your PHP installation was updated without the SQLite extension enabled.

1. For AllStarLink 3 (ASL3 / Debian)

If you are running ASL3 on Debian 12 (Bookworm), connect to your node via SSH and run these commands:
• Install the PHP SQLite3 package.bash
sudo apt update
sudo apt install php-sqlite3 -y
Use code with caution.
• Enable the PHP modules.bash
sudo phpenmod sqlite3 pdo_sqlite
Use code with caution.
• Restart the web server. (ASL3 typically uses Apache2 or Lighttpd; run whichever applies to your setup):bash
sudo systemctl restart apache2
# OR if using lighttpd:
sudo systemctl restart lighttpd
Use code with caution.

2. For HamVoIP / Arch Linux (Older Nodes)

If your node runs on HamVoIP (Arch Linux), apt is not used. Follow these steps instead:
• Update your system and ensure PHP SQLite is installed.bash
pacman -Syu php-sqlite
Use code with caution.
• Uncomment the extensions in php.ini. Open /etc/php/php.ini using nano:bash
nano /etc/php/php.ini
Use code with caution.
• Enable the lines. Find ;extension=pdo_sqlite and ;extension=sqlite3 (use Ctrl + W in nano to search), and remove the leading semicolons (;) so they look like this:ini
extension=pdo_sqlite
extension=sqlite3
Use code with caution.
• Save and restart the web server. Press Ctrl + O, Enter, then Ctrl + X to exit nano, and restart your web server (usually httpd on HamVoIP):bash
systemctl restart httpd
Use code with caution.

3. Verify the Fix

Run this command in your SSH terminal to confirm PHP now recognizes the SQLite3 module:
bash
php -m | grep -i sqlite
Use code with caution.
If it outputs pdo_sqlite and sqlite3, refresh your AllTune web page and the error will be resolved.
If you still see the error, tell me:
• Which AllStarLink version you are running (ASL3, ASL 2.0, or HamVoIP)
• The output of php -v and php -m
I can give you the exact file paths and commands for your specific build.
Allstarlink running HamVoip allstar version asterisk 1.4.23-pre. hamvoip-v1.7.1-04

[root@asl608110 asterisk]# php -m | grep -i sqlite
[root@asl608110 asterisk]# php -v
PHP 7.4.34-dev (cli) (built: Nov 1 2026 14:51:04) ( NTS )
Copyright (c) The PHP Group
Zend Engine v3.4.0, Copyright (c) Zend Technologies
 with the ionCube PHP Loader v15.5.1, Copyright (c) 2002-2026, by ionCube Ltd.
[root@asl608110 asterisk]# php -m
[PHP Modules]
Core
ctype
curl
date
dom
fileinfo
filter
gd
hash
igbinary
ionCube Loader
json
libxml
mbstring
mysqlnd
openssl
pcntl
pcre
PDO
Phar
posix
readline
Reflection
session
SimpleXML
sodium
SPL
standard
sysvmsg
tokenizer
xml
xmlreader
xmlwriter
zip
zlib

[Zend Modules]
the ionCube PHP Loader
13 December 2026
Your php -m output confirms that neither sqlite3 nor pdo_sqlite is loaded in PHP 7.4 on your HamVoIP node. Because HamVoIP uses Arch Linux (pacman), you must install the php-sqlite package and uncomment both extensions in /etc/php/php.ini.
Run these exact commands in your SSH terminal as root:

1. Install the PHP SQLite Package

Update your package database and install php-sqlite:
bash
pacman -Sy php-sqlite
Use code with caution.
(If pacman -Sy gives a signature or dependency error due to the age of your HamVoIP build, run pacman -Syu php-sqlite instead, though be aware a full system update on HamVoIP may take a few minutes.)

2. Enable Both Extensions in php.ini

Open your PHP configuration file in nano:
bash
nano /etc/php/php.ini
Use code with caution.
1. Press Ctrl + W, type sqlite, and press Enter to jump directly to the SQLite section.
2. Locate these two lines and delete the semicolon (;) in front of both:ini
extension=pdo_sqlite
extension=sqlite3
Use code with caution.
3. Save and exit nano by pressing Ctrl + O, then Enter, then Ctrl + X.

3. Restart the Web Server and Verify

Restart Apache (httpd) so PHP reloads the updated configuration:
bash
systemctl restart httpd
Use code with caution.
Verify that both modules now appear:
bash
php -m | grep -i sqlite
Use code with caution.
Once pdo_sqlite and sqlite3 appear in the output, refresh AllTune in your browser.
If pacman throws an error or the modules still don't show up after editing php.ini, share:
• The exact terminal output from the pacman command
• The result of running php --ini
I can help you troubleshoot the package repository or locate the active configuration file.
• 
YouTube·Ham Radio Crusader
AllScan for AllStar HamVoip Version / Part 1
For HamVoip users, it may be necessary to uncomment two specific lines in the php.ini file located in the `/etc/php/` directory.
7m
• 
cPanel
Why is sqlite3 and pdo_sqlite missing from ea-php74? – cPanel
Answer. Sqlite3 and pdo_sqlite are not available in this version of PHP on Centos 6 and CloudLinux 6 servers. The reason is PHP 7.
[root@asl608110 asterisk]# pacman -Sy php-sqlite
:: Synchronizing package databases...
 hamvoip-RPi4B14 is up to date
 core is up to date
 extra is up to date
 community is up to date
 alarm is up to date
 aur is up to date
 hamvoip is up to date
warning: php-sqlite-7.4.34-1 is up to date -- reinstalling
resolving dependencies...
looking for conflicting packages...

Packages (1) php-sqlite-7.4.34-1


:: Proceed with installation? [Y/n] N
[root@asl608110 asterisk]#
13 December 2026
php-sqlite-7.4.34-1 is already installed on your system. You only need to uncomment the extensions in /etc/php/php.ini and restart httpd to fix the error.
Run these exact steps in your SSH terminal:

1. Uncomment SQLite in php.ini

You can open /etc/php/php.ini in nano (or run the automated command below):
Option A: Edit manually with nano
bash
nano /etc/php/php.ini
Use code with caution.
1. Press Ctrl + W, type sqlite, and press Enter.
2. Remove the leading semicolon (;) from both lines so they look exactly like this:ini
extension=pdo_sqlite
extension=sqlite3
Use code with caution.
3. Press Ctrl + O, Enter to save, then Ctrl + X to exit.
Option B: Enable automatically in one command
bash
sed -i 's/^;extension=pdo_sqlite/extension=pdo_sqlite/' /etc/php/php.ini
sed -i 's/^;extension=sqlite3/extension=sqlite3/' /etc/php/php.ini
Use code with caution.

2. Restart httpd and Verify

Reload the web server so PHP reads the updated configuration:
bash
systemctl restart httpd
Use code with caution.
Confirm both modules are now active:
bash
php -m | grep -i sqlite
Use code with caution.
Once pdo_sqlite and sqlite3 appear in your terminal, refresh your AllTune web page.
If the extensions still do not show up in php -m after editing /etc/php/php.ini, share the output of php --ini so we can check if PHP is loading a different configuration file path.
;extension=pdo_pgsql.so
extension=pdo_sqlite.so
;extension=pgsql.so
;extension=pspell.so
;extension=shmop.so
;extension=snmp.so
;extension=soap.so
;extension=sockets.so
extension=sqlite3.so
13 December 2026
They are already uncommented in that file, which means PHP is either reading a different php.ini file or failing to load the .so files due to a path/extension format issue in PHP 7.4.
In PHP 7.2+, extensions in php.ini typically drop the .so suffix (e.g., extension=sqlite3 instead of extension=sqlite3.so), or PHP may be loading a different .ini file altogether.
Run these two diagnostic commands in your SSH terminal to see exactly what PHP is reading and why it's skipping them:
bash
php --ini
php -d display_errors=1 -m | grep -i sqlite

Use code with caution.
Share the exact terminal output of those two commands so we can see which php.ini path is active and whether PHP is throwing a startup warning for sqlite3.so.
[root@asl608110 asterisk]# php --ini
Configuration File (php.ini) Path: /etc/php7.4
Loaded Configuration File: /etc/php7.4/php.ini
Scan for additional .ini files in: /etc/php7.4/conf.d
Additional .ini files parsed: /etc/php7.4/conf.d/igbinary.ini,
/etc/php7.4/conf.d/ioncube.ini,
/etc/php7.4/conf.d/sodium.ini

[root@asl608110 asterisk]# php -d display_errors=1 -m | grep -i sqlite
[root@asl608110 asterisk]#
13 December 2026
Your active PHP configuration file is /etc/php7.4/php.ini, not /etc/php/php.ini. That is why your changes in the other file had no effect.
Run these exact commands in your SSH terminal to enable SQLite in /etc/php7.4/php.ini and restart your web server:

1. Enable SQLite in /etc/php7.4/php.ini

Run these two commands to uncomment both extensions in the active PHP 7.4 configuration file:
bash
sed -i 's/^;extension=pdo_sqlite/extension=pdo_sqlite/' /etc/php7.4/php.ini
sed -i 's/^;extension=sqlite3/extension=sqlite3/' /etc/php7.4/php.ini
Use code with caution.
(Note: If your php7.4/php.ini wasn't already configured with them commented out, you can simply append them directly to /etc/php7.4/conf.d/ instead:)
bash
echo -e "extension=pdo_sqlite\nextension=sqlite3" > /etc/php7.4/conf.d/sqlite.ini
Use code with caution.

2. Restart httpd and Verify

Restart your web server so PHP reloads the active configuration:
bash
systemctl restart httpd
Use code with caution.
Confirm both modules are now loaded:
bash
php -m | grep -i sqlite
Use code with caution.
Once pdo_sqlite and sqlite3 show up in the terminal, refresh AllTune in your browser and the error will be gone.
If php -m still shows nothing or throws a startup warning after adding /etc/php7.4/conf.d/sqlite.ini, share the output of php -v so we can check if the .so files are stored in a different extensions directory.
[root@asl608110 asterisk]# php -m | grep -i sqlite
PHP Warning: Module 'pdo_sqlite' already loaded in Unknown on line 0
PHP Warning: Module 'sqlite3' already loaded in Unknown on line 0
pdo_sqlite
sqlite3
[root@asl608110 asterisk]#
13 December 2026
Both pdo_sqlite and sqlite3 are now loaded, and the duplicate warning occurred because both the sed command (which uncommented them in /etc/php7.4/php.ini) and the echo command (which created /etc/php7.4/conf.d/sqlite.ini) succeeded.
Remove the extra file so PHP loads them cleanly without warnings, then restart httpd:
bash
rm /etc/php7.4/conf.d/sqlite.ini
systemctl restart httpd
Use code with caution.

Verify Clean Output

Run the check one more time:
bash
php -m | grep -i sqlite
Use code with caution.
It should now output only pdo_sqlite and sqlite3 with no warnings. Refresh your AllTune web page—the error will be completely resolved.
Once you refresh AllTune, let me know if AllTune loads properly or if any other web interface errors appear after your callsign change.
rm /etc/php7.4/conf.d/sqlite.ini
the page now works. however I cannot login to allscan and the callsign still shows the old callsign
13 December 2026
These two issues are related to how AllScan stores its user accounts and node metadata separately from Asterisk/HamVoIP in its own SQLite database (/etc/allscan/allscan.db or /srv/http/allscan/).

1. Why AllScan Still Shows Your Old Callsign

AllScan caches node information (including your callsign) inside its local SQLite database and fetches updates from the AllStarLink/HamVoIP node directory (astdb.txt). Changing your callsign in HamVoIP (rpt.conf / iax.conf) does not automatically overwrite AllScan's database.
• Update the local AllStar node database (astdb.txt). Run this command via SSH to pull the latest callsign records from AllStarLink:bash
/usr/local/sbin/astdb.php
Use code with caution.
(Note: If you just changed your callsign on AllStarLink.org, it can take up to 24 hours for the global astdb list to update with your new callsign.)
• Check AllScan's internal settings. Once logged in, click Cfgs (or Settings) at the top of AllScan to update your displayed Node Title / Callsign manually if it is hardcoded there.

2. How to Fix the AllScan Login Issue

When you log into AllScan, your username is usually your old callsign (or admin), paired with the password you created during the initial AllScan setup. If you tried logging in with your new callsign, AllScan will reject it because the user record in its SQLite database still uses the old callsign.
Option A: Log in with your old callsign
• Try logging into AllScan using your previous callsign as the username and your existing AllScan password. Once inside, go to Users to update your username to your new callsign.
Option B: Reset AllScan's database / admin account via SSH
If you still cannot log in, you can inspect or reset the AllScan database directly from your SSH terminal:
1. Check where AllScan's database is stored:bash
ls -la /etc/allscan /srv/http/allscan
Use code with caution.
2. Fix permissions or update AllScan: Running the official AllScan update script validates permissions and repairs database access without wiping your favorites:bash
cd ~
rm -f AllScanInstallUpdate.php
wget 'https://raw.githubusercontent.com/davidgsd/AllScan/main/AllScanInstallUpdate.php'
chmod 755 AllScanInstallUpdate.php
./AllScanInstallUpdate.php
Use code with caution.
(After running this, refresh AllScan in your browser.)
3. Last Resort (Recreate Admin Account): If the database password is completely lost, renaming the .db file in /etc/allscan/ (e.g., mv /etc/allscan/allscan.db /etc/allscan/allscan.db.bak) will force AllScan to recreate a fresh database and prompt you to create a new Admin login with your new callsign when you reload the web page. (Note: This resets your saved AllScan favorites list.)
If logging in with your old callsign doesn't work or the update script fails, share:
• The exact login error message shown on the AllScan screen
• The output of ls -la /etc/allscan
I can help you inspect the exact user table or permissions directly.
+2
• 
Facebook·Pi-Star Support Group
Why does old callsign still show after update? - Facebook
after updating a … network databases require time to synchronize, often taking overnight, at least twenty-four hours, or several d...
• 
GitHub
davidgsd/AllScan: AllStar Favorites Management & Scanning ...
AllScan follows the latest web development standards, SQL, HTML, and CSS … simple to install, configure, and update. After install...
• 
YouTube·Ham Radio Crusader
AllScan on ASL 3 - Guide for AllStarLink Ver 3
On the initial configuration screen, enter your name, email, password, location, node number, and designate yourself as the super ...
1m
Show all
help me to enable dvswitch on allstarlink hamvoip to connect to DMR
13 December 2026
To connect your HamVoIP AllStarLink node to DMR, install DVSwitch Server on your Pi, run its setup wizard, and link it to a private AllStar node (typically 1999) via the USRP channel driver.
Before starting, make sure you have a valid RadioID.net DMR ID and a Hotspot Security Password set up in your DMR network's Selfcare portal (such as BrandMeister or TGIF). (Tip: Back up your SD card first if possible.)

1. Install DVSwitch Server

Connect to your HamVoIP node via SSH and drop to the Bash shell (Option 9 on the HamVoIP menu). Run the official HamVoIP installer script:
bash
cd ~
bash <(curl -s http://dvswitch.org/hamvoip)
Use code with caution.
Follow the prompts to complete the installation, then reboot your node:
bash
reboot
Use code with caution.

2. Configure DVSwitch for DMR

After rebooting, SSH back in, open the Bash shell, and launch the DVSwitch configuration menu:
bash
cd /usr/local/dvs/
./dvs
Use code with caution.
Select Initial Configuration and enter your details:
• Callsign & DMR ID. Enter your callsign in uppercase and your 7-digit DMR ID, followed by a 2-digit SSID suffix (e.g., 11–99) so it doesn't conflict with other hotspots.
• USRP Ports. Leave the TX/RX ports at their default values (32001 / 34001).
• DMR Network & Password. Select your closest BrandMeister master server (for Malaysia/Asia, choose the Singapore or nearest regional master) and enter your BrandMeister Hotspot Security Password. (If using TGIF instead, finish initial setup first, then go to Advanced Configuration -> Additional DMR Networks -> TGIF.)
• Vocoder. Select "No Hardware Vocoder - Use Software Vocoder" unless you have a physical ThumbDV USB stick plugged into the Pi.

3. Link Private Node 1999 in Asterisk (rpt.conf)

DVSwitch bridges audio into AllStar using a private node (1999 by default on HamVoIP). Open /etc/asterisk/rpt.conf to verify that 1999 uses the USRP driver:
bash
nano /etc/asterisk/rpt.conf
Use code with caution.
Scroll down to the [1999] stanza (create or update it if needed) and ensure rxchannel is set to USRP:
ini
[1999]
rxchannel = USRP/127.0.0.1:34001:32001
duplex = 0
hangtime = 0
althangtime = 0
totime = 180000
idrecording = |ie
inxlat = #456,#457,0123456789ABCD
outxlat = #456,#457,0123456789ABCD
Use code with caution.
Also check the [nodes] section near the bottom of rpt.conf to ensure 1999 is defined locally:
ini
1999 = radio@127.0.0.1/1999,NONE
Use code with caution.
Save (Ctrl + O, Enter) and exit (Ctrl + X), then restart Asterisk:
bash
astres.sh
Use code with caution.

4. Tune Audio Levels (Recommended)

Default USRP audio levels can sound overdriven or quiet when bridging analog AllStar to digital DMR. You can refine them in /opt/Analog_Bridge/Analog_Bridge.ini under the [USRP] stanza:
bash
nano /opt/Analog_Bridge/Analog_Bridge.ini
Use code with caution.
Adjust these values in [USRP]:
ini
usrpAudio = AUDIO_USE_GAIN
usrpGain = 3.00
;usrpAGC = -20,10,100
tlvAudio = AUDIO_USE_GAIN
tlvGain = 0.35
Use code with caution.
Restart the DVSwitch services to apply the audio changes:
bash
systemctl restart analog_bridge mmdvm_bridge md380-emu
Use code with caution.

5. Connect and Change Talkgroups

• Link your node to DMR. In Supermon, AllScan, or via DTMF on your radio (*31999), connect your primary AllStar node to private node 1999.
• Manage Talkgroups. Open the DVSwitch web dashboard at http://<your-node-ip>/dvswitch to select talkgroups, monitor DMR traffic, and disconnect. You can also switch talkgroups via SSH:bash
/opt/MMDVM_Bridge/dvswitch.sh tune 502   # Example: Malaysia TG 502
Use code with caution.
(Note: After installing DVSwitch, check /etc/asterisk/manager.conf and /srv/http/supermon/allmon.ini if Supermon stops connecting, as the installer occasionally modifies the manager password.)
If you'd like help with the next steps, let me know:
• Which DMR network you want to use (BrandMeister, TGIF, or DMR+)
• Whether you already have a DMR ID and Hotspot Security Password
I can walk you through the exact server settings or help set up DTMF macros to change DMR talkgroups directly from your radio.
