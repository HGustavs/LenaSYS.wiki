A Bash script for setting ACL:s on a directory so that it can be read and written by the user running the web server. Script is for testing environments only, otherwise more restrictive and well thought out permissions should probably be used. Run script on directory containing LenaSYS directory to allow for easy updating of LenaSYS. Do not run on directory where www-data should not have write access such as your home.

### Problems
  * Does not check for insufficient permissions in subdirectories, 
  * Does not work well with chroot
  * Inflexible rule for preventing running on /home 
> 
```bash
#!/bin/bash

WEB_USER="www-data"
# Get absolute path
DIR=$(readlink -e $1)
CURRENT_USER=$(logname)
if [ -z "$DIR" ]
then
  echo "Argument missing or path does not exist, please supply a valid path"
  exit 1
fi

# Match directories not directly in /
if [[ ! $DIR =~ '/'[^/]+'/'[^/]+ ]]
then
  echo "Script not made to be run on directory in /"
  exit 2
fi

setfacl -m u:$WEB_USER:rwx $DIR 2> /dev/null
# Was command successful?
if [ $? -gt 0 ]
then
  echo "You have insuffucient permissions"
  exit 3
fi

# Set ACL to allow WEB_USER to read and modify files
find $DIR -type f -exec setfacl -m u:$WEB_USER:rw {} + ;
find $DIR -type d -exec setfacl -m u:$WEB_USER:rwx {} + ;
setfacl -dRm u:$WEB_USER:rwx $DIR
# Set ACL to allow current user as well (for files created by web_user)
find $DIR -type f -exec setfacl -m u:$CURRENT_USER:rw {} + ;
find $DIR -type d -exec setfacl -m u:$CURRENT_USER:rwx {} + ;
setfacl -dRm u:$CURRENT_USER:rwx $DIR
```