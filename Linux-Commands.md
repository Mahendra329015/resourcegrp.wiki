**What is Linux?**
Linux is an open-source Operating system(OS) that acts as the bridge between computer hardware and software. it's widely used in servers, Cloud infrastructure, DevOps environments.

**Key concepts of Linux**
1. **Kernel:** the core part of Linux that manages hardware resources
1. **Shell:** A command-line interface that allows users to interact with the system
1. **File System:** Organizes data into files & directories
1. **Process:** Programs in execution,Managed by the Linux kernel
1. **User & Permissions:** Linux is a multiuser system with strict permission control

**Linux Commands**
1.  **ls:** it  gives the list of files in current directory.
1.  **ls -al:** it gives the all the files and directories including hidden also 
1. **cd:** to change the current working directory, we can use this cmd 
1. **cd ..:** go to one step back directory
1. **cd (dir name):** go to specific directory 
1. **pwd:** to print working directory, it help us to know the current location in system 
1. **mkdir:** Create new directories 
1. **mkdir -p (dir1/dir2/dir3):** by using **-p** we can create parent directories to child directories if needed 
1. **mkdir (dir1) (dir2) (dir3):**  by using this cmd we can create multiple directories at a time 
1. **touch (filename.txt):** we can  create a empty file in current directory 
1. **touch (file1.txt) (file2.txt) (file3.txt):** we can create multiple empty files in a current directory 
1. **touch (dir/dir/dir/dir/file.txt):** create a file in a specific directory
1. **echo "hi this mahendra" > file.txt:** by using this cmd we can write content in the files inside the current directory
1. **cat > file.txt:** by using this cmd we can create a file and write the content inside the file at a time, after writing content in this file we need to press **ctrl + D** to save the file and exit
1. **cp:** copy files or directories from one location to another, Syntax is **cp source destination**
1. **cp file1.txt file2.txt:** it copies data from file1.txt to file2.txt
1. **cp file.txt /dir/dir/dir:** copy file to specific directory 
1. **cp file1.txt file2.txt /dir/dir/dir:** copy multiple files to directory
1. **cp -r dir1/dir2:** cpoies entire content from dir1 into dir2
1. **mv:** move or rename files and directories
1. **mv file1.txt file2.txt:** it renames the file from file1.txt to file2.txt
1. **mv file.txt /dir/dir/dir/:** it moves file to a directory 
1. **mv file1.txt file2.txt /dir/dir/dir/:** it moves a multiple files to a directory 
1. **mv olddir/ newdir/:** it renames to a directory 
1. **rm:** remove (delete) files and directories. It's a powerful command, and caution is advised because deleted files are **not moved to a trash bin**—they are permanently removed unless recovery tools are used.
1. **rm file.txt:** it removes the file.txt file from current directory 
1. **rm file1.txt file2.txt:** removes multiple files 
1. **rmdir dirname:** it removes the empty directory
1. **rm -r dirname/:** it removes a directory and its contents
1. **rm -f file.txt:** by using this cmd we can do force remove a file without prompt
1. **chmod:** change the permissions of files and directories. It stands for "change mode", and it's essential for managing who can read, write, or execute a file.
     1. Each file or directory has three types of permissions for three categories of users:
     1.   
![image](https://github.com/user-attachments/assets/9dd214a1-2c4d-4522-b5ef-9aa3e06bb16b)
![image](https://github.com/user-attachments/assets/3c47bbca-2534-452b-8003-6a525b735026)

     1.Each permission is represented by a number:
      r = 4 w = 2 x = 1 You add them to set permissions:
![image](https://github.com/user-attachments/assets/1299ea29-ce7d-465d-b254-91229896c0f2)

1. **chmod 755 file.txt:** as per above octal number this cmd gives a rwx permission to Owner, r-x perission for grop and r-x permission for others 
         1. we can give symbolic mode for ex
1. **chmod u+x file.txt:** it give a executable access to owner 
1. **chmod go-x file.txt:** it removes the executable access to groups & Others 
1. **chown:**  change the ownership of files and directories. syntax is **chown USER FILE**
1. **chown mahendra file.txt:** this cmd sets the owner of file.txt to mahendra
1. **chown mahendra:DevOps file.txt:** this cmd sets the owner to mahendra and the group to DevOps
1. **umask:** set the default permissions for new files 
1. **ps:** used to display information about active processes(Shows processes running in the current shell). It stands for "process status" and is a powerful tool for monitoring and managing system activity.
1. **ps -A:** Lists all processes
1. **ps -u username:** Shows processes for a specific user
1. **top:** real-time system monitoring tool that provides a dynamic view of the system’s processes and resource usage
1. **kill:** terminate processes by sending them a signal
1. **nice:** set the priority of a process when it starts. It helps manage how much CPU time a process gets compared to others, Niceness is a value from -20 (highest priority) to 19 (lowest priority).
The lower the nice value, the higher the priority.
By default, processes start with a nice value of 0.
1. **nice -n <nice_value> <command>** Syntax of nice 
1. **ping:** it is a **network diagnostic tool** used to test the **reachability** of a host (like a website or IP address) and measure the round-trip time for messages sent from your machine to the destination.Syntax is :ping [options] <hostname or IP>
1. **ping google.com:** it checks if a host is reachable or not 
          * When to Use ping
           1.To check if a server or website is online
           1.To troubleshoot network issues
           1.To measure latency between your system and another host
1. **ifconfig:** network interface configuration tool that allows you to view and manage network interfaces.(Show all active network interfaces)
1. **ifconfig -a:** Show all interfaces, including inactive ones
1. **netstat:**  show all active connections 
1. **netstat -a** Show all connections and listening ports
1. **netstat -t :**Show TCP connections
1. **curl:** used to transfer data to or from a server using various protocols, most commonly HTTP, HTTPS, FTP, and more. It's widely used for testing APIs, downloading files, and interacting with web services from the command line.Syntax " curl http://example.com"
1. **curl -O http://example.com/file.zip** Download a file with the original filename
1. **curl -o newname.zip http://example.com/file.zip:** Download and rename the file
1. **df:** stands for "disk filesystem" used to display information about disk space usage on mounted filesystems
1. ** df -h:** it gives Human-readable format (e.g., GB, MB)
1. **du:** stands for "disk usage" and is used to estimate the space used by files and directories. It's especially useful when you want to find out which directories are taking up the most space
1. **du -s:**Show only the total size of the specified directory eg:- **du -sh /home/user/Documents**
1. **du -a:**Show size of all files and directories
1. **free:** used to display information about system memory usage, including RAM and swap space. It's a quick way to check how much memory is being used, how much is free, and how much is cached or buffered.
1. **free -m:** Show memory in megabytes
1. **free -g:** show memory in gigabytes
1. **free -t:**Show total memory (RAM + swap)
1. **free -s 5:**Continuously display memory usage every 5 seconds
1. **uptime:** used to show how long the system has been running, along with the current time, number of users, and system load averages
1. **vmstat:** (short for Virtual Memory Statistics) command in Linux provides a real-time snapshot of system performance, including memory, CPU, processes, I/O, and more. It's a powerful tool for diagnosing performance issues.


