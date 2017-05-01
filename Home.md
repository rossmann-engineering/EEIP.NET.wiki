Welcome to the EEIP.NET wiki!

- Support of Explicit Messaging
- Object Library with CIP-Definined Objects
- Provides a simple way to access Ethernet/IP Devices without special knowledge about Ethernet/IP

Class: EEIPClient<br>
Namespace: Sres.Net.EEIP<br>

## public List<Encapsulation.CIPIdentityItem> ListIdentity()
Returns a List of Ethernet/IP Devices on the Network<br>

## Datatypes:
<b>Encapsulation.CIPIdentityItem<b>

UInt16 ItemTypeCode;                         //Code indicating item type of CIP Identity (0x0C)<br>
UInt16 ItemLength;                                       //Number of bytes in item which follow (length varies depending on Product Name string)<br>
UInt16 EncapsulationProtocolVersion;                     //Encapsulation Protocol Version supported (also returned with Register Sesstion reply).<br>
SocketAddress SocketAddress = new SocketAddress();       //Socket Address (see section 2-6.3.2)<br>
UInt16 VendorID1;                                        //Device manufacturers Vendor ID<br>
UInt16 DeviceType1;                                      //Device Type of product<br>
UInt16 ProductCode1;                                     //Product Code assigned with respect to device type<br>
byte[] Revision1 = new byte[2];                          //Device revision<br>
UInt16 Status1;                                          //Current status of device<br>
UInt32 SerialNumber1;                                    //Serial number of device<br>
byte ProductNameLength;                          
string ProductName1;                                     //Human readable description of device<br>
byte State1;                                             //Current state of device<br>
<br>
<b>SocketAddress</b><br>
UInt16 SIN_family;<br>
UInt16 SIN_port;<br>
UInt32 SIN_Address;<br>
byte[] SIN_Zero = new byte[8];<br>