# The Linux Terminal
> In this exercise, we will familiarize ourselves with the Linux terminal.

## Starting the Terminal

 1. To open the terminal, click on the terminal icon:

    ![](../../_static/ubuntu_terminal_icon.png)

 1. Create a second terminal window, either by:

    * Right-clicking on the terminal and selecting the "New Window" or
    * Selecting "New Window" from the "File" menu ( Three lines at the top right corner) or
    * Pressing the + button on the top left corner of the terminal window opens a new terminal in a new tab.

 1. Create a second terminal within the same window by pressing "Ctrl+Shift+T" while the terminal window is selected.

 1. Close the 2nd terminal tab, either by:

    * clicking the small 'x' in the terminal tab (not the main terminal window)
    * typing `exit` and hitting enter.

 1. The window will have a single line, which looks like this:

    `ROSIndustrial@Ubuntu-24:~$`

 1. This is called the prompt, where you enter commands. The prompt, by default, provides three pieces of information:

    1. ROSIndustrial is the login name of the user you are running as.
    1. Ubuntu-24 is the hostname of the computer.
    1. ~ is the directory in which the terminal is currently in. (More on this later).

 1. Close the terminal window by typing `exit` or clicking on the red 'x' in the window's titlebar.

## Navigating Directories and Listing Files

### Home Directory ###
The directory in which you find yourself when you first log in is called your home directory. You will be doing much of your work in your home directory and subdirectories that you'll be creating to organize your files.

 1. You can go to your home directory anytime using the following command ~.

  *`$cd ~`
     
 1. Here ~ indicates the home directory. Suppose you have to go in any other user's home directory, use the following command −

  `$cd ~username`
     
 1. To go to your last directory, you can use the following command −

  `$cd ..`

### Absolute/Relative Pathnames ###
Directories are arranged in a hierarchy with the root (/) at the top. The position of any file within the hierarchy is described by its pathname.

Elements of a pathname are separated by a /. A pathname is absolute if it is described in relation to the root, thus absolute pathnames always begin with a /.

The following are some examples of absolute filenames.

  ``/etc/passwd
  /dev/rdsk/Os3``

A pathname can also be relative to your current working directory. Relative pathnames never begin with /. Relative to the user's home directory, some pathnames might look like this −

  ``chem/notes
  personal/res``


### ls Command ###
 1. Go to the home directory  `$cd ~` and enter `ls` into the terminal.
    * You should see files like  `test.txt`.
    * Directories, like `Desktop`, are colored in blue.
    * The file `sample_job` is in green; this indicates it has its "execute" bit set, which means it can be executed as a command.
 1. Type `ls *.txt`.  Only the file `test.txt` will be displayed. This will display all the files with .txt extension
 1. Enter `ls -l` into the terminal.
    * Adding the `-l` option shows one entry per line, with additional information about each entry in the directory.
    * The first 10 characters indicate the file type and permissions
    * The first character is `d` if the entry is a directory.
    * The next 9 characters are the permissions bits for the file
    * The third and fourth fields are the owning user and group, respectively.
    * The second-to-last field is the time the file was last modified.
    * If the file is a symbolic link, the link's target file is listed after the link's file name.
 1. Enter `ls -a` in the terminal.
    * You will now see additional files that start with ".". These are hidden files
 1. Enter `ls -a -l` (or `ls -al`) in the command.
    * You'll now see all details of each file, such as the creation date and etc.

### `pwd` and `cd` Commands ###
 1. Enter `pwd` into the terminal.
    * This will show you the full path of the directory you are working in. To determine where you are within the filesystem hierarchy at any time, enter the command pwd to print the current working directory
 1. Enter `cd new` into the terminal.
    * The prompt should change to `ros-industrial@ros-i-melodic-vm:~/new$`.
    * Typing `pwd` will show you the path to the current directory, the directory `/home/ros-industrial/new`.
 1. Enter `cd ..` into the terminal to go back to the previous directory
    
 1. Enter `cd /bin`, followed by `ls`.
    * This folder contains a list of the most basic Linux commands.<BR>
    _Note that `pwd` and `ls` are both in this folder._
 1. Enter `cd ~/new` to return to our working directory.
    * Linux uses the `~` character as a shorthand representation for your home directory.
    * It's a convenient way to reference files and paths in command-line commands.
    * You'll be typing it a lot in this class... remember it!

_If you want a full list of options available for any of the commands given in this section, type `man <command>` (where `<command>` is the command you want information on) in the command line.  This will provide you with built-in documentation for the command.  Use the arrow and page up/down keys to scroll, and `q` to exit._

## Altering Files ##

### mv Command ###
 1. Type `mv test.txt test2.txt`, followed by `ls`.
    * You will notice that the file has been renamed to `test2.txt`.<BR>
    _This step shows how `mv` can rename files._
 1. Type `mv test2.txt new`, then `ls`.
    * The file will no longer be present in the folder.
 1. Type `cd new`, then `ls`.
    * You will see `test2.txt` in the folder.<BR>
    _These steps show how `mv` can move files._
 1. Type `mv test2.txt ../test.txt`, then `ls`.
    * `test2.txt` will no longer be there.
 1. Type `cd ..`, then `ls`.
    * You will notice that `test.txt` is present again.<BR>
    _This shows how `mv` can move and rename files in one step._

### cp Command ###
 1. Type `cp test.txt new/test2.txt`, then `ls new`.
    * You will see `test2.txt` is now in the `new` folder.
 1. Type `cp test.txt "test copy.txt"`, then `ls -l`.
    * You will see that `test.txt` has been copied to `test copy.txt`.<BR>
    _Note that the quotation marks are necessary when spaces or other special characters are included in the file name._

### rm Command ###
 1. Type `rm "test copy.txt"`, then `ls -l`.
    * You will notice that `test copy.txt` is no longer there.

### mkdir Command ###
 1. Type `mkdir new2`, then `ls`.
    * You will see there is a new folder `new2`.

### touch Command ###
 1. Type `touch ~/Templates/"Untitled Document"`.
    * This will create a new Document named **"Untitled Document"**

_You can use the  `-i` flag with `cp`, `mv`, and `rm` commands to prompt you when a file will be overwritten or removed._

## Job management ##

 
### Editing Text (and Other GUI Commands) ###
 1. Install the gedit text editor using the command `sudo apt  install gedit`
    Enter the password when asked and press "Y" when asked for permission to continue.
 1. Type `gedit test.txt`.
    * You will notice that a new text editor window will open, and `test.txt` will be loaded.
    * The terminal will not come back with a prompt until the window is closed.
 1. There are two ways around this limitation.  Try both...
 1. **Starting the program and immediately returning a prompt:**
    1. Type `gedit test.txt &`.
       * The `&` character tells the terminal to run this command in "the background", meaning the prompt will return immediately.
    1. Close the window, then type `ls`.
       * In addition to showing the files, the terminal will notify you that `gedit` has finished.
 1. **Moving an already running program into the background:**
    1. Type `gedit test.txt`.
       * The window should open, and the terminal should not have a prompt waiting.
    1. In the terminal window, press Ctrl+Z.
       * The terminal will indicate that `gedit` has stopped, and a prompt will appear.
    1. Try to use the `gedit` window.
       * Because it is paused, the window will not run.
    1. Type `bg` in the terminal.
       * The `gedit` window can now run.
    1. Close the `gedit` window, and type `ls` in the terminal window.
       * As before, the terminal window will indicate that `gedit` is finished.

### Running Commands as Root ###
 1. In a terminal, type `ls -a /root`.
    * The terminal will indicate that you cannot read the folder `/root`.
    * Many times you will need to run a command that cannot be done as an ordinary user, and must be done as the "super user"
 1. To run the previous command as root, add `sudo` to the beginning of the command.
    * In this instance, type `sudo ls -a /root` instead.
    * The terminal will request your password (in this case, `rosindustrial`) in order to proceed.
    * Once you enter the password, you should see the contents of the `/root` directory.

_**Warning**: `sudo` is a powerful tool which doesn't provide any sanity checks on what you ask it to do, so be **VERY** careful in using it._

