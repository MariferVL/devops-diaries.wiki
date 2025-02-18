
### 4. Creating and Editing Text Files
**Popular text editors for Linux:**
- Command-line text editors:
  - GNU nano: A small and friendly modeless text editor.
  - vi: A traditional command-line editor originally created for Unix.
  - vim: A powerful mode-based command line-editor based on vi.

**GUI-based text editors:**
- gedit: The default editor from the GNOME environment. Designed as a general-purpose text editor emphasizing simplicity and ease of use, with a clean and simple GUI.
- emacs: One of the oldest free, open source projects still under development. Can be used in GUI mode or within a command line.

**Using command-line editors:**
- GNU nano:
  - Provides undo and redo features, search and replace with support for regular expressions, syntax highlighting, automatic indentation of code, line numbering, line-by-line scrolling, and multiple buffers to work with many files at the same time.
  - To open a text file in nano, type `nano` followed by the filename to open. For example: `nano filename.txt`.

- vim:
  - A traditional and very powerful command-line editor. Takes some time to get accustomed to how it works, but with practice, you can accomplish all of your text editing tasks at speed.
  - Basic modes: Insert mode, where you enter text, and Command mode, where you do everything else.
  - To start a vim session, type `vim` at the command prompt. To enter Insert mode, press `i`. To switch back to Command mode, press `Escape`. To save your file with a filename, use the command `:w filename`. To quit your vim session, use the command `:q`.

### 5. Installing Software and Updates
**Packages and package managers:**
- Software updates and installation files for Linux operating systems are distributed in files known as packages, which are archive files containing the required components for either installing new software or updating existing software.
- Package managers manage the download and installation of packages. Different Linux distros provide different package managers—some are GUI-based and some are command line tools.

**Deb and RPM packages:**
- `.deb` files are used for Debian-based distributions such as Debian, Ubuntu, and Mint. `deb` stands for Debian.
- `.rpm` files are used for Red Hat-based distributions such as CentOS/RHEL, Fedora, and openSUSE. `RPM` stands for Red Hat Package Manager.
- Deb and RPM formats are equivalent, so the contents of the file can be used on other types of Linux OSs. If a package is only available in the other format, it can be converted using the `alien` tool.

**GUI-based package managers:**
- **Update Manager:** A GUI tool for updating deb-based Linux systems. By default, Update Manager checks for software updates daily, and automatically downloads and installs any security updates daily. All other updates are displayed weekly. It notifies when software updates are available, and allows users to select and install updates.
- **PackageKit:** A GUI tool for updating RPM-based Linux systems. It automatically checks for updates at a configurable interval and allows manual checks as well.

**Command-line package managers:**
- **apt:** A command-line tool for updating deb-based Linux systems. Commands include `sudo apt update` to find available packages, `sudo apt upgrade` to upgrade all installed packages, and `sudo apt install package_name` to install a specific package.
- **yum:** A command-line tool for updating RPM-based systems. Commands include `sudo yum update` to update all packages and `sudo yum install package_name` to install specific software.

### 6. Overview of Common Linux Shell Commands
**What is a shell:**
- A powerful user interface for Unix-like operating systems.
- Can interpret commands and run other programs.
- A shell is also a scripting language that can be used to automate tasks.

**Applications of shell commands:**
- Getting information: `whoami`, `id`, `uname`, `ps`, `top`, `df`, `man`, `date`.
- Navigating and working with files and directories: `cp`, `mv`, `rm`, `touch`, `chmod`, `wc`, `grep`.
- Printing file and string contents: `cat`, `more`, `head`, `tail`, `echo`.
- File compression and archiving: `tar`, `zip`, `unzip`.
- Performing network operations: `hostname`, `ping`, `ifconfig`, `curl`, `wget`.

### 7. Informational Commands
**User information:**
- `whoami`: Displays the current user’s username.
- `id`: Returns the user or group ID.
- `uname`: Returns OS information such as the kernel name and version number.

**System disk usage:**
- `df`: Displays system disk usage. `df -h ~` shows disk space in units like Gigabytes and Terabytes instead of Bytes.

**Monitoring running processes:**
- `ps`: Lists all processes running on the system.
- `top`: Acts as a task manager, showing running processes and their resource usage.

**Printing strings and dates:**
- `echo`: Displays text or variables on the terminal.
- `date`: Displays the current system date and time.

**Displaying command manuals:**
- `man`: Displays the manual for any command.

---

*Cited from*: [Hands-on Introduction to Linux Commands and Shell Scripting](https://www.coursera.org/learn/hands-on-introduction-to-linux-commands-and-shell-scripting/)

---

