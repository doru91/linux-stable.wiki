## Power Save Support for MultiWiFi

The role of this project is to add Power Save support on the ath9k_htc driver when the WiFi card is used in MultiWiFi scenarios on mobile clients.

MultiWiFi, https://www.usenix.org/node/188945, is a technology that allows an 802.11 client to connect to multiple Access Points simultaneously by creating a virtual interface for each AP it sees then maintaining several active connections with those APs. The virtual interfaces are mapped on the same physical WiFi card:
[https://drive.google.com/open?id=0B5SBH08PU_ChRDRzUDdyVUhrZjA](IMagine)
![](https://drive.google.com/open?id=0B5SBH08PU_ChRDRzUDdyVUhrZjA)

