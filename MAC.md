# MAC

## MAC帧格式

![image-20210714104651444](/home/zhoushuai/.config/Typora/typora-user-images/image-20210714104651444.png)

| Octets  | 1/2                             | 0/1             | 0/2                                       | 0/2/8                                           | 0/2           | 0/2/8          | variable                  | variable                      | variable                        | variable      | 2/4  |
| ------- | ------------------------------- | --------------- | ----------------------------------------- | ----------------------------------------------- | ------------- | -------------- | ------------------------- | ----------------------------- | ------------------------------- | ------------- | ---- |
| **Des** | [Frame Control](#Frame Control) | Sequence Number | [Destination PAN ID](#Destination PAN ID) | [Destination Address](#MAC Destination Address) | Source PAN ID | Source Address | Auxiliary Security Header | [Header IEs](#MAC Header IEs) | [Payload IEs](#MAC Payload IEs) | Frame Payload | FCS  |

### Frame Control

| Bits:0-2                  | 3                                     | 4                               | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ------------------------- | ------------------------------------- | ------------------------------- | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#frame-type) | [Security Enabled](#Security Enabled) | [Frame Pending](#Frame Pending) | [AR](#AR) | [PAN ID Compression](#PAN ID Compression) | Reserved | [Sequence Number Suppression](#Sequence Number Suppression) | [IE Present](#IE Present) | [Destination Addressing Mode](#Destination/Source Addressing Mode) | [Frame Version](#Frame Version) | [Source Addressing Mode](#Destination/Source Addressing Mode) |

#### Frame Type

| Value | Description      |
| ----- | ---------------- |
| 000   | Beacon           |
| 001   | Data             |
| 010   | Acknowledgment   |
| 011   | MAC Command      |
| 100   | Reserved         |
| 101   | Multipurpose     |
| 110   | Fragment of Frak |
| 111   | Extended         |

![image-20210712164044991](/home/zhoushuai/.config/Typora/typora-user-images/image-20210712164044991.png)



#### Security Enabled

| value | description                                                  |
| ----- | ------------------------------------------------------------ |
| 1     | the frame is protected by the MAC sublayer<br />(The Auxiliary Security Header field of the MHR shall be present ) |
| 0     | otherwise                                                    |

#### Frame Pending

| value   | description                                                  |
| ------- | ------------------------------------------------------------ |
| ***1*** | the device sending the frame has more data for the recipient, as described in 6.7.3. |
| ***0*** | otherwise                                                    |

```
The Frame Pending field shall be used only in Beacon frames or frames transmitted either during the CAP by devices operating on a beacon-enabled PAN or at any time by devices operating on a nonbeacon-enabled PAN.
```

#### AR

| value | description                                  |
| ----- | -------------------------------------------- |
| 1     | the recipient device shall send an Ack frame |
| 0     | otherwise                                    |

#### PAN ID Compression

##### Frame Version==0b00/0b01

* either the destination or the source addressing information is present

| value | description                                                  |
| ----- | ------------------------------------------------------------ |
| 0     | the PAN ID field of the single address shall be included in the transmitted frame |

* both destination and the source addressing information is present

| value | description                                                  |
| ----- | ------------------------------------------------------------ |
| 0     | the destination and source PAN identifiers are different (both Destination PAN ID field and Source PAN ID fields shall be included in the transmitted frame) |
| 1     | the destination and source PAN identifiers are identical (the Source PAN ID field shall be omitted from the transmitted frame) |

##### Frame Version==0b10

![image-20210712173237527](/home/zhoushuai/.config/Typora/typora-user-images/image-20210712173237527.png)

#### Sequence Number Suppression

| value | condition                                              | description                                                  |
| ----- | ------------------------------------------------------ | ------------------------------------------------------------ |
| 0     | * Frame Version field == ***0b00/0b01***<br />* others | the Sequence Number field is present                         |
| 1     |                                                        | the Sequence Number field in the frame is suppressed, and the sequence number shall be omitted |

#### IE Present

#### Destination/Source Addressing Mode

![image-20210712173837286](/home/zhoushuai/.config/Typora/typora-user-images/image-20210712173837286.png)

#### Frame Version

![image-20210712164029999](/home/zhoushuai/.config/Typora/typora-user-images/image-20210712164029999.png)

### Destination PAN ID

| Value                             | Option                                                       |
| --------------------------------- | ------------------------------------------------------------ |
| ***NONE***                        | [Destination Addressing Mode](#Destination/Source Addressing Mode) == ***00*** |
| *unique PAN ID*                   | [Destination Addressing Mode](#Destination/Source Addressing Mode) == ***10/11*** |
| ***0xffff*** (broadcast address ) | [Destination Addressing Mode](#Destination/Source Addressing Mode) == ***10/11*** |

### Destination Address

| Value                                                   | Option                                                       |
| ------------------------------------------------------- | ------------------------------------------------------------ |
| ***NONE***                                              | [Destination Addressing Mode](#Destination/Source Addressing Mode) == ***00*** |
| ***short address***                                     | [Destination Addressing Mode](#Destination/Source Addressing Mode) == ***10*** |
| ***extended address***                                  | [Destination Addressing Mode](#Destination/Source Addressing Mode) == ***11*** |
| ***0xffff/0xffff ffff ffff ffff*** (broadcast address ) | [Destination Addressing Mode](#Destination/Source Addressing Mode) == ***10/11*** |

### IEs

![image-20210719094910470](/home/zhoushuai/.config/Typora/typora-user-images/image-20210719094910470.png)

<font color=red>Header IEs属于Header，不需要加密。Payload IEs属于payload，可能需要加密。</font>



#### Header IEs

##### format

|                   Bits: $0 - 6$                    |                $7 - 1 4$                 |   $1 5$   | Octets: $0 - 1 2 7$ |
| :------------------------------------------------: | :--------------------------------------: | :-------: | :-----------------: |
| Length (the number of octets in the Content field) | [Element ID](#MAC Header IEs Element ID) | Type $=0$ |       Content       |

* **Element ID**

  <font color=red>&radic; -  the IE may be used in that frame. If there is not an &radic;  in the column, then the IE shall not be used in that frame</font>

  <font color=red>UL -  the layers above the MAC.</font>

  | Element ID | Name                                                 | Enhanced Beacon | Enhanced ACK | Data | Multipurpose | MAC command | Used by | Created by |
  | ---------- | ---------------------------------------------------- | --------------- | ------------ | ---- | ------------ | ----------- | ------- | ---------- |
  | ***0x2b*** | [DA IE](#MAC Header IEs DA IE) (Device Announcement) | &radic;         |              |      |              |             | UL      | UL         |

##### DA IE

| Bits    | 0                                                            | 1                                                            | 2-5      | 6-15                                                         | 16-20                                                        | 21-23                                                        | variable                                                     |
| ------- | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Des** | <span id="MAC Header IEs DA IE Address Mode">Address Mode</span> | <span id="MAC Header IEs DA IE Addresses Pending">Addresses Pending</span> | Reserved | <span id="MAC Header IEs DA IE Number of Addresses">Number of Addresses</span> | <span id="MAC Header IEs DA IE Sequence Number">Sequence Number</span> | <span id="MAC Header IEs DA IE Page Number">Page Number</span> | <span id="MAC Header IEs DA IE Address List">Address List</span> |
| **Val** | = ***0*** : each address included in Address List is a short address<br />= ***1*** :  each address included in Address List is an extended address | = ***0*** :  the set of addresses to be announced is contained in a single DA IE.<br />= ***1*** :the set of neighbor addresses is to be announced in multiple Beacon frames ( indicates that this IE contains a subset of the set of neighbor addresses known by the device and more neighbor addresses are to be sent in following Beacon frames with a DA IE) |          | the number of neighbor addresses included in the Address List field of this DA IE | = ***0*** : [Addresses Pending](#MAC Header IEs DA IE Addresses Pending)== ***0***<br /> = ***x*** (the set of addresses to be announced) | = ***0*** : [Addresses Pending](#MAC Header IEs DA IE Addresses Pending)== ***0***<br />= ***1*** : for the first subset of address<br />= ***++*** : for each subsequent subset of addresses | the addresses of the device’s neighbors.                     |










#### Payload IEs







## 2. 典型MAC帧

### 2.1 <span id="Beacon frame">Beacon frame</span>

![image-20210712163851124](/home/zhoushuai/.config/Typora/typora-user-images/image-20210712163851124.png)

![image-20210712163914756](/home/zhoushuai/.config/Typora/typora-user-images/image-20210712163914756.png)

#### **2.1.1 Beacon**

*<font color=red>Frame Version=0b00/0b01</font>*

| Octets: 2                                    | 0/1             | 2                           | 2/8                                                 | variable                  | 2                        | variable | variable        | variable       | 2/4  |
| -------------------------------------------- | --------------- | --------------------------- | --------------------------------------------------- | ------------------------- | ------------------------ | -------- | --------------- | -------------- | ---- |
| Frame Control                                | Sequence Number | Source PAN ID               | Source Address                                      | Auxiliary Security Header | Superframe Specification | GTS Info | Pending address | Beacon Payload | FCS  |
| [Frame Control](#Beacon frame-Frame Control) | ***macBsn***    | [***macPanId***](#macPanId) | ***address of the device transmitting the beacon*** |                           |                          |          |                 |                |      |

* **<span id="Beacon frame-Frame Control">Frame Control</span>**

| Bits:0-2                      | 3                                     | 4                                                            | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------------------------------------ | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#MAC Frame Type) | [Security Enabled](#Security Enabled) | [Frame Pending](#Frame Pending)                              | [AR](#AR) | [PAN ID Compression](#PAN ID Compression) | Reserved | [Sequence Number Suppression](#Sequence Number Suppression) | [IE Present](#IE Present) | [Destination Addressing Mode](#Destination/Source Addressing Mode) | [Frame Version](#Frame Version) | [Source Addressing Mode](#Destination/Source Addressing Mode) |
| ***000***                     | ***0/1***                             | ***1*** : broadcast frame is pending<br />***0*** : otherwise | ***0***   | ***0***                                   | ***0***  | ***0***                                                     | ***0***                   | ***0***                                                      | ***00/01***                     | ***10/11***                                                  |

#### **2.1.2 Enhanced Beacon **

*<font color=red>Frame Version=0b10</font>*TODO

| Octets: 2                                                   | 0/1                                                          | 0/2                | 0/2/8               | 0/2           | 0/2/8          | variable                  | variable   | variable    | variable       | 2/4  |
| ----------------------------------------------------------- | ------------------------------------------------------------ | ------------------ | ------------------- | ------------- | -------------- | ------------------------- | ---------- | ----------- | -------------- | ---- |
| Frame Control                                               | Sequence Number                                              | Destination PAN ID | Destination Address | Source PAN ID | Source Address | Auxiliary Security Header | Header IEs | Payload IEs | Beacon Payload | FCS  |
| [***Frame Control***](#Enhanced Beacon frame-Frame Control) | =***macEbsn*** : Sequence Number Suppression=0<br />***=NONE*** : Sequence Number Suppression=1 |                    |                     |               |                |                           |            |             |                |      |

* **<span id="Enhanced Beacon frame-Frame Control">Frame Control</span>**

| Bits:0-2                      | 3                                     | 4                                                            | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------------------------------------ | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#MAC Frame Type) | [Security Enabled](#Security Enabled) | [Frame Pending](#Frame Pending)                              | [AR](#AR) | [PAN ID Compression](#PAN ID Compression) | Reserved | [Sequence Number Suppression](#Sequence Number Suppression) | [IE Present](#IE Present) | [Destination Addressing Mode](#Destination/Source Addressing Mode) | [Frame Version](#Frame Version) | [Source Addressing Mode](#Destination/Source Addressing Mode) |
| ***000***                     | ***0/1***                             | ***1*** : broadcast frame is pending<br />***0*** : otherwise | ***x***   | ***x***                                   | ***x***  | ***0/1***                                                   | ***1***                   | ***x***                                                      | ***10***                        | ***10/11*** : Frame Version==00/01<br />other                |

### 2.2 Data frame

![image-20210713153809865](/home/zhoushuai/.config/Typora/typora-user-images/image-20210713153809865.png)

| Octets: 2                                            | 0/1                                                          | 0/2                | 0/2/8               | 0/2           | 0/8            | variable                  | variable   | variable    | variable     | 2/4  |
| ---------------------------------------------------- | ------------------------------------------------------------ | ------------------ | ------------------- | ------------- | -------------- | ------------------------- | ---------- | ----------- | ------------ | ---- |
| Frame Control                                        | Sequence Number                                              | Destination PAN ID | Destination Address | Source PAN ID | Source Address | Auxiliary Security Header | Header IEs | Payload IEs | Data Payload | FCS  |
| [***Frame Control***](#MAC Data frame-Frame Control) | = [***macDsn***](#macDsn) : Sequence Number Suppression==*0*<br />= ***NONE*** : Sequence Number Suppression==*1* |                    |                     |               |                |                           |            |             |              |      |

* **<span id="MAC Data frame-Frame Control">Frame Control</span>**

| Bits:0-2                      | 3                                     | 4                                                            | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------------------------------------ | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#MAC Frame Type) | [Security Enabled](#Security Enabled) | [Frame Pending](#Frame Pending)                              | [AR](#AR) | [PAN ID Compression](#PAN ID Compression) | Reserved | [Sequence Number Suppression](#Sequence Number Suppression) | [IE Present](#IE Present) | [Destination Addressing Mode](#Destination/Source Addressing Mode) | [Frame Version](#Frame Version) | [Source Addressing Mode](#Destination/Source Addressing Mode) |
| ***000***                     | ***0/1***                             | ***1*** : broadcast frame is pending<br />***0*** : otherwise |           |                                           |          | ***0/1***                                                   |                           |                                                              | ***00/01/10***                  | ***10/11***                                                  |

### 2.3 <span id="Ack frame">Ack frame</span>

![image-20210713112259523](/home/zhoushuai/.config/Typora/typora-user-images/image-20210713112259523.png)

![image-20210713112309843](/home/zhoushuai/.config/Typora/typora-user-images/image-20210713112309843.png)

#### 2.3.1 Imm-Ack frame structure

*<font color=red>Frame Version=0b00/0b01</font>*

| Octets: 2                                           | 1               | 2/4  |
| --------------------------------------------------- | --------------- | ---- |
| Frame Control                                       | Sequence Number | FCS  |
| [***Frame Control***](#Imm-Ack frame-Frame Control) |                 |      |

* **<span id="Imm-Ack frame-Frame Control">Frame Control</span>**

| Bits:0-2                      | 3                                     | 4                                                            | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------------------------------------ | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#MAC Frame Type) | [Security Enabled](#Security Enabled) | [Frame Pending](#Frame Pending)                              | [AR](#AR) | [PAN ID Compression](#PAN ID Compression) | Reserved | [Sequence Number Suppression](#Sequence Number Suppression) | [IE Present](#IE Present) | [Destination Addressing Mode](#Destination/Source Addressing Mode) | [Frame Version](#Frame Version) | [Source Addressing Mode](#Destination/Source Addressing Mode) |
| ***010***                     | ***0***                               | ***0*** : Ack frame is being sent in response to either a Data frame or another type of MAC command<br />***1*** : TODO | ***0***   | ***0***                                   | ***0***  | ***0***                                                     | ***0***                   | ***0***                                                      | ***00/01***                     | ***00***                                                     |

#### 2.3.2 Enh-Ack frame format

*<font color=red>Frame Version=0b10</font>*

TODO

### 2.4 MAC commands frame

![image-20210712195659704](/home/zhoushuai/.config/Typora/typora-user-images/image-20210712195659704.png)

#### Command Type

| Command ID      | Command name                                                 | RFD-TX  | RFD-RX  |
| --------------- | ------------------------------------------------------------ | ------- | ------- |
| ***0x01***      | [Association Request command](#Association Request)          | &radic; |         |
| ***0x02***      | [Association Response command](#Association Response command) |         | &radic; |
| ***0x03***      | Disassociation Notification command                          | &radic; | &radic; |
| ***0x04***      | [Data Request command](#Data Request)                        | &radic; |         |
| ***0x05***      | PAN ID Conflict Notification command                         | &radic; |         |
| ***0x06***      | Orphan Notification command                                  | &radic; |         |
| ***0x07***      | [Beacon Request command](#Beacon Request)                    |         |         |
| ***0x08***      | Coordinator realignment command                              |         | &radic; |
| ***0x09***      | GTS request command                                          |         |         |
| ***0x0a***      | TRLE Management Request command                              |         |         |
| ***0x0b***      | TRLE Management Response command                             |         |         |
| ***0x0c–0x12*** | Reserved                                                     |         |         |
| ***0x13***      | DSME Association Request command                             |         |         |
| ***0x14***      | DSME Association Response command                            |         |         |



#### 2.4.1 <span id="Association Request">Association Request</span>

<font color=red>All devices, except for RFD-RX and RFD-TX devices, shall be capable of transmitting this command</font>

**Frame structure**

| Octets: 2                                           | 0/1             | 0/2                                  | 0/2/8                                 | 0/2                                                          | 0/8                                                          | variable                  | variable   | variable    | 1          | 1                                                            | 2/4  |
| --------------------------------------------------- | --------------- | ------------------------------------ | ------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------- | ---------- | ----------- | ---------- | ------------------------------------------------------------ | ---- |
| Frame Control                                       | Sequence Number | Destination PAN ID                   | Destination Address                   | Source PAN ID                                                | Source Address                                               | Auxiliary Security Header | Header IEs | Payload IEs | Command ID | Content                                                      | FCS  |
| [Frame Control](#Association Request-Frame Control) |                 | = ***Beacon frame - Source PAN ID*** | = ***Beacon frame - Source Address*** | = ***NONE*** : Frame Version=10<br />= ***0xffff*** (broadcast PAN ID) | = ***NONE*** : Frame Version=10<br />= ***macExtendedAddress*** (8 bytes) |                           |            |             | ***0x01*** | [Capability Information](#Association Request-Capability Information) |      |

* **<span id="Association Request-Frame Control">Frame Control</span>**

| Bits:0-2                      | 3                                     | 4                               | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------- | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#MAC Frame Type) | [Security Enabled](#Security Enabled) | [Frame Pending](#Frame Pending) | [AR](#AR) | [PAN ID Compression](#PAN ID Compression) | Reserved | [Sequence Number Suppression](#Sequence Number Suppression) | [IE Present](#IE Present) | [Destination Addressing Mode](#Destination/Source Addressing Mode) | [Frame Version](#Frame Version) | [Source Addressing Mode](#Destination/Source Addressing Mode) |
| ***011***                     |                                       | ***0***                         | ***0***   |                                           |          |                                                             |                           | = ***beacon frame-Frame Control - Source Addressing Mode***  | ***00/01/10***                  | ***11***                                                     |

* **<span id="Association Request-Capability Information">Capability Information</span>**

| Bits: 0  | 1                                                           | 2                                                            | 3                                                            | 4                                                            | 5        | 6                                                            | 7                                                            |
| -------- | ----------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Reserved | Device Type                                                 | Power Source                                                 | Receiver On When Idle                                        | Association Type                                             | Reserved | Security Capability                                          | Allocate Address                                             |
| ***0***  | ***1*** : device is an FFD<br />***0*** :  device is an RFD | ***1*** : the device is receiving power from the alternating current mains.(由交流电供电)<br />***0*** : otherwise | ***1*** :  the device does not disable its receiver to conserve power during idle periods(设备空闲期间不关闭接收)<br />***0*** : otherwise | ***1*** :  device requests fast association<br />***0*** : otherwise | ***0***  | ***1*** : device is capable of sending and receiving cryptographically protected MAC frames<br />***0*** : otherwise | ***1*** : device wishes the coordinator to allocate a short address<br />***0*** : otherwise |

#### 2.4.2 <span id="Association Response">Association Response</span>

<font color=red>This command shall only be sent by the PAN coordinator or coordinator to a device that is currently trying
to associate.All devices, except for RFD-RX and RFD-TX devices, shall be capable of receiving this command.</font>

**Frame structure**

| Octets: 2                                                  | 0/1             | 0/2                         | 0/2/8                                                   | 0             | 0/8                                                          | variable                  | variable   | variable    | 1          | 3                                                          | 2/4  |
| ---------------------------------------------------------- | --------------- | --------------------------- | ------------------------------------------------------- | ------------- | ------------------------------------------------------------ | ------------------------- | ---------- | ----------- | ---------- | ---------------------------------------------------------- | ---- |
| Frame Control                                              | Sequence Number | Destination PAN ID          | Destination Address                                     | Source PAN ID | Source Address                                               | Auxiliary Security Header | Header IEs | Payload IEs | Command ID | Content                                                    | FCS  |
| [***Frame Control***](#Association Response-Frame Control) |                 | [***macPanId***](#macPanId) | [***macExtendedAddress***](#macExtendedAddress)(device) | ***NONE***    | [***macExtendedAddress***](#macExtendedAddress)(coordinator) |                           |            |             | ***0x02*** | [***Content field***](#Association Response-Content field) |      |

* **<span id="Association Response-Frame Control">Frame Control</span>**

| Bits    | 0-2                           | 3                                     | 4                               | 5         | 6                                               | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ------- | ----------------------------- | ------------------------------------- | ------------------------------- | --------- | ----------------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| **des** | [Frame Type](#MAC Frame Type) | [Security Enabled](#Security Enabled) | [Frame Pending](#Frame Pending) | [AR](#AR) | [PAN ID Compression](#PAN ID Compression)       | Reserved | [Sequence Number Suppression](#Sequence Number Suppression) | [IE Present](#IE Present) | [Destination Addressing Mode](#Destination/Source Addressing Mode) | [Frame Version](#Frame Version) | [Source Addressing Mode](#Destination/Source Addressing Mode) |
| **val** | ***011***                     | ***0/1***                             | ***0***                         | ***1***   | [***PAN ID Compression***](#PAN ID Compression) | ***0***  | ***0***                                                     | ***0***                   | ***11***                                                     | ***00/01/10***                  | ***11***                                                     |

* **<span id="Association Response-Content field">Content field</span>**

  | Octets  | 2                                                            | 1                                               |
  | ------- | ------------------------------------------------------------ | ----------------------------------------------- |
  | **des** | Short Address                                                | Association Status                              |
  | **val** | = ***0xffff*** : coordinator was not able to associate the device to its PAN<br />= ***0xfffe*** :  device has been successfully associated with a PAN but has not been allocated a short address. In this case, the device shall communicate on the PAN using only its extended address<br />= ***others*** :  device may use in its communications on the PAN until it is disassociated. | [***Association Status***](#Association Status) |

  

#### 2.4.4 <span id="Data Request">Data Request</span>

<font color=red>All devices, except for RFD-TX devices, shall be capable of transmitting this command</font>

##### type

| type | description                                                  |
| ---- | ------------------------------------------------------------ |
| 1    | [response to the receipt of a Beacon frame](#type1)          |
| 2    | [triggered by the reception of an MLME-POLL.request primitive](#type2) |
| 3    | [following the acknowledgment to an Association Request command](#type3) |

##### 2.4.4.1 <span id="type1">type1</span>

**Frame structure**

| Octets: 2                                    | 0/1             | 0/2                             | 0/2/8                                  | 0/2           | 0/8            | variable                  | variable   | variable    | 1          | 2/4  |
| -------------------------------------------- | --------------- | ------------------------------- | -------------------------------------- | ------------- | -------------- | ------------------------- | ---------- | ----------- | ---------- | ---- |
| Frame Control                                | Sequence Number | Destination PAN ID              | Destination Address                    | Source PAN ID | Source Address | Auxiliary Security Header | Header IEs | Payload IEs | Command ID | FCS  |
| [Frame Control](#Data Request-Frame Control) |                 | ***0xffff*** (broadcast PAN ID) | ***0xffff*** (broadcast short address) |               |                |                           |            |             | ***0x04*** |      |

* **<span id="Data Request-Frame Control">Frame Control</span>**

| Bits:0-2                      | 3                                     | 4                               | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------- | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#MAC Frame Type) | [Security Enabled](#Security Enabled) | [Frame Pending](#Frame Pending) | [AR](#AR) | [PAN ID Compression](#PAN ID Compression) | Reserved | [Sequence Number Suppression](#Sequence Number Suppression) | [IE Present](#IE Present) | [Destination Addressing Mode](#Destination/Source Addressing Mode) | [Frame Version](#Frame Version) | [Source Addressing Mode](#Destination/Source Addressing Mode) |
| ***011***                     | ***0***                               | ***0***                         | ***0***   |                                           |          |                                                             |                           | ***10***                                                     | ***00/01/10***                  | ***00***                                                     |

##### 2.4.4.2 <span id="type2">type2</span>

##### 2.4.4.3 <span id="type3">type3</span>

**Frame structure**

| Octets: 2                                          | 1               | 2                           | 2/8                                                          | 0/2           | 8                                               | variable                  | variable   | variable    | 1          | 2/4  |
| -------------------------------------------------- | --------------- | --------------------------- | ------------------------------------------------------------ | ------------- | ----------------------------------------------- | ------------------------- | ---------- | ----------- | ---------- | ---- |
| Frame Control                                      | Sequence Number | Destination PAN ID          | Destination Address                                          | Source PAN ID | Source Address                                  | Auxiliary Security Header | Header IEs | Payload IEs | Command ID | FCS  |
| [Frame Control](#Data Request type3-Frame Control) |                 | [***macPanId***](#macPanId) | = ***[macCoordExtendedAddress](#macCoordExtendedAddress)*** : Destination Addressing Mode=11<br />= [***macCoordShortAddress***](#macCoordShortAddress) : Destination Addressing Mode=10 |               | [***macExtendedAddress***](#macExtendedAddress) |                           |            |             | ***0x04*** |      |

* **<span id="Data Request type3-Frame Control">Frame Control</span>**

| Bits:0-2                      | 3                                     | 4                               | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------- | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#MAC Frame Type) | [Security Enabled](#Security Enabled) | [Frame Pending](#Frame Pending) | [AR](#AR) | [PAN ID Compression](#PAN ID Compression) | Reserved | [Sequence Number Suppression](#Sequence Number Suppression) | [IE Present](#IE Present) | [Destination Addressing Mode](#Destination/Source Addressing Mode) | [Frame Version](#Frame Version) | [Source Addressing Mode](#Destination/Source Addressing Mode) |
| ***011***                     |                                       | ***0***                         | ***1***   |                                           | ***0***  |                                                             |                           | = ***11*** : [*macCoordShortAddress*](#macCoordShortAddress)==*0xfffe*<br />= ***10*** : otherwise | ***00/01/10***                  | ***11***                                                     |

#### 2.4.7 <span id="Beacon Request">Beacon Request</span>

<font color=red>This command is optional for an RFD.</font>

**Frame structure**

| Octets: 2                                      | 0/1             | 0/2                             | 0/2/8                                  | 0/2           | 0/8            | variable                  | variable   | variable    | 1          | 2/4  |
| ---------------------------------------------- | --------------- | ------------------------------- | -------------------------------------- | ------------- | -------------- | ------------------------- | ---------- | ----------- | ---------- | ---- |
| Frame Control                                  | Sequence Number | Destination PAN ID              | Destination Address                    | Source PAN ID | Source Address | Auxiliary Security Header | Header IEs | Payload IEs | Command ID | FCS  |
| [Frame Control](#Beacon Request-Frame Control) |                 | ***0xffff*** (broadcast PAN ID) | ***0xffff*** (broadcast short address) |               |                |                           |            |             | ***0x07*** |      |

* **<span id="Beacon Request-Frame Control">Frame Control</span>**

| Bits:0-2                      | 3                                     | 4                               | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------- | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#MAC Frame Type) | [Security Enabled](#Security Enabled) | [Frame Pending](#Frame Pending) | [AR](#AR) | [PAN ID Compression](#PAN ID Compression) | Reserved | [Sequence Number Suppression](#Sequence Number Suppression) | [IE Present](#IE Present) | [Destination Addressing Mode](#Destination/Source Addressing Mode) | [Frame Version](#Frame Version) | [Source Addressing Mode](#Destination/Source Addressing Mode) |
| ***011***                     | ***0***                               | ***0***                         | ***0***   |                                           |          |                                                             |                           | ***10***                                                     | ***00/01/10***                  | ***00***                                                     |

# 