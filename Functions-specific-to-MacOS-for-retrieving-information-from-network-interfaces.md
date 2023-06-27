**GetDUIDforMacOS** - retrieves the hardware HUID by calling the following:
system_profiler SPHardwareDataType and looking for the line with "Hardware UUID:" and retrieving that value after reformatting it.

**GetDHCPServeronMacOS(interface name)** - retrieves the DHCP server on macos.
ipconfig getoption <interface name> server_identifier for example:
ipconfig getoption en0 server_identifier

**GetNetBiosStatusinOSX** - gets the netbios on TCP/IP status.
defaults read /Library/Preferences/SystemConfiguration/com.apple.smb.server NetBIOSName

**GetIAIDforMacOS(macaddress)** - calculates the IAID based on how windows does it from the mac address of the interface.
Gets the day of the month, converts it to HEX, appends that two character HEX in front of the the middle of the mac address, skipping the first two characters and getting the next 6 characters and that is converted to an integer.

**GetLeaseInfoonMacOS(interfacename)** - retrieves the lease start and expiry of the interface.
ipconfig getsummary <interface name>
for example:
ipconfig getsummary en0
Searches for the two strings: LeaseExpirationTime and LeaseStartTime.

