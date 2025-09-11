
```
#file system navigation
pwd          # Show current directory
ls           # List files in current directory
ls -l        # List files with details
ls -a        # List all files including hidden
cd /path     # Change directory
cd ..        # Move up one directory

#file & directory permissions
chmod 755 file        # Change file permissions
chown user:group file # Change file owner and group

#package management
apt update        # Update package list
apt upgrade       # Upgrade installed packages
apt install pkg   # Install a package
dpkg -i package.deb # Install a .deb package

#networking commands
ifconfig        # Show network interfaces
ping host       # Ping a host to check connectivity
netstat -tulnp  # Show listening ports and connections
traceroute host # Trace route to a host
