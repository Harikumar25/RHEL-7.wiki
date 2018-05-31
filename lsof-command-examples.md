```
List all Open Files with lsof Command

# lsof

List User Specific Opened Files

# lsof -u username

 Find Processes running on Specific Port

# lsof -i TCP:22

List Only IPv4 & IPv6 Open Files

# lsof -i 4

List Open Files of TCP Port ranges 1-1024

# lsof -i TCP:1-1024

Exclude User with ‘^’ Character

Here, we have excluded root user. You can exclude a particular user using ‘^’ with command as shown above.

# lsof -i -u^root

Find Out who’s Looking What Files and Commands?

# lsof -i -u username

List all Network Connections

# lsof -i

Search by PID

# lsof -p 254

Kill all Activity of Particular User

# kill -9 `lsof -t -u username`
```