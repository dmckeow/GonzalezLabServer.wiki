Here are guidelines for managing the server

# Management
## Webmin access
- Is [here](https://161.111.135.76:10000) (https://161.111.135.76:10000)
  - Access with the administrator username and password provided by ILUNION.

### Webmin tips
- **System -> Running Processes** shows resoures usage of all ongoing processes

# Account management
## Creating new user

With the following we can create a new user, just replace `NewUser` with the username (first letter of first name followed by full surname is a good convention):  

```{bash}
NewUser="dmckeown"
HomeDir="/hddraid5/home/${NewUser}"
ScratchDir="/ssdraid0/${NewUser}"

# Setup user and home dir, make scratch directory and set permissions
sudo adduser --home "$HomeDir" "$NewUser" # Just enter any password it will be changed later

sudo setfacl -m u::rwx,g::r-x,o::--- "$HomeDir"
sudo setfacl -d -m u::rwx,g::r-x,o::--- "$HomeDir"
sudo mkdir "$ScratchDir"
sudo chown "${NewUser}:${NewUser}" "$ScratchDir"
sudo setfacl -m u::rwx,g::r-x,o::--- "$ScratchDir"
sudo setfacl -d -m u::rwx,g::r-x,o::--- "$ScratchDir"

# Check the permissions
getfacl $HomeDir
getfacl $ScratchDir

# Assign a temporary password
TempPass=$(tr -dc 'A-Za-z0-9' </dev/urandom | head -c8)
echo "${NewUser}:${TempPass}" | sudo chpasswd

# Send this password to the user
echo "Temporary password for ${NewUser}: $TempPass"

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