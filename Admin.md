Here are guidelines for managing the server

# Management
## Webmin access
- Is [here](https://161.111.135.76:10000) (https://161.111.135.76:10000)
  - Access with the administrator username and password provided by ILUNION.

### Webmin tips
- **System -> Running Processes** shows resoures usage of all ongoing processes

# Account management
## Creating new user

With the following we can create a new user, just replace `User` with the username (first letter of first name followed by full surname is a good convention):  

```{bash}
User="dmckeown"
HomeDir="/hddraid5/home/${User}"
ScratchDir="/ssdraid0/${User}"

# Setup user and home dir, make scratch directory and set permissions
sudo adduser --home "$HomeDir" "$User" # Just enter any password it will be changed later

sudo setfacl -m u::rwx,g::r-x,o::--- "$HomeDir"
sudo setfacl -d -m u::rwx,g::r-x,o::--- "$HomeDir"
sudo mkdir "$ScratchDir"
sudo chown "${User}:${User}" "$ScratchDir"
sudo setfacl -m u::rwx,g::r-x,o::--- "$ScratchDir"
sudo setfacl -d -m u::rwx,g::r-x,o::--- "$ScratchDir"

# Check the permissions
getfacl $HomeDir
getfacl $ScratchDir

# Assign a temporary password
TempPass=$(tr -dc 'A-Za-z0-9' </dev/urandom | head -c8)
echo "${User}:${TempPass}" | sudo chpasswd

# Send this password to the user
echo "Temporary password for ${User}: $TempPass"

```
- This user setup achieves the following:
  - Users do not have write permissions in the root
  - Root begins everywhere outside of the user directories
  - Users do not have read,write,execute for each other's home OR scratch directories

- Send the temporary password to the new user - they can change it themselves with `passwd`
- `acl` is simpler to use than classic linux commands for setting permissions
  - The `-d` (default) parameter for acl is essential as it means that when the user creates a file or folder, it will inherit the same permissions as the parent folder (their home)

- Checking permissions with `acl` with `getfacl <directory>`:

```{bash}
# Here we can see that root begins everywhere
getfacl /
getfacl: Removing leading '/' from absolute path names
# file: .
# owner: root
# group: root
user::rwx
group::r-x
other::r-x

# But a users home directory belongs to them
# Note that because user directory was setup with `-d` it has defaults

getfacl ../hddraid5/home/dmckeown/
# file: ../hddraid5/home/dmckeown/
# owner: dmckeown
# group: dmckeown
user::rwx
group::r-x
other::---
default:user::rwx
default:group::r-x
default:other::---
```

- Now set the storage quotas [user storage quotas](#storage-quotas)

```{bash}
# Set it - main storage
sudo setquota -u ${User} 4T 8T 0 0 /hddraid5

# Check it
sudo repquota -s /hddraid5

# Set it - scratch storage
sudo setquota -u ${User} 1T 3T 0 0 /ssdraid0

# Check it
sudo repquota -s /ssdraid0

```
### Login as another user
- As superuser you can login to another account: `sudo -u <username> -i`

## Storage quotas
- How they were setup:

```{bash}
administrador@slurm:~$ sudo quotaon -p /hddraid5
[sudo] password for administrador:
group quota on /hddraid5 (/dev/sdb1) is off
user quota on /hddraid5 (/dev/sdb1) is on
project quota on /hddraid5 (/dev/sdb1) is off
administrador@slurm:~$ 
```

You can see sdb1 for users has quota activated, but that's maximun 4TB. We have to convert vsf0 to vsf1

There is no problem with data loss passing for 0 to 1, but it's very important no process is being generating I/O in hddraid5 (sdb1) in the moment of the change.  We have to unmount the raid and regenerate quotas. This is the procedure:

This procedure converts the /hddraid5 quotas on /dev/sdb1 from the old 32-bit format to 64-bit (vfsv1), which removes the 4 TB quota ceiling.  

**Step-by-step guide to enable 64-bit (vfsv1) quotas on /hddraid5**.  

1. Edit and check /etc/fstab

Open the file:

`sudo nano /etc/fstab`

Make sure the line for /hddraid5 includes the quota options:

/dev/sdb1   /hddraid5   ext4   defaults,usrquota,grpquota,prjquota   0 0

Save and remount the filesystem:

`sudo mount -o remount /hddraid5`

This ensures user, group and project quotas are enabled.

2.  Temporarily disable current quotas

`sudo quotaoff -vug /hddraid5`

This turns off existing quotas so we can safely rebuild the quota databases.

3.  Regenerate quota databases in 64-bit format (vfsv1)

`sudo quotacheck -cugm -F vfsv1 /hddraid5`

Parameters explained:

-c → create new quota databases
-u and -g → process users and groups
-m → don’t remount as read-only
-F vfsv1 → crucial: creates the modern 64-bit format

This may take some time, since it scans every inode in the filesystem (on a 60 TB RAID it can take several minutes).

4. Reactivate quotas

`sudo quotaon -vug /hddraid5`

5. Verify the result

Run:

`sudo quotaon -p /hddraid5`

You should now see something like:

group quota on /hddraid5 (/dev/sdb1) is on, format vfsv1
user quota on /hddraid5 (/dev/sdb1) is on, format vfsv1
project quota on /hddraid5 (/dev/sdb1) is on, format vfsv1

This confirms that the kernel is using the 64-bit quota format.

6. Test a large quota

```{bash}
sudo setquota -u administrador 9T 10T 0 0 /hddraid5
sudo repquota -s /hddraid5
```

# SLURM management

## Restart the SLURM scheduler
- Often go to fix if the SLURM scheduler goes down, **DO THIS ONLY WITH NO ACTIVE JOBS OR LOGINS**:
```{bash}
sudo systemctl restart slurmctld slurmd
```

# Fixing other problems

## A drive is unmounted
1. Check if it is mounted
`sudo fdisk -l /dev/sdb`

2. Remount it
`sudo mount /dev/sdb1 /hddraid5`

