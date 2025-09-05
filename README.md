# Open Ports WSL (Ubuntu 22.04) on Windows
To check open ports on Windows Subsystem for Linux (WSL) running Ubuntu 22.04
**Check Open Ports in WSL**
```
ss -tuln
```
* -t: Lists TCP ports.
* -u: Lists UDP ports.
* -l: Shows listening ports.
* -n: Displays ports numerically.
* Look for the Local Address:Port column to identify open ports (e.g., 0.0.0.0:22 indicates port 22 is open).

# WSL Networking Considerations
* To check the WSL IP
```
ip addr show eth0
```
Look for the `inet` address (e.g., `172.18.x.x`).
* To access WSL ports from Windows or externally, you may need to set up port forwarding:[**powershell**]
```
netsh interface portproxy add v4tov4 listenport=80 listenaddress=0.0.0.0 connectport=80 connectaddress=<WSL_IP>
```
* Replace `<WSL_IP>` with the IP from `ip addr show`.
* Firewall: Ensure the Windows firewall allows connections to the desired ports. You may need to add rules in Windows Defender Firewall:
```
New-NetFirewallRule -DisplayName "WSL Port" -Direction Inbound -LocalPort 80 -Action Allow -Protocol TCP
```
# Verify from Windows (Optional)
* From a Windows PowerShell or Command Prompt, check if the WSL port is accessible:
```
Test-NetConnection -ComputerName <WSL_IP> -Port 80
```
* Return `The output from your Test-NetConnection command shows that the TCP connection test to "172.18.x.x" on port "1xxx" was successful (TcpTestSucceeded: True). This means that port "1xxx" is open and accessible on the WSL instance at "172.18.x.x" from your Windows host.`
* Done -----------
