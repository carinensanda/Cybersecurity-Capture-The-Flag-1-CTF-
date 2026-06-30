### CTF Challenges

Linux Basics: User and File Management
File System Flags 📂
Webpage Flags 🕸️
Hidden Flags Challenge🕵️
Hash Cracking 🔓

# Task 1 : Linux Basics: User and File Management

This challenge allows me to demonstrate my proficiency with basic Linux command line operations. I performed a series of operations related to user and file management. 
This task is meant to simulate typical tasks that a cybersecurity professional might perform as part of system administration or while assessing system security.

**Task details:**

-I used the  ssh command to securely connect to another computer over the network and controlled the server from my linux terminal. 
SSH stands for Secure Shell and this secured version of protocol allows encrypted communication between my machine and the remote server.

Command run : ssh username@server_ip

- Username replaced to ctf (actual username provided for the remote machine) and the IP_ adress is in this case  10.81.169.40 (actual IP adress of the machine) as seen below.

 ssh ctf@10.81.145.190
 
 <img width="742" height="229" alt="image" src="https://github.com/user-attachments/assets/a85e2b01-0b66-47cb-a743-3a2a0d1104c6" />

 - After running this command, i got a warning message because it was the first time i got connected to the machine and it could be a machine pretending to be this box. 
 I was asked for the password of the remote machine which in this was ctf

- Create a new user and assign a Password

 -  To create the new user,  i used the sudo adduser command by running:
   
   Command run : sudo adduser username


Username replaced to monday 
Password added 
New values added by default (This was Optional)

<img width="727" height="433" alt="image" src="https://github.com/user-attachments/assets/3adb672e-f80c-4372-b117-144dd222e195" />

<img width="585" height="360" alt="image" src="https://github.com/user-attachments/assets/e27af618-667b-4627-aa72-3761e44023c7" />


- **Switch to the New User**

To switch to the new user i used the following command:

su - username

Username replaced to monday

Password : added

<img width="281" height="60" alt="image" src="https://github.com/user-attachments/assets/0922892b-d3ae-4782-8978-85907c2bd5e2" />

- Folder and file creation

To create a new directory, mkdir command was used:

mkdir directory_name

- After running this command i was denied the permission because i was in ctf home folder.

I ran the cd .. command to go back to cd monday directory and tried creating the new folder again. 

New directory created : myfolder

<img width="602" height="238" alt="image" src="https://github.com/user-attachments/assets/3b7ef789-3915-4188-aa92-e6ce7d8bcaad" />

Now i want to create a file in that directory and maybe add content to the file. To do so i first of all navigated to the directory by using following command:

cd directory_name

Command run: cd myfolder/

Replace directory_name with myfolder

- To create a file , the nano command  was first ran:
  nano helloworld.txt

Text typed : Stay healthy!!!! y y then Ctrl + X to save

  <img width="532" height="62" alt="image" src="https://github.com/user-attachments/assets/89102cad-c44d-4377-8f0a-c22b27c242a8" />

  <img width="532" height="62" alt="image" src="https://github.com/user-attachments/assets/15e8b727-2051-4673-917c-f58f8d1d6931" />

  To read the file i used  the cat helloworld.txt command.
  To navigate back as CTF user with the given password, below command was executed.

Command : su ctf
Password : ctf

<img width="437" height="118" alt="image" src="https://github.com/user-attachments/assets/e5c69e1b-a802-4c0d-98bb-bceccefaaac6" />

# Task 2: File System Flags 📂

In this challenge, you i navigated a complex file system environment to find hidden flags

I learned the ability to locate and retrieve hidden flags which strengthen my understanding and competence in navigating and manipulating the Linux file systems, an important skill in cybersecurity.

**Task details:**

- **Switch back to the Root user for the next challenges*
  
To switch back to the root user, i first of ran all below  3 commands
 
sudo su
su -
sudo -i

Then got an error message stating “Sorry, user ctf is not allowed to execute '/usr/bin/su' as root on Masterschool.”
<img width="747" height="244" alt="image" src="https://github.com/user-attachments/assets/86459ac0-6e15-4f91-845b-1ba9ea583278" />

I tried running the exit command couple of times to return to the root user which i later on verified it with the command whoami

<img width="588" height="180" alt="image" src="https://github.com/user-attachments/assets/1f094918-133a-4b49-954c-ce566f51ef7f" />

1. Using the find command to search the entire System for Flag Files 

As root user, i can search the entire system to find files with “flags” using the find command:

find / -type f -name "*flag*.txt" 2>/dev/null

- find: search for files
- / : search the entire system
- -type f: looking for just files not directory
- -name “*flag*.txt” : looking for files with “flag” names ending with .txt. The asterisks (**`*`**) are wildcards that match any sequence of characters, ensuring that any part of the file name before or after "flag" will be included.
- 2>/dev/null: hide permission errors
- Following files matches the criteria from the outout after running the command

/srv/ftp/flag.txt
/var/www/html/flag/flag/flag.txt
/var/www/html/flag/flag/flag2.txt
/var/backups/find_flag.txt

- <img width="649" height="96" alt="image" src="https://github.com/user-attachments/assets/585af43b-894f-4804-8acc-b847658abde9" />


- Reading the First Flag using the cat /srv/ftp/flag.txt command

The `cat` command displays the content of a file.

#  Reading the Web Server Flag

Command used : cat /var/www/html/flag/flag/flag.txt

### Explanation

The path indicates the flag was hidden in the **web server directory**.

Typical Apache web root:
/var/www/html

The nested directories suggest intentional obfuscation:
flag/flag/flag.txt
 
 <img width="534" height="40" alt="image" src="https://github.com/user-attachments/assets/cb909293-4fc1-4f23-8f77-585d5103aa8f" />

# Discovering a Base64 Encoded Flag

Command used: cat /var/www/html/flag/flag/flag2.txt

### Analysis

The string appears to be **Base64 encoded**.

Indicators:

- Ends with `==`
- Contains only Base64 characters

  <img width="579" height="37" alt="image" src="https://github.com/user-attachments/assets/c7604b04-8b4f-4510-924e-4239cff804e6" />

  <img width="1402" height="604" alt="image" src="https://github.com/user-attachments/assets/81ff6aaf-623e-4229-881c-c4dccb7a5d00" />

  
# Discovering Another Backup Flag

Command used : cat /var/backups/find_flag.txt

### Explanation

The `/var/backups` directory usually stores:

- configuration backups
- system backups
- administrative data

  <img width="555" height="40" alt="image" src="https://github.com/user-attachments/assets/2262a32e-10ef-49c7-83d9-d8909f0f6c19" />

# Task 3 Webpage Flags Challenge 🕸️

Command used : cd /var/www/html 
ls-la

Output:

drwxr-xr-x 3 root root 4096 flag
-rw-r--r-- 1 root root hide.html
-rw-r--r-- 1 root root index.html
-rw-r--r-- 1 root root index2.html
-rw-r--r-- 1 root root robots.txt
-rw-r--r-- 1 root root secret.txt

### Purpose

This step was performed to **enumerate web application files**.

Important discoveries:

robots.txt: Indicates Hints for hidden directories

secret.txt: Potential hidden message

hide.html: Possibly hidden webpage

index.html: Main website page

<img width="696" height="314" alt="image" src="https://github.com/user-attachments/assets/0fffdbd8-d06d-4d2f-b692-c4ce4efd08b4" />

#  Navigating the Flag Directory

Command used : cd flag
ls-la

Output:

drwxr-xr-x 2 root root flag

This indicates **another nested directory**, leading to the flag files.

This technique is used in CTF challenges to make discovery harder.

<img width="552" height="120" alt="image" src="https://github.com/user-attachments/assets/b2859a1d-64f2-4957-a074-1af45479c12f" />


# Task 4 Cracking the hashed passwords using installed  Hashid and John the ripper tools

Command used: apt install hashid

Error: E: Could not open lock file /var/lib/dpkg/lock-frontend - open (13: Permission denied)
E: Unable to acquire the dpkg frontend lock

<img width="846" height="133" alt="image" src="https://github.com/user-attachments/assets/2edec202-1088-42cc-89de-2bb7518b5dc6" />

### Why This Happened

The `apt` package manager requires **root privileges**.

Since the current user is: CTF the system denied the operation.

Correct Way (As a root user) is : sudo apt install hashid

However, in most CTF environments:

- `sudo` is disabled
- Users must escalate privileges first.

# Enumerating Home Directories

Command used : cd /home
ls

- Output:

admin
ctf
lg

### Explanation

This shows **three users on the system**.

User directories often contain:

- passwords
- SSH keys
- scripts
- hidden flags

# Investigating the CTF User Directory

Command used : cd /home/ctf
ls

Output:

flag
hash_to_crack

### Explanation

Two interesting directories were discovered:

| Directory | Possible Meaning |
| --- | --- |
| `flag` | Likely contains a flag |
| `hash_to_crack` | Suggests password cracking challenge |

# Navigating the Hash Cracking Directory

Command used: cd /home/ctf/hash_to_crack
pwd

Output:
/home/ctf/hash_to_crack

### Purpose

This confirms the current working directory.

`pwd` = **Print Working Directory**

# Investigating the FTP Directory

Command used: cd /srv/ftp
ls

Output: 

files.zip
flag.txt

### Explanation

This indicates:

- A **zip archive**
- A **flag file**

The earlier flag hinted: You should know the password for files.zip

Meaning the password might be found elsewhere in the system.

---

# Key Techniques Used in This Exercise

### System Enumeration

Searching the filesystem for interesting files.

### Web Directory Enumeration

Investigating `/var/www/html`.

### FTP Server Investigation

Checking `/srv/ftp`.

### Encoding Detection

Recognizing Base64 encoded flags.

### Privilege Restrictions

Understanding permission errors.

---

# Tools and Commands Used

| Command | Purpose |
| --- | --- |
| `find` | Search filesystem |
| `cat` | Display file content |
| `cd` | Change directory |
| `ls -la` | List files including hidden ones |
| `pwd` | Show current directory |
| `base64 -d` | Decode Base64 data |


#  Installing Required Tools

Before starting the challenge, required tools were installed.

### Install HashID

Command : apt install hashid

### Purpose

`hashid` is used to **identify the type of hash** so that the correct cracking method can be selected.

Output: 

Package installed successfully.

<img width="955" height="403" alt="image" src="https://github.com/user-attachments/assets/f3be8b84-a79e-48ab-ba96-284857233507" />

### Install John the Ripper

CVommand used: apt install john

### Purpose

`John the Ripper` is a **password cracking tool** used to recover plaintext passwords from hashes using techniques such as:

- dictionary attacks
- brute force attacks
- rule-based attacks

  <img width="946" height="561" alt="image" src="https://github.com/user-attachments/assets/6be450a1-b5e3-441a-b97b-6fd28f191e47" />

  # 2. Copying Files From the Target Machine

Files containing hashes were stored on the CTF server and needed to be transferred locally.

### First Attempt

```
scp-r ctf@10.81.169.40 /home/ctf/hash_to_crack
```

### Error

```
cp: cannot stat 'ctf@10.81.169.40': No such file or directory
```

### Why This Happened

The command syntax was incorrect.

`scp` requires specifying the **remote path after the colon**.

Correct format:

```
scp user@host:/remote/path /local/path
```

---

### Second Attempt

```
scp-r ctf@10.81.169.40: /home/ctf/hash_to_crack /root/hash
```

### Error

```
/root/hash: No such file or directory
```

### Cause

The destination directory did not exist.

---

### Fix

Create the directory first.

```
mkdir hash
```

---

### Correct Command

```
scp-r ctf@10.81.169.40:/home/ctf/hash_to_crack /root/hash
```

### Result

Files successfully copied:

```
hash1.txt
hash2.txt
hash3.txt
hash4.txt
hash5.txt
wordlist.txt
```

---
<img width="922" height="510" alt="image" src="https://github.com/user-attachments/assets/5b63fbc5-97f2-4136-8f81-4435174ae513" />


#  Navigating to the Hash Files

Move to the directory containing the hashes.

```
cd hash
cd hash_to_crack
```

Check contents:

```
ls
```

---

# Task 5 Identifying Hash Types

Command used: hashid hash1.txt


### Why This Was Done

Before cracking a hash, the **hashing algorithm must be identified** so the cracking tool knows which algorithm to use.

---

# Cracking Hash 1

### Hash Value

```
53e06b5830ae3f4d7ebbf0baab22a2d1
```

### Identified Type

Most likely **MD5**

Cracking Command : john--format=raw-md5--wordlist=wordlist.txt hash1.txt

### Explanation

| Parameter | Purpose |
| --- | --- |
| john | password cracking tool |
| --format=raw-md5 | specifies hash type |
| --wordlist | dictionary attack |
| hash1.txt | file containing the hash |

### Result

```
C0d3_0b5cur3r_Flag
```

---

<img width="954" height="724" alt="image" src="https://github.com/user-attachments/assets/d1e62b20-702e-4d95-9130-43e9bd812bdf" />


# Cracking Hash 2

### Identify Hash

```
hashid hash2.txt
```

### Result

Likely **SHA1**

---

### Incorrect Attempt

```
john--format=raw-md5--wordlist=wordlist.txt hash2.txt
```

### Error

```
No password hashes loaded
```

### Why

The hash was **not MD5**, so John could not process it.

---

### Correct Command

```
john--format=raw-sha1--wordlist=wordlist.txt hash2.txt
```

### Result

```
C0d3_5l4y3r_Flag
```

---

<img width="965" height="474" alt="image" src="https://github.com/user-attachments/assets/e9d3deaf-50a3-415a-b8a1-f7462148d322" />


# Cracking Hash 3

### Identify Hash

```
hashid hash3.txt
```

### Result

Likely **SHA512**

Command used: john--format=raw-sha512--wordlist=wordlist.txt hash3.txt


### Result

```
H4ck3r_Flag
```

---

<img width="953" height="473" alt="image" src="https://github.com/user-attachments/assets/521575a6-1b1b-4865-bcde-68638ebfe26e" />


# Cracking Hash 4

### Identify Hash

```
hashid hash4.txt
```

### Result

Likely **SHA256**

Command used: john--format=raw-sha256--wordlist=wordlist.txt hash4.txt

### Result

```
L0ck_Flag
```

---

<img width="933" height="488" alt="image" src="https://github.com/user-attachments/assets/b76c309e-a10d-4e3a-909a-8ea722bf6666" />


# Cracking Hash 5

### Identify Hash

```
hashid hash5.txt
```

### Result

Likely **MD5**

Command used: john--format=raw-md5--wordlist=wordlist.txt hash5.txt

### Result

```
S3cur1ty_Flag
```

---

<img width="939" height="833" alt="image" src="https://github.com/user-attachments/assets/1f242062-9809-4d2b-9a0d-be0455d06ffd" />


#  Retrieving Additional Files from FTP Directory

Next step involved downloading files from the server.

Command used: scp-r ctf@10.81.169.40:/srv/ftp /root/friday

### Result

Files downloaded:

```
files.zip
flag.txt
```

---

# Extracting ZIP Archive

Navigate to folder:

```
cd friday/ftp
```

Attempt extraction:

```
unzip files.zip
```

### Result

Archive extracted:

```
secret.zip
wordlist.txt
```

However, **secret.zip was password protected**.

---

!image.png

# Installing ZIP Cracking Tool

Command : apt install fcrackzip

### Purpose

`fcrackzip` is used to **crack ZIP archive passwords** using dictionary attacks.

---

<img width="963" height="411" alt="image" src="https://github.com/user-attachments/assets/2fe78851-9e49-45ca-b163-2abda6df1a01" />


# Cracking ZIP Password

### Command

```
fcrackzip-uDp wordlist.txt secret.zip
```

### Parameter Explanation

| Option | Meaning |
| --- | --- |
| -u | unzip after cracking |
| -D | dictionary attack |
| -p | wordlist file |

---

### Result

```
PASSWORD FOUND: CTF_TIME
```

---

# Extracting Final ZIP

```
unzip secret.zip
```

Enter password:

```
CTF_TIME
```

---

# Reading the Final Flag

File extracted:

```
john_flag.txt
```

Display contents:

```
cat john_flag.txt
```

### Final Flag

```
{LetMe1n123!@#}
```

---

<img width="690" height="314" alt="image" src="https://github.com/user-attachments/assets/c0ed76b7-f9a0-49e9-b090-9aa05cfccb69" />


# Final Results

| Step | Result |
| --- | --- |
| Initial flag | `{h4ck3r5_r_us}` |
| Hash 1 | `C0d3_0b5cur3r_Flag` |
| Hash 2 | `C0d3_5l4y3r_Flag` |
| Hash 3 | `H4ck3r_Flag` |
| Hash 4 | `L0ck_Flag` |
| Hash 5 | `S3cur1ty_Flag` |
| ZIP password | `CTF_TIME` |
| Final flag | `{LetMe1n123!@#}` |
