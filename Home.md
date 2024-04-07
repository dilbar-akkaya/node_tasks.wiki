There are tasks from Node.js course.
## Task 1:
### Requirements: 
1. 1. Solution for practical task contains index.js script with getRandomNumber() function exported by default. The function returns a random integer from 1 to 1000.
1. 2. nodemon is installed as dev dependency.
1. 3. index.js file is started via npm script command using nodemon
1. 4. nvm is installed. Two versions of Node.js are installed - LTS one and the latest released one.
Link with PR https://github.com/dilbar-akkaya/node_tasks/pull/1
There are all screenshots. 
## Task 2:
### Requirements:
Let's write our simplified version of the top CLI utility program. It provides a dynamic real-time view of the running system. Usually, this command shows the summary information of the system and the list of processes or threads currently managed by the *nix kernel. Our goal is to show the most CPU-intensive process that's running on the system.
Acceptance criteria
Program uses system shell command output (see Hints) to retrieve process name, CPU, and memory usage details.
Refresh rate is ten times per second.
The program uses only the standard library; any third-party modules are prohibited.
Each update will NOT start from the new line. It is always displayed only in one row.
Once per minute program appends the output to the log file activityMonitor.log in the format <unixtime> : <process info>. If the file doesn't exist - the program creates it.
Program supports Linux, macOS, and Windows operating systems.