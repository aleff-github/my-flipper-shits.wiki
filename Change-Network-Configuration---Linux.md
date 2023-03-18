# Change Network Configuration Documentation

This DuckyScript code changes the network configuration of a Linux system. It requires sudo permissions to execute.
## Requirements
- Permissions to execute commands as sudo
## Execution 
1. The code waits for 1 second (`DELAY 1000`) 
2. Opens a terminal window by pressing `CTRL-ALT t` 
3. Waits for 2 seconds for the terminal window to open (`DELAY 2000`)
### Permissions Section 
1. Defines the sudo password as `example` (`DEFINE SUDO_PASS example`) 
2. Switches to the root user (`STRING sudo su` and `ENTER`) 
3. Enters the sudo password (`STRING SUDO_PASS`, `ENTER`, and `DELAY 1000`)
### IP Section 
1. Installs the net-tools package (`STRING apt install net-tools` and `ENTER`) 
2. Defines the IP address (`DEFINE IP 192.168.1.100`), subnet mask (`DEFINE MASK 255.255.255.0`), and gateway (`DEFINE GATEWAY 192.168.1.1`) 
3. Prints the IP address, subnet mask, and gateway to the terminal (`STRING IP="`, `STRING IP`, `STRING "`, `ENTER`, `DELAY 500`, `STRING MASK="`, `STRING MASK`, `STRING "`, `ENTER`, `DELAY 500`, `STRING GATEWAY="`, `STRING GATEWAY`, `STRING "`, `ENTER`, and `DELAY 500`) 
4. Gets the network interface name by using the `ip route get 8.8.8.8` command and using `awk` to extract the fifth field (`STRING INTERFACE=$(ip route get 8.8.8.8 | awk '{print $5}')` and `ENTER`) 
5. Sets the IP address, subnet mask, and gateway for the network interface (`STRING ifconfig $INTERFACE $IP netmask $MASK up` and `ENTER`)
### Remove Traces Section 
1. Clears the terminal command history (`STRING history -c` and `ENTER`)
### Close Shell 
1. Closes the terminal window (`STRING exit` and `ENTER`)
