# linux-permissions-portfolio
## Evidence of Linux file and directory permission management (ls, chmod, hidden files, directories)

### Project Description: 
In this project, I examined and managed file permissions on a Linux system for a research team. Using Linux commands such as ls -ls and chmod, I reviewed current permissions, interpreted the permission strings, and ensured that files and directories were secured according to organizational policy. I updated permissions to remove unauthorized access, secured a hidden achived file, and restricted access to sensitive directories. This to demostrates my ability to maintain system security and enforce proper authorizations por users.

## Check File and Directory Details

**Command used:**

bash
ls -la /home/researcher2/projects

Explanation:
The ls -la command list all files and directories, including hidden files (those starting with a dot). It shows the 10-character permission string: the owner, group, file size, and modification date. This allows reviewing whish users have read, write or execute permissions and identifying any unauthorized access.
Example output:
drwxr-xr-x  2 researcher2 researcher2 4096 Aug 25 12:00 current
-rw-rw-r--  1 researcher2 researcher2   45 Aug 25 12:00 notes.txt
-rw-r--r--  1 researcher2 researcher2   12 Aug 25 12:00 .project_x.txt
drwx------  2 researcher2 researcher2 4096 Aug 25 12:00 drafts
Notes:
The first character indicates the type of file (d = directory, - = regular file).
The next nine characters show the permissions for user, group, and others.
Hidden files start with a . (like .project_x.txt) and should also be checked for correct permissions.

Describe the Permissions Strings

Example permission string: -rw-rw-r--
Explanation:
First character (-)
Indicates the type of file.
- = regular file, d = directory, l = symbolic link, etc.
Next three characters (rw-)
Permissions for the user (owner).

r = read, w = write, x = execute.
rw- = user can read and write, but not execute.
Next three characters (rw-)
Permissions for the group.
rw- = group can read and write, but not execute.
Last three characters (r--)
Permissions for others.
r-- = others can only read, no write, no execute.

Change File Permissions on a Hidden File

File: .project_x.txt
Policy requirement:
Hidden file (starts with .)
User and group: read only
Others: no access

chmod u=r,g=r,o= .project_x.txt

Explanation:

u=r → set user (owner) permissions to read only
g=r → set group permissions to read only
o= → set others permissions to none (no read/write/execute)

Check the result
ls -l .project_x.txt

Example output: -r--r----- 1 researcher2 researcher2 12 Aug 25 12:00 .project_x.txt

Change Directory Permissions

Directory: drafts
Policy requirement:
Only the owner (researcher2) can access the directory and its contents.
Group and others should have no access.

Command using symbolic notation: chmod u=rwx,g=,o= drafts

Explanation:

u=rwx → owner can read, write, and enter the directory
g= → group has no permissions
o= → others have no permissions

Check the result: ls -ld drafts

Example output: drwx------ 2 researcher2 researcher2 4096 Aug 25 12:00 drafts

