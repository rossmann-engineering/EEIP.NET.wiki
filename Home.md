Welcome to the EEIP.NET wiki!

- Support of Explicit Messaging
- Object Library with CIP-Definined Objects
- Provides a simple way to access Ethernet/IP Devices without special knowledge about Ethernet/IP

Class: EEIPClient
Namespace: Sres.Net.EEIP

<b>public List<Encapsulation.CIPIdentityItem> ListIdentity()</b><br>
Returns a List of Ethernet/IP Devices on the Network<br>

## Datatypes:
<b>Encapsulation.CIPIdentityItem<b>

UInt16 ItemTypeCode;                                     //Code indicating item type of CIP Identity (0x0C)
UInt16 ItemLength;                                       //Number of bytes in item which follow (length varies depending on Product Name string)
UInt16 EncapsulationProtocolVersion;                     //Encapsulation Protocol Version supported (also returned with Register Sesstion reply).
SocketAddress SocketAddress = new SocketAddress();       //Socket Address (see section 2-6.3.2)
UInt16 VendorID1;                                        //Device manufacturers Vendor ID
UInt16 DeviceType1;                                      //Device Type of product
UInt16 ProductCode1;                                     //Product Code assigned with respect to device type
byte[] Revision1 = new byte[2];                          //Device revision
UInt16 Status1;                                          //Current status of device
UInt32 SerialNumber1;                                    //Serial number of device
byte ProductNameLength;                          
string ProductName1;                                     //Human readable description of device
byte State1;                                             //Current state of device
