To Register a Session to a Ethernet/IP Device

<b>public UInt32 RegisterSession(UInt32 address, UInt16 port)</b><br>
Sends a RegisterSession command to a target to initiate session<br>
Address: IP-Address in UINT32 Format<br>
Port: Port to access the EIP Device (Standard 0xAF12)<br><br>
<b>public UInt32 RegisterSession(string address, UInt16 port)</b><br>
Sends a RegisterSession command to a target to initiate session<br>
Address: IP-Address in String Format<br>
Port: Port to access the EIP Device (Standard 0xAF12)<br><br>
<b>public UInt32 RegisterSession(string address)</b><br>
Sends a RegisterSession command to a target to initiate session using the Standard Port 0xAF12<br>
Address: IP-Address in String Format<br><br>
