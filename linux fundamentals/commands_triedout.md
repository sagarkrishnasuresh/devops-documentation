whoami 

uname -a

uname -r

cat /etc/os-release

nautilus .

df -Th {disk free, -Th means T: type, h : human readable}

lsblk {list block devices}
lsblk -e7 {to list the same block devices excluding all the devices with id 7, which are all the ubuntu snap apps shown as loop}

top
htop 
ps aux
free -h 
id
sudo dmesg | grep memory
sudo dmesg -T | grep -i memory
[ -d /sys/firmware/efi ]&&echo efi || echo bios
sudo shutdown -h now


echo $?
$? is a special shell variable containing the exit status of the most recently executed command.