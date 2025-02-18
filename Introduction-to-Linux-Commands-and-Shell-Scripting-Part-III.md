
### 8. Archive and Compress Files
**What is archiving and compression:**
- **Archiving:** The process of storing information that you don’t use regularly but want to preserve.
- **Compression:** Reducing the size of a file by taking advantage of redundancy in its information content.

**Creating tarballs:**
- **tar command:** Used to archive files into a single file, often called a "tarball".
  - `tar -cf archive.tar directory/` creates a tarball.
  - `tar -tf archive.tar` lists the contents of a tarball.

**Compressing files:**
- **gzip command:** Used to compress files.
  - `gzip file` compresses a file.
  - `gunzip file.gz` decompresses a file.

**Combining tar and gzip:**
- **Creating compressed tarballs:**
  - `tar -czf archive.tar.gz directory/` creates a compressed tarball.
  - `tar -xzf archive.tar.gz` extracts a compressed tarball.

### 9. Shell Scripting Basics
**What is a script:**
- A list of commands that can be interpreted and run by a program called a scripting language.

**Shebang (`#!`):**
- A directive to specify the interpreter to run the script.
  - `#!/bin/bash` specifies that the script should be run with the Bash shell.

**Creating and running a simple script:**
- **Creating a script:**
  - Use a text editor to create a file, e.g., `hello_world.sh`.
  - Add the shebang and commands:
    ```bash
    #!/bin/bash
    echo "Hello, World!"
    ```

- **Making the script executable:**
  - `chmod +x hello_world.sh`

- **Running the script:**
  - `./hello_world.sh`

### 10. Networking Commands
**Examining network configuration:**
- **hostname command:**
  - `hostname` prints the hostname of the machine.
  - `hostname -I` prints the IP address.

- **ifconfig command:**
  - `ifconfig` displays information about network interfaces.

**Evaluating URL connection stability:**
- **ping command:**
  - `ping url` sends packets to the URL and prints responses.

**Transferring data to and from URLs:**
- **curl command:**
  - `curl url` retrieves content from the URL.

- **wget command:**
  - `wget url` downloads files from the URL.

Estos son solo algunos de los temas adicionales de las transcripciones. Continuaré desarrollando los siguientes temas según las transcripciones:

### 11. Using Informational Commands
**User and OS information:**
- **whoami command:**
  - `whoami` prints the current user’s username.

- **id command:**
  - `id` prints the user and group ID.

- **uname command:**
  - `uname -a` prints all system information.

**Viewing system disk usage:**
- **df command:**
  - `df -h` prints disk usage in human-readable format.

**Monitoring processes:**
- **ps command:**
  - `ps -e` prints all running processes.

- **top command:**
  - `top` displays running processes and resource usage.

**Printing strings and dates:**
- **echo command:**
  - `echo "text"` prints the text.

- **date command:**
  - `date` prints the current date and time.

### 12. File Archiving and Compression Commands
**Creating archives:**
- **tar command:**
  - `tar -cf archive.tar directory/` creates an archive.
  - `tar -tf archive.tar` lists the contents.

**Compressing files:**
- **gzip command:**
  - `gzip file` compresses a file.
  - `gunzip file.gz` decompresses a file.

**Combining tar and gzip:**
- **tar with gzip:**
  - `tar -czf archive.tar.gz directory/` creates a compressed archive.
  - `tar -xzf archive.tar.gz` extracts a compressed archive.

### 13. Basic Shell Scripting
**Writing a script:**
- **Creating a script:**
  - Use a text editor to create a script file.
  - Add the shebang and commands:
    ```bash
    #!/bin/bash
    echo "This is a script"
    ```

- **Making the script executable:**
  - `chmod +x script.sh`

- **Running the script:**
  - `./script.sh`


---

*Cited from*: [Hands-on Introduction to Linux Commands and Shell Scripting](https://www.coursera.org/learn/hands-on-introduction-to-linux-commands-and-shell-scripting/)

---


