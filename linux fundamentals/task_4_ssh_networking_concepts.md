sudo ss -tlnp 
• sudo. Runs the command with administrator (root) privileges. Without sudo, Linux hides the process names and IDs (-p) for services owned by other users or the system.
• ss. Stands for Socket Statistics, the utility used to inspect network connections and sockets.
• -t (TCP). Filters the output to show only TCP (Transmission Control Protocol) sockets.
• -l (Listening). Shows only listening sockets—ports that are actively waiting for incoming connections (like a web server or SSH) rather than established outgoing connections.
• -n (Numeric). Displays raw port numbers and IP addresses (e.g., :22 and :80) instead of resolving them into service or host names (like ssh or http), which makes the command run faster.
• -p (Processes). Displays the process name and PID (Process ID) that owns each listening port.


======================================================================================

Should be able to explain these concepts at the end of the task
+ how two Linux machines communicate 1
+ securely how SSH works 2
+ what a listening port actually means 3
+ how firewalls affect connections 4
+ how SSH keys authenticate users 5
+ how SCP{secure copy protocol} transfers files. 6

