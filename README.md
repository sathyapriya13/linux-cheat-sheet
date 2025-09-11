# File & Directory Management
pwd
ls
ls -l
ls -a
cd /path/to/dir
cd ..
cd ~
mkdir newdir
mkdir -p dir/subdir
rmdir emptydir
rm file.txt
rm -r folder
rm -rf folder
cp file1 file2
cp -r dir1 dir2
mv file1 file2
touch file.txt

# Viewing & Editing Files
cat file.txt
more file.txt
less file.txt
head file.txt
tail file.txt
tail -f logfile
nl file.txt
wc -l file.txt
wc -w file.txt
wc -c file.txt
nano file.txt
vim file.txt

# Search
find / -name filename
find . -type f -name "*.txt"
grep "word" file.txt
grep -r "word" .
grep -i "word" file.txt

# System Information
date
cal
uptime
whoami
who
w
uname -a
hostname
hostname -I
df -h
du -sh folder
lsblk
free -h

# Process Management
ps aux
top
htop
kill PID
kill -9 PID
pkill processname

# Permissions & Users
chmod 755 file.sh
chmod +x file.sh
chown user:group file
adduser newuser
passwd newuser
deluser user
usermod -aG sudo user
groups
id

# Networking
ifconfig
ip a
ip r
ping google.com
traceroute google.com
netstat -tulnp
ss -tulnp
curl http://example.com
wget http://example.com/file
scp file user@host:/path
scp user@host:/file .
rsync -avz dir user@host:/path
ssh user@host

# Package Management
apt update
apt upgrade
apt install pkgname
apt remove pkgname
apt search pkgname
dpkg -i package.deb
yum install pkgname
dnf install pkgname
snap install pkgname

# Compression & Archives
tar -cvf archive.tar dir
tar -xvf archive.tar
tar -czvf archive.tar.gz dir
tar -xzvf archive.tar.gz
zip -r archive.zip dir
unzip archive.zip

# Scheduling & Jobs
crontab -e
crontab -l
at 5pm

# Shutdown & Reboot
shutdown now
shutdown -r now
reboot

# Terminal Management
history
clear
reset

