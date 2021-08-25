[toc]

> Reference
> HTML特殊符号：https://blog.csdn.net/html5_/article/details/21639475
> zigbee协议概述:https://notes.leconiot.com/zigbee_protocol_overview.html
> Tables Generator: https://www.tablesgenerator.com/

# MAC

## 1. MAC帧格式

![image-20210714104651444](/home/zhoushuai/.config/Typora/typora-user-images/image-20210714104651444.png)

| Octets  | 1/2                                 | 0/1             | 0/2                                           | 0/2/8                                           | 0/2           | 0/2/8          | variable                  | variable                      | variable                        | variable      | 2/4  |
| ------- | ----------------------------------- | --------------- | --------------------------------------------- | ----------------------------------------------- | ------------- | -------------- | ------------------------- | ----------------------------- | ------------------------------- | ------------- | ---- |
| **Des** | [Frame Control](#MAC Frame Control) | Sequence Number | [Destination PAN ID](#MAC Destination PAN ID) | [Destination Address](#MAC Destination Address) | Source PAN ID | Source Address | Auxiliary Security Header | [Header IEs](#MAC Header IEs) | [Payload IEs](#MAC Payload IEs) | Frame Payload | FCS  |

### 1.1 <span id="MAC Frame Control">Frame Control</span>

| Bits:0-2                      | 3                                     | 4                               | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------- | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#MAC Frame Type) | [Security Enabled](#Security Enabled) | [Frame Pending](#Frame Pending) | [AR](#AR) | [PAN ID Compression](#PAN ID Compression) | Reserved | [Sequence Number Suppression](#Sequence Number Suppression) | [IE Present](#IE Present) | [Destination Addressing Mode](#Destination/Source Addressing Mode) | [Frame Version](#Frame Version) | [Source Addressing Mode](#Destination/Source Addressing Mode) |

#### 1.1.1 <span id="MAC Frame Type">Frame Type</span>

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



#### 1.1.2 <span id="Security Enabled">Security Enabled</span>

| value | description                                                  |
| ----- | ------------------------------------------------------------ |
| 1     | the frame is protected by the MAC sublayer<br />(The Auxiliary Security Header field of the MHR shall be present ) |
| 0     | otherwise                                                    |

#### 1.1.3 <span id="Frame Pending">Frame Pending</span>

| value   | description                                                  |
| ------- | ------------------------------------------------------------ |
| ***1*** | the device sending the frame has more data for the recipient, as described in 6.7.3. |
| ***0*** | otherwise                                                    |

```
The Frame Pending field shall be used only in Beacon frames or frames transmitted either during the CAP by devices operating on a beacon-enabled PAN or at any time by devices operating on a nonbeacon-enabled PAN.
```

#### 1.1.4 <span id="AR">AR</span>

| value | description                                  |
| ----- | -------------------------------------------- |
| 1     | the recipient device shall send an Ack frame |
| 0     | otherwise                                    |

#### 1.1.5 <span id="PAN ID Compression">PAN ID Compression</span> 

##### 1.1.5.1 Frame Version==0b00/0b01

* either the destination or the source addressing information is present

| value | description                                                  |
| ----- | ------------------------------------------------------------ |
| 0     | the PAN ID field of the single address shall be included in the transmitted frame |

* both destination and the source addressing information is present

| value | description                                                  |
| ----- | ------------------------------------------------------------ |
| 0     | the destination and source PAN identifiers are different (both Destination PAN ID field and Source PAN ID fields shall be included in the transmitted frame) |
| 1     | the destination and source PAN identifiers are identical (the Source PAN ID field shall be omitted from the transmitted frame) |

##### 1.1.5.2 Frame Version==0b10

![image-20210712173237527](/home/zhoushuai/.config/Typora/typora-user-images/image-20210712173237527.png)

#### 1.1.6 <span id="Sequence Number Suppression">Sequence Number Suppression</span> 

| value | condition                                              | description                                                  |
| ----- | ------------------------------------------------------ | ------------------------------------------------------------ |
| 0     | * Frame Version field == ***0b00/0b01***<br />* others | the Sequence Number field is present                         |
| 1     |                                                        | the Sequence Number field in the frame is suppressed, and the sequence number shall be omitted |

#### 1.1.7 <span id="IE Present">IE Present</span>

#### 1.1.8 <span id="Destination/Source Addressing Mode">Destination/Source Addressing Mode</span> 

![image-20210712173837286](/home/zhoushuai/.config/Typora/typora-user-images/image-20210712173837286.png)

#### 1.1.9 <span id="Frame Version">Frame Version</span>

![image-20210712164029999](/home/zhoushuai/.config/Typora/typora-user-images/image-20210712164029999.png)

### 1.3 <span id="MAC Destination PAN ID">Destination PAN ID</span>

| Value                             | Option                                                       |
| --------------------------------- | ------------------------------------------------------------ |
| ***NONE***                        | [Destination Addressing Mode](#Destination/Source Addressing Mode) == ***00*** |
| *unique PAN ID*                   | [Destination Addressing Mode](#Destination/Source Addressing Mode) == ***10/11*** |
| ***0xffff*** (broadcast address ) | [Destination Addressing Mode](#Destination/Source Addressing Mode) == ***10/11*** |

### 1.4 <span id="MAC Destination Address">Destination Address</span>

| Value                                                   | Option                                                       |
| ------------------------------------------------------- | ------------------------------------------------------------ |
| ***NONE***                                              | [Destination Addressing Mode](#Destination/Source Addressing Mode) == ***00*** |
| ***short address***                                     | [Destination Addressing Mode](#Destination/Source Addressing Mode) == ***10*** |
| ***extended address***                                  | [Destination Addressing Mode](#Destination/Source Addressing Mode) == ***11*** |
| ***0xffff/0xffff ffff ffff ffff*** (broadcast address ) | [Destination Addressing Mode](#Destination/Source Addressing Mode) == ***10/11*** |

### 1.8 <span id="MAC IEs">IEs</span>

![image-20210719094910470](/home/zhoushuai/.config/Typora/typora-user-images/image-20210719094910470.png)

<font color=red>Header IEs属于Header，不需要加密。Payload IEs属于payload，可能需要加密。</font>



#### 1.8.1 <span id="MAC Header IEs">Header IEs</span>

##### format

|                   Bits: $0 - 6$                    |                $7 - 1 4$                 |   $1 5$   | Octets: $0 - 1 2 7$ |
| :------------------------------------------------: | :--------------------------------------: | :-------: | :-----------------: |
| Length (the number of octets in the Content field) | [Element ID](#MAC Header IEs Element ID) | Type $=0$ |       Content       |

* **<span id="MAC Header IEs Element ID">Element ID</span>**

  <font color=red>&radic; -  the IE may be used in that frame. If there is not an &radic;  in the column, then the IE shall not be used in that frame</font>

  <font color=red>UL -  the layers above the MAC.</font>

  | Element ID | Name                                                 | Enhanced Beacon | Enhanced ACK | Data | Multipurpose | MAC command | Used by | Created by |
  | ---------- | ---------------------------------------------------- | --------------- | ------------ | ---- | ------------ | ----------- | ------- | ---------- |
  | ***0x2b*** | [DA IE](#MAC Header IEs DA IE) (Device Announcement) | &radic;         |              |      |              |             | UL      | UL         |

##### 1.8.1. <span id="MAC Header IEs DA IE">DA IE</span>

| Bits    | 0                                                            | 1                                                            | 2-5      | 6-15                                                         | 16-20                                                        | 21-23                                                        | variable                                                     |
| ------- | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Des** | <span id="MAC Header IEs DA IE Address Mode">Address Mode</span> | <span id="MAC Header IEs DA IE Addresses Pending">Addresses Pending</span> | Reserved | <span id="MAC Header IEs DA IE Number of Addresses">Number of Addresses</span> | <span id="MAC Header IEs DA IE Sequence Number">Sequence Number</span> | <span id="MAC Header IEs DA IE Page Number">Page Number</span> | <span id="MAC Header IEs DA IE Address List">Address List</span> |
| **Val** | = ***0*** : each address included in Address List is a short address<br />= ***1*** :  each address included in Address List is an extended address | = ***0*** :  the set of addresses to be announced is contained in a single DA IE.<br />= ***1*** :the set of neighbor addresses is to be announced in multiple Beacon frames ( indicates that this IE contains a subset of the set of neighbor addresses known by the device and more neighbor addresses are to be sent in following Beacon frames with a DA IE) |          | the number of neighbor addresses included in the Address List field of this DA IE | = ***0*** : [Addresses Pending](#MAC Header IEs DA IE Addresses Pending)== ***0***<br /> = ***x*** (the set of addresses to be announced) | = ***0*** : [Addresses Pending](#MAC Header IEs DA IE Addresses Pending)== ***0***<br />= ***1*** : for the first subset of address<br />= ***++*** : for each subsequent subset of addresses | the addresses of the device’s neighbors.                     |










#### 1.8.2 <span id="MAC Payload IEs">Payload IEs</span>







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

# NWK

> 参考zigbee specification -> chapter 3 Network Specification

## 1. <span id="NWK Frame">NWK帧格式</span>

![image-20210714105701857](/home/zhoushuai/.config/Typora/typora-user-images/image-20210714105701857.png)

| Octets  | 2                                   | 2                                               | 2                                     | 1                     | 1                                       | 0/8                                                       | 0/8                                             | 0/1                                         | Variable              | Variable      |
| ------- | ----------------------------------- | ----------------------------------------------- | ------------------------------------- | --------------------- | --------------------------------------- | --------------------------------------------------------- | ----------------------------------------------- | ------------------------------------------- | --------------------- | ------------- |
| **Des** | [Frame Control](#NWK Frame Control) | [Destination Address](#NWK Destination Address) | [Source Address](#NWK Source Address) | [Radius](#NWK Radius) | [Sequence number](#NWK Sequence Number) | [Destination IEEE Address](#NWK Destination IEEE Address) | [Source IEEE Address](#NWK Source IEEE Address) | [Multicast Control](#NWK Multicast Control) | Source Route Subframe | Frame Payload |

### 1.1 <span id="NWK Frame Control">Frame Control</span>

| Bits    |             0 - 1             |                   2 - 5                   |                 6 - 7                 |                    $\mathbf{8}$                     |              $\mathbf{9}$               |          $\mathbf{1 0}$           |                        $\mathbf{1 1}$                        |                        $\mathbf{1 2}$                        |                  $\mathbf{1 3}$                   | $\mathbf{1 4 - 1 5}$ |
| ------- | :---------------------------: | :---------------------------------------: | :-----------------------------------: | :-------------------------------------------------: | :-------------------------------------: | :-------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: | :-----------------------------------------------: | :------------------: |
| **Des** | [Frame type](#NWK Frame Type) | [Protocol version](#NWK Protocol version) | [Discover route](#NWK Discover route) | [Multicast flag](#NWK Frame Control-Multicast flag) | [Security](#NWK Frame Control-Security) | [Source Route](#NWK Source Route) | [Destination IEEE Address](#NWK Frame Control-Destination IEEE Address) | [Source IEEE Address](#NWK Frame Control-Source IEEE Address) | [End Device Initiator](#NWK End Device Initiator) |       Reserved       |

#### 1.1.1 <span id="NWK Frame Type">Frame Type</span>

| Value    | Frame Type Name                   |
| -------- | --------------------------------- |
| ***00*** | [Data](#NWK Data Frame)           |
| ***01*** | [NWK Command](#NWK Command Frame) |
| ***10*** | Reserved                          |
| ***11*** | Inter-PAN                         |

#### 1.1.2 <span id="NWK Protocol version">Protocol version</span>

= [***nwkcProtocolVersion***](#nwkcProtocolVersion)

#### 1.1.3 <span id="NWK Discover route">Discover route</span>

<font color=red>For NWK layer command frames, the discover route sub-field shall be set to 0x00 indicating suppression of route 
discovery.</font>

![image-20210714152912703](/home/zhoushuai/.config/Typora/typora-user-images/image-20210714152912703.png)

#### 1.1.4 <span id="NWK Frame Control-Multicast flag">Multicast flag</span>

| Value   | Option            |
| ------- | ----------------- |
| ***0*** | unicast/broadcast |
| ***1*** | multicast         |

#### 1.1.5 <span id="NWK Frame Control-Security">Security</span>

| Value   | Option                                                       |
| ------- | ------------------------------------------------------------ |
| ***0*** | security for this frame is implemented at another layer or disabled entirely |
| ***1*** | the frame is to have NWK security operations enabled         |

<font color=red>when Security==***1***,  the frame is to have NWK security operations enabled, NWK frame refers to [Secured NPDU Frame](#NWK Secured NPDU Frame).</font>

#### 1.1.6 <span id="NWK Source Route">Source Route</span>

| Value   | Description                                        |
| ------- | -------------------------------------------------- |
| ***0*** | source route subframe is present in the NWK header |
| ***1*** | source route subframe is not present               |

#### 1.1.7 <span id="NWK Frame Control-Destination IEEE Address">Destination IEEE Address</span>

| Value   | Description                                                  |
| ------- | ------------------------------------------------------------ |
| ***0*** | Broadcast/Multicast/others                                   |
| ***1*** | Unicast && the NWK header is to include the full IEEE address of the destination. |

#### 1.1.8 <span id="NWK Frame Control-Source IEEE Address">Source IEEE Address</span>

| Value   | Description                                                  |
| ------- | ------------------------------------------------------------ |
| ***0*** | otherwise                                                    |
| ***1*** | the NWK header is to include the full IEEE address of the source device |

#### 1.1.9 <span id="NWK End Device Initiator">End Device Initiator</span>

| Value | Description                                                  |
| ----- | ------------------------------------------------------------ |
| 0     | otherwise                                                    |
| 1     | the source of the message is an end device and [***nwkParentInformation***](#nwkParentInformation) &ne; ***0*** |

### 1.2 <span id="NWK Destination Address">Destination Address</span>

| Value(Octets: 2)                                             | Option                                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [***macShortAddress***](#macShortAddress) (destination device) / [***Broadcast Addresses***](#Broadcast Addresses) | [***Multicast flag***](#NWK Frame Control-Multicast flag) == ***0*** |
| Group ID of the destination multicast group                  | [***Multicast flag***](#NWK Frame Control-Multicast flag) == ***1*** |

### 1.3 <span id="NWK Source Address"> Source Address</span>

= [***macShortAddress***](#macShortAddress)

### 1.4 <span id="NWK Radius">  Radius</span>

 specifies the range of a radius-limited transmission. The field shall be decremented by 1 by each receiving device.

<font color=red>***Note*** : 网络层最大传输节点数</font>

### 1.5 <span id="NWK Sequence Number">  Sequence Number</span>

shall be incremented by 1 with each new frame transmitted.

### 1.6<span id="NWK Destination IEEE Address">  Destination IEEE Address</span>

| Value(Octets: 0/8)                                           | Option                                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [***macExtendedAddress***](#macExtendedAddress) (destination device) | otherwise                                                    |
| ***NONE***                                                   | [***Destination Address***](#NWK Destination Address) == broadcast/multicast address |

### 1.7 <span id="NWK Source IEEE Address">Source IEEE Address</span>

### 1.8 <span id="NWK Multicast Control">Multicast Control</span>

| Value(Octets: 0/1)                                           | Option                                      |
| ------------------------------------------------------------ | ------------------------------------------- |
| ***NONE***                                                   | ***[Multicast flag](#NWK Allowable) == 0*** |
| ***[Multicast Control Format](#NWK Multicast Control Format)*** | ***[Multicast flag](#NWK Allowable) == 1*** |

* **<span id="NWK Multicast Control Format">Multicast Control Format</span>**

| Bits    | 0-1            | 2-4             | 5-7                |
| ------- | -------------- | --------------- | ------------------ |
| **Des** | Multicast mode | NonmemberRadius | MaxNonmemberRadius |

TODO

## 2. 典型NWK帧

### 2.1 <span id="NWK Data Frame">Data Frame</span>

| Octets: 2                           | Variable       | Variable     |
| ----------------------------------- | -------------- | ------------ |
| [Frame control](#NWK Frame Control) | Routing fields | Data payload |

> <font color=red>注意</font>：当<font color=red>[NWK Frame Control-Security](#NWK Frame Control-Security)</font>使能后，Data Frame会转化为<font color=red>[Secured NPDU Frame](#NWK Secured NPDU Frame)</font>模式，此时上图中的NWK payload (  Data payload)会被加密后放入<font color=red>Secured NPDU Frame-Encrypted payload</font>位置

### 2.2 <span id="NWK Command Frame">NWK Command Frame</span>

| Octets: 2                           | Variable       | 1                                                            | Variable            |
| ----------------------------------- | -------------- | ------------------------------------------------------------ | ------------------- |
| [Frame Control](#NWK Frame Control) | Routing fields | [NWK command identifier](#NWK Command frame-command identifier) | NWK command payload |

> <font color=red>注意</font>：当<font color=red>[NWK Frame Control-Security](#NWK Frame Control-Security)</font>使能后，Command Frame会转化为<font color=red>[Secured NPDU Frame](#NWK Secured NPDU Frame)</font>模式，此时上表中的NWK payload (Command identifier + Command payload)会被加密后放入<font color=red>Secured NPDU Frame-Encrypted payload</font>位置

#### 2.2.0 <span id="NWK Command frame-command identifier">NWK command identifier</span>

==跳转内容均为NWK command payload。==

| Value            | Conmend Name                                  |
| ---------------- | --------------------------------------------- |
| ***0x01***       | Route request                                 |
| ***0x02***       | Route reply                                   |
| ***0x03***       | Network Status                                |
| ***0x04***       | Leave                                         |
| ***0x05***       | Route Record                                  |
| ***0x06***       | Rejoin request                                |
| ***0x07***       | Rejoin response                               |
| ***0x08***       | [Link Status](#NWK Command frame-Link Status) |
| ***0x09***       | Network Report                                |
| ***0x0A***       | Network Update                                |
| ***0x0B***       | End Device Timeout Request                    |
| ***0x0C***       | End Device Timeout Response                   |
| ***0x0D***       | Link Power Delta                              |
| ***0x0E～0xFF*** | Reserved                                      |



#### <span id="NWK Command frame-Link Status">2.2.8 Link Status</span>

##### <span id="NWK Command frame-Link Status-MAC Data Service Requirements">2.2.8.1  MAC Data Service Requirements</span>



##### <span id="NWK Command frame-Link Status-NWK Header Fields">2.2.8.2 NWK Header Fields</span>



##### <span id="NWK Command frame-Link Status-NWK Payload Fields">2.2.8.3 NWK Payload Fields</span>

* **format**

  | Octets: 1                                                    | Variable                                                     |
  | ------------------------------------------------------------ | ------------------------------------------------------------ |
  | [Command options](#Link Status-NWK Payload Fields-Command options) | [Link status list](#Link Status-NWK Payload Fields-Link status list) |

  * <span id="Link Status-NWK Payload Fields-Command options">**Command options**</span>

    | Bit             | 0-4                                                          | 5                                                            | 6                                                            | 7        |
    | --------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- |
    | **Name**        | Entry count                                                  | First frame                                                  | Last frame                                                   | Reserved |
    | **Description** | the number of link status entries present in the link status list |                                                              |                                                              |          |
    | **Value**       |                                                              | ***1*** : this is the first frame of the sender's link status **or** the sender's link status fits into a single frame<br /> | ***1*** : this is the last frame of the sender's link status **or** the sender's link status fits into a single frame<br /> |          |

  * <span id="Link Status-NWK Payload Fields-Link status list">**Link status list**</span>

    | Octets   | 2                        | 1                                                            |
    | -------- | ------------------------ | ------------------------------------------------------------ |
    | **Name** | Neighbor network address | [Link status](#Link Status-NWK Payload Fields-Link status list-Link status) |

    * <span id="Link Status-NWK Payload Fields-Link status list-Link status">**Link status**</span>

      | Bits            | 0-2                                                     | 3        | 4-6                                                          | 7        |
      | --------------- | ------------------------------------------------------- | -------- | ------------------------------------------------------------ | -------- |
      | **Name**        | Incoming cost                                           | Reserved | Outgoing cost                                                | Reserved |
      | **Description** | the device's estimate of the link cost for the neighbor |          | the value of the outgoing cost field from the neighbor table. |          |
      | **Value**       | ***1~7***                                               |          |                                                              |          |

    

    

    







### <span id="NWK Secured NPDU Frame">2.3 Secured NPDU Frame</span>

![image-20210720174850379](/home/zhoushuai/.config/Typora/typora-user-images/image-20210720174850379.png)

![image-20210721170329531](/home/zhoushuai/.config/Typora/typora-user-images/image-20210721170329531.png)

<font color=red>在NWK的原始帧的Frame Payload中划分出一部分作为Auxiliary
frame header和MIC，不进行加密。剩下的部分加密传输</font>

| Octets: Variable                  | 14                                                           | Variable          | Variable                               |
| --------------------------------- | ------------------------------------------------------------ | ----------------- | -------------------------------------- |
| [Original NWK header](#NWK Frame) | [Auxiliary Frame Header](#NWK Secured NPDU Frame-Auxiliary Frame Header) | Encrypted payload | Encrypted message integrity code (MIC) |

#### <span id="NWK Secured NPDU Frame-Auxiliary Frame Header"> 2.3.1 Auxiliary Frame Header</span> (Security Header)

| Octets: 1                                                    | 4             | 0/8                                                          | 0/1                                                          |
| ------------------------------------------------------------ | ------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| [Security Control](#NWK Secured NPDU Frame-Auxiliary Frame Header-Security Control) | Frame counter | [Source address](#NWK Secured NPDU Frame-Auxiliary Frame Header-Source address) | [Key sequence number](#NWK Secured NPDU Frame-Auxiliary Frame Header-Key sequence number) |

##### **<span id="NWK Secured NPDU Frame-Auxiliary Frame Header-Security Control"> 2.3.1.1 Security Control</span>**

| Bit: 0-2                                                     | 3-4                                                          | 5                                                            | 6-7      |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- |
| [Security level](#NWK Secured NPDU Frame-Auxiliary Frame Header-Security Control-Security level) | [Key identifier](#NWK Secured NPDU Frame-Auxiliary Frame Header-Security Control-Key identifier) | [Extended nonce](#NWK Secured NPDU Frame-Auxiliary Frame Header-Security Control-Extended nonce) | Reserved |

- <span id="NWK Secured NPDU Frame-Auxiliary Frame Header-Security Control-Security level">**Security level**</span>

![image-20210720190037644](/home/zhoushuai/.config/Typora/typora-user-images/image-20210720190037644.png)

- <span id="NWK Secured NPDU Frame-Auxiliary Frame Header-Security Control-Key identifier">**Key identifier**</span>

  ![image-20210720191827940](/home/zhoushuai/.config/Typora/typora-user-images/image-20210720191827940.png)

- <span id="NWK Secured NPDU Frame-Auxiliary Frame Header-Security Control-Extended nonce">**Extended nonce**</span>

| Value   | Option                                                  |
| ------- | ------------------------------------------------------- |
| ***1*** | sender address field of the auxiliary header is present |
| ***0*** | otherwise                                               |

##### **<span id="NWK Secured NPDU Frame-Auxiliary Frame Header-Source address"> 2.3.1.3 Source address</span>**

| Value                                                        | Option                                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| ***NONE***                                                   | [Extended nonce](#NWK Secured NPDU Frame-Auxiliary Frame Header-Security Control-Extended nonce) == ***0*** |
| extended 64-bit address of the device responsible for securing the frame | [Extended nonce](#NWK Secured NPDU Frame-Auxiliary Frame Header-Security Control-Extended nonce) == ***1*** |

##### **<span id="NWK Secured NPDU Frame-Auxiliary Frame Header-Key sequence number"> 2.3.1.4 Key sequence number</span>**

| Value (Octets: 0/1)                                          | Option                                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| the key sequence number of the network key used to secure the frame. | [Key identifier](#NWK Secured NPDU Frame-Auxiliary Frame Header-Security Control-Key identifier) == ***01*** |
| ***NONE***                                                   | otherwise                                                    |

---

# APS

## 1. APS帧格式

![image-20210713172125795](/home/zhoushuai/.config/Typora/typora-user-images/image-20210713172125795.png)

| Octets  | 1                                   | 0/1                                               | 0/2                                 | 0/2                                           | 0/2                                           | 0/1             | 1           | 0/Variable      | Variable                            |
| ------- | ----------------------------------- | ------------------------------------------------- | ----------------------------------- | --------------------------------------------- | --------------------------------------------- | --------------- | ----------- | --------------- | ----------------------------------- |
| **Des** | [Frame Control](#APS Frame Control) | [Destination endpoint](#APS Destination endpoint) | [Group Address](#APS Group Address) | [Cluster Identifier](#APS Cluster Identifier) | [Profile Identifier](#APS Profile Identifier) | Source Endpoint | APS Counter | Extended Header | [Frame Payload](#APS Frame Payload) |

### 1.1 <span id="APS Frame Control">Frame control</span>

| Bits    | 0-1                           | 2-3                                 | 4                               | 5                         | 6                                 | 7                                                       |
| ------- | ----------------------------- | ----------------------------------- | ------------------------------- | ------------------------- | --------------------------------- | ------------------------------------------------------- |
| **Des** | [Frame Type](#APS Frame Type) | [Delivery mode](#APS Delivery mode) | [Ack. format](#APS Ack. format) | [Security](#APS Security) | [Ack. request](#APS Ack. Request) | [Extented header present](#APS Extended Header Present) |

#### 1.1.1 <span id="APS Frame Type">Frame Type</span>

| Value | Frame Type Name                               |
| ----- | --------------------------------------------- |
| 00    | [Data](#APS Data Frame)                       |
| 01    | [Command](#APS Command Frame)                 |
| 10    | [Acknowledgement](#APS Acknowledgement Frame) |
| 11    | Inter-PAN APS                                 |

#### 1.1.2 <span id="APS Delivery mode">Delivery mode</span>

![image-20210713185319390](/home/zhoushuai/.config/Typora/typora-user-images/image-20210713185319390.png)

#### 1.1.3 <span id="APS Ack. format">Ack. format</span>

| Value   | Description                       |
| ------- | --------------------------------- |
| ***0*** | APS data frame acknowledgement    |
| ***1*** | APS command frame acknowledgement |

#### 1.1.4 <span id="APS Security">Security</span>

| Value   | Description |
| ------- | ----------- |
| ***0*** |             |
| ***1*** |             |

#### 1.1.5 <span id="APS Ack. Request">Ack. Request</span>

| Value   | Description                                                  |
| ------- | ------------------------------------------------------------ |
| ***0*** | * the recipient shall not send an acknowledgement frame back to the originator.  <br />* for all frames that are broadcast or multicast |
| ***1*** | the recipient shall construct and send an acknowledgement frame back to the originator |

#### 1.1.6 <span id="APS Extended Header Present">Extended Header Present</span>

| Value   | Description                                             |
| ------- | ------------------------------------------------------- |
| ***0*** | the extended header shall not be included in the frame. |
| ***1*** | the extended header shall be included in the frame.     |

### 1.2 <span id="APS Destination endpoint">Destination endpoint</span>

| Value (Octets: 0/1)                                          | Option                                             |
| ------------------------------------------------------------ | -------------------------------------------------- |
| ***NONE***                                                   | ***[Delivery mode](#APS Delivery mode) == 01/11*** |
| = ***0x00*** : All ZigBee device object (ZDO)<br />= ***0x01~0xfe*** : specified Destination<br />= ***0xff*** : all active endpoints (except endpoint 0x00) | ***[Delivery mode](#APS Delivery mode) == 00/10*** |

### 1.3 <span id="APS Group Address">Group Address</span> 

| Value (Octets: 0/2) | Option                                                |
| ------------------- | ----------------------------------------------------- |
| ***NONE***          | ***[Delivery mode](#APS Delivery mode) == 00/01/11*** |
| TODO                | ***[Delivery mode](#APS Delivery mode) == 11***       |

### 1.4 <span id="APS Cluster Identifier">Cluster Identifier</span> 

| Val                   | Option                                                      |
| --------------------- | ----------------------------------------------------------- |
| *[ZDP Cluster](#ZDP)* | ***[Profile Identifier](#APS Profile Identifier)==0x0000*** |
| *[ZCL Cluster](#ZCL)* | ***[Profile Identifier](#APS Profile Identifier)==others*** |

### 1.5 <span id="APS Profile Identifier">Profile Identifier</span> 

==This field shall be present only *[Frame Type](#APS Frame Type)\==00/10*==

| Val          | Des                 | Note        |
| ------------ | ------------------- | ----------- |
| ***0x0000*** | Device descriptions | [ZDP](#ZDP) |
| ***others*** | Cluster identifiers | [ZCL](#ZCL) |

### 1.9 <span id="APS Frame Payload">Frame Payload</span> 







## 2. 典型APS帧

### 2.1 <span id="APS Data Frame">Data Frame</span>

![image-20210713190745796](/home/zhoushuai/.config/Typora/typora-user-images/image-20210713190745796.png)

* **<span id="APS Data frame-Frame Control">Frame Control</span>**

| Bits    | 0-1                           | 2-3                                 | 4                               | 5                         | 6                                 | 7                                                       |
| ------- | ----------------------------- | ----------------------------------- | ------------------------------- | ------------------------- | --------------------------------- | ------------------------------------------------------- |
| **Des** | [Frame Type](#APS Frame Type) | [Delivery mode](#APS Delivery mode) | [Ack. format](#APS Ack. format) | [Security](#APS Security) | [Ack. request](#APS Ack. request) | [Extented header present](#APS Extended Header Present) |
| **Val** | ***00***                      |                                     |                                 |                           |                                   |                                                         |



### 2.2 <span id="APS Command Frame">Command Frame</span>

> 参考Zigbee specification -> 4.4 APS Layer Security

![image-20210713191508939](/home/zhoushuai/.config/Typora/typora-user-images/image-20210713191508939.png)

| Octets  | 1                                                       | 1           | 1                                                            | variable            |
| ------- | ------------------------------------------------------- | ----------- | ------------------------------------------------------------ | ------------------- |
| **val** | ***[Frame Control](#APS Command frame-Frame Control)*** | APS counter | [***APS command identifier***](#APS Command frame-command identifier) | APS command payload |

* **<span id="APS Command frame-Frame Control">Frame Control</span>**

  | Bits    | 0-1                           | 2-3                                 | 4                               | 5                         | 6                                 | 7                                                       |
  | ------- | ----------------------------- | ----------------------------------- | ------------------------------- | ------------------------- | --------------------------------- | ------------------------------------------------------- |
  | **Des** | [Frame Type](#APS Frame Type) | [Delivery mode](#APS Delivery mode) | [Ack. format](#APS Ack. format) | [Security](#APS Security) | [Ack. request](#APS Ack. request) | [Extented header present](#APS Extended Header Present) |
  | **Val** | ***01***                      | ***00/10***                         | ***0***                         | ***0/1***                 | ***0***                           | ***1***                                                 |

#### 2.2.0 **<span id="APS Command frame-command identifier">command identifier</span>**

| Value           | Conmend Identifier==跳转过去都为APS command payload部分== |
| --------------- | --------------------------------------------------------- |
| ***0x01~0x04*** | Reserved                                                  |
| ***0x05***      | [APS_CMD_TRANSPORT_KEY](#APS Transport-Key)               |
| ***0x06***      | APS_CMD_UPDATE_DEVICE                                     |
| ***0x07***      | APS_CMD_REMOVE_DEVICE                                     |
| ***0x08***      | [APS_CMD_REQUEST_KEY](#APS Command Frame-Request Key)     |
| ***0x09***      | APS_CMD_SWITCH_KEY                                        |
| ***0x0A~0x0D*** | Reserved                                                  |
| ***0x0E***      | APS_CMD_TUNNEL                                            |
| ***0x0F***      | [APS_CMD_VERIFY_KEY](#APS Command Frame-Verify Key)       |
| ***0x10***      | [APS_CMD_CONFIRM_KEY](#APS Command Frame-Confirm Key)     |

#### 2.2.1 <span id="APS Transport-Key">Transport-Key</span>

| Octets    | 1                                                   | variable                                                     |
| --------- | --------------------------------------------------- | ------------------------------------------------------------ |
| **Value** | [***StandardKeyType***](#StandardKeyType Parameter) | ***Key descriptor*** (取决于StandardKeyType的值，分为以下几种情况) |

##### <span id="APS Transport Key-Network Key">2.2.1.1 [**Network Key**](#Standard network key-Standard network key)</span>

| Octets  | 16          | 1               | 8                                                            | 8                                                            |
| ------- | ----------- | --------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Des** | key         | Sequence number | Destination address                                          | Source address                                               |
| **Val** | network key |                 | = ***all-zero string*** :  network key is sent to a broadcast address<br />= ***Extended Destination*** | =  ***0xFFFFFFFFFFFFFFFF*** :  distributed security network with no Trust Center<br />= ***Extended Source*** |

##### 2.2.1.2 <span id="APS Transport Key-Trust Center Link Key">[**Trust Center Link Key**](#Standard network key-Trust-Center link key)</span>

![image-20210714094156983](/home/zhoushuai/.config/Typora/typora-user-images/image-20210714094156983.png)

#### <span id="APS Command Frame-Request Key">2.2.5 Request Key</span>

| Octets: 1 | Key Type                                                     |
| --------- | ------------------------------------------------------------ |
| **Value** | ***0x00-0x01*** :  Reserved<br />***0x02*** : Application Link Key<br />***0x03*** : Reserved<br />***0x04*** : Trust Center Link Key<br />***0x05-0xff*** : Reserved |

#### <span id="APS Command Frame-Verify Key">2.2.7 Verify Key</span>

| Octets    | 1                                                   | 8              | 16                              |
| --------- | --------------------------------------------------- | -------------- | ------------------------------- |
| **Value** | [***StandardKeyType***](#StandardKeyType Parameter) | Source address | Initiator Verify-Key Hash Value |



#### <span id="APS Command Frame-Confirm Key">2.2.8 Confirm Key</span>

| Octets    | 1                                  | 1                                                   | 8                   |
| --------- | ---------------------------------- | --------------------------------------------------- | ------------------- |
| **Value** | ***[Status](#APS Status Values)*** | [***StandardKeyType***](#StandardKeyType Parameter) | Destination address |



### 2.3  <span id="APS Acknowledgement Frame">Acknowledgement Frame</span>

![image-20210817145203662](/home/zhoushuai/.config/Typora/typora-user-images/image-20210817145203662.png)

| Octets    | 1                                     | 0/1                                                          | 0/2                                                          | 0/2                                                          | 0/1                                                          | 1                                                            | 0/Variable        |
| --------- | ------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ----------------- |
| **Name**  | *[Frame Control](#APS Frame Control)* | *[Destination endpoint](#APS Destination endpoint)*          | *[Cluster Identifier](#APS Cluster Identifier)*              | *[Profile Identifier](#APS Profile Identifier)*              | *Source Endpoint*                                            | *APS Counter*                                                | *Extended Header* |
| **Value** |                                       | = ***NONE*** : [Frame Control-Ack. format](#APS Ack. format)***==1***<br />= [***default value***](#APS Acknowledgement Frame-default value) : otherwise | = ***NONE*** : [Frame Control-Ack. format](#APS Ack. format)***==1***<br />= [***default value***](#APS Acknowledgement Frame-default value) : otherwise | = ***NONE*** : [Frame Control-Ack. format](#APS Ack. format)***==1***<br />= [***default value***](#APS Acknowledgement Frame-default value) : otherwise | = ***NONE*** : [Frame Control-Ack. format](#APS Ack. format)***==1***<br />= [***default value***](#APS Acknowledgement Frame-default value) : otherwise | [***default value***](#APS Acknowledgement Frame-default value) |                   |

<span id="APS Acknowledgement Frame-default value"> default value</span> : <font color=red>the same values as in the frame to which this frame is an acknowledgement.</font>

<font color=red>NOTE : 和要相应的APS帧的对应位保持一致</font>

---

# <span id="ZDP">ZDP</span>

>参考zigbee specification -> 2.4 The ZigBee Device Profile

==All ZDP commands shall be transmitted via the <font color=red>APS data service</font> and shall be formatted according to the ZDP frame structure==

<font color=red>note: ZDP是[APS Data Frame](#APS Data Frame)的Payload部分</font>

## 1. ZDP帧格式

| Octets:1                                                     | Variable                                  |
| ------------------------------------------------------------ | ----------------------------------------- |
| [Transaction sequence number](#ZDP Transaction sequence number) | [Transaction data](#ZDP Transaction data) |

### <span id="ZDP Transaction sequence number">1.1 Transaction sequence number</span>

If a device sends a ZDP request command that [requires a response](#), the target device shall respond with the relevant ZDP response command and include the transaction sequence number contained in the original request command.

<font color=red>NOTE: 同一类型的ZDP帧sequence number不变，当target收到需要回应的ZDP包，sequence number相应位和接收的一样。</font>

### <span id="ZDP Transaction data">1.2 Transaction data</span>

The transaction data field has a variable length and contains the data for the individual ZDP transaction.

<font color=red>NOTE: 根据APS不同的[Cluster Identifier](#APS Cluster Identifier)，有不同的Transaction data格式。</font>具体查看[典型ZDP帧](#典型ZDP帧)。

## <span id="典型ZDP帧">2. 典型ZDP帧</span>

==跳转内容均为[Transaction data](#ZDP Transaction data)。图中，M表示"MUST"，O表示"OPTION"==

| Cluster ID   | Services                                                     | Type                                                         | Client Transmission | Server Processing |
| ------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------- | ----------------- |
| ***0x0000*** | NWK_addr_req                                                 | [Device and Service Discovery Client Services](#ZDP Client Services-Device and Service Discovery) |                     |                   |
|              | IEEE_addr_req                                                |                                                              |                     |                   |
| ***0x0002*** | [Node_Desc_req](#ZDP Client Services-Device and Service Discovery-Node_Desc_req) |                                                              | M                   | M                 |
|              | Power_Desc_req                                               |                                                              |                     |                   |
|              | Simple_Desc_req                                              |                                                              |                     |                   |
|              | Active_EP_req                                                |                                                              |                     |                   |
| ***0x0006*** | [Match_Desc_req](#ZDP Client Services-Device and Service Discovery-Match_Desc_req) |                                                              | O                   | M                 |
|              | Complex_Desc_req                                             |                                                              |                     |                   |
|              | User_Desc_req                                                |                                                              |                     |                   |
|              |                                                              |                                                              |                     |                   |
|              |                                                              |                                                              |                     |                   |
| ***0x0013*** | [Device_annce](#ZDP Client Services-Device and Service Discovery-Device_annce) |                                                              | O                   | M                 |
|              |                                                              |                                                              |                     |                   |
|              |                                                              |                                                              |                     |                   |
| ***0x0036*** | [Mgmt_Permit_Joining_req](#ZDP Client Services-Network Management-Mgmt_Permit_Joining_req) | [Network Management Client Services](#ZDP Client Services-Network Management) | O                   | M                 |
|              |                                                              |                                                              |                     |                   |
| ***0x8002*** | [Node_Desc_rsp](#ZDP Server Services-Device and Service Discovery-Node_Desc_rsp) | [Device and Service Discovery Server Services](#ZDP Server Services-Device and Service Discovery) |                     | M                 |

### 2.1 Client Services

#### <span id="ZDP Client Services-Device and Service Discovery">2.1.1 Device and Service Discovery</span>



##### <span id="ZDP Client Services-Device and Service Discovery-Node_Desc_req">2.1.1.3 Node_Desc_req</span>

* **format**

  | Octets          | 2                           |
  | --------------- | --------------------------- |
  | **Name**        | ***NWKAddrOfInterest***     |
  | **Type**        | Device Address              |
  | **Valid Range** | 16-bit NWK address          |
  | **Description** | NWK address for the request |

* **description**

  The Node_Desc_req command is generated from <font color=red>a local device wishing to inquire as to the node descriptor of a remote device</font>. This command shall be unicast either to the remote device itself or to an alternative device that contains the discovery information of the remote device.

* **Receipt**

  Upon receipt of this command, the recipient device shall process the command and generate a [Node_Desc_rsp command](#ZDP Server Services-Device and Service Discovery-Node_Desc_rsp) in response.

##### <span id="ZDP Client Services-Device and Service Discovery-Match_Desc_req">2.1.1.7 Match_Desc_req</span>

| Octets          | 2                            | 2                                                   | 1                                                            | Variable                                                     | 1                                                            | Variable                                                     |
| --------------- | ---------------------------- | --------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Name**        | *NWKAddrOfInterest*          | *ProfileID*                                         | *NumInClusters*                                              | *InClusterList*                                              | *NumOutClusters*                                             | *OutClusterList*                                             |
| **Type**        | Device Address               | Integer                                             | Integer                                                      |                                                              | Integer                                                      |                                                              |
| **Valid Range** | ***16-bit NWK address***     | ***0x0000~0xffff***                                 | ***0x00~0xff***                                              | ***2 *NumInClusters(bytes)***                                | ***0x00~0xff***                                              | ***2*NumOutClusters(bytes)***                                |
| **Description** | NWK address for the request. | ==MYQ==Profile ID to be matched at the destination. | The number of Input Clusters provided for matching within the InClusterList | List of Input [ClusterIDs](#ZCL Cluster List) to be used for matching the InClusterList is the desired list to be matched by the Remote Device (the elements of the InClusterList are the supported output clusters of the Local Device) | The number of Output Clusters provided for matching within OutClusterList. | List of Output [ClusterIDs](#ZCL Cluster List)  to be used for matching; the OutClusterList is the desired list to be matched by the Remote Device (the elements of the OutClusterList are the supported input clusters of the Local Device). |

##### <span id="ZDP Client Services-Device and Service Discovery-Device_annce">2.1.1.11 Device_annce</span>

* **format**

| Octets          | 2                                | 8                                 | 1                                                            |
| --------------- | -------------------------------- | --------------------------------- | ------------------------------------------------------------ |
| **Name**        | ***NWK Addr***                   | ***IEEEAddr***                    | ***Capability***                                             |
| **Type**        | Device Address                   | Device Address                    | Bitmap                                                       |
| **Valid Range** | 16-bit NWK address               | 64-bit IEEE address               | [MAC capability flags](#ZigBee Descriptors-Node-MAC capability flags) |
| **Description** | NWK address for the Local Device | IEEE address for the Local Device | Capability of the local device                               |

* **description**

  The Device_annce is provided to enable ZigBee devices on the network to <font color=red>notify other ZigBee devices that the device has joined or re-joined the network</font>, identifying the device’s 64-bit IEEE address and new 16-bit NWK address, and <font color=red>informing the Remote Devices of the capability of the ZigBee device. </font>

* **invoke**

  This command shall be invoked for all ZigBee end devices upon join or rejoin. This command may also be invoked by ZigBee routers upon join or rejoin as part of NWK address conflict resolution. <font color=red>The destination addressing on this primitive is broadcast to all devices</font> for which [macRxOnWhenIdle](#macRxOnWhenIdle) = TRUE

* **Receipt**

  Upon receipt, the Remote Device shall use the IEEEAddr in the message to find a match with any other IEEE address held in the Remote Device. If a match is detected, the Remote Device shall update the nwkAddressMap attribute of the NIB with the updated NWKAddr corresponding to the IEEEAddr received. 
  The Remote Device shall also use the NWKAddr in the message to find a match with any other 16-bit NWK address held in the Remote Device, even if the IEEEAddr field in the message carries the value of 0xffffffffffffffff. If a match is detected for a device with an IEEE address other than that indicated in the IEEEAddr field received, then this entry shall be marked as not having a known valid 16-bit NWK address.



#### <span id="ZDP Client Services-Network Management">2.1.3 Network Management</span>



##### <span id="ZDP Client Services-Network Management-Mgmt_Permit_Joining_req">2.1.3.7 Mgmt_Permit_Joining_req</span>

> Only devices that are either the <font color=red>ZigBee coordinator</font> or a <font color=red>ZigBee router</font> shall attempt to permit devices to join the network.

* **format**

  | Octets          | 1                                       | 1                                                            |
  | --------------- | --------------------------------------- | ------------------------------------------------------------ |
  | **Name**        | ***PermitDuration***                    | ***TC_Significance***                                        |
  | **Type**        | Integer                                 | Boolean Integer                                              |
  | **Valid Range** | ***0x00-0xfe***                         | ***0x01***                                                   |
  | **Description** | The status of the Node_Desc_req command | This field shall always have a value of 1, indicating a request to change the Trust Center policy. If a frame is received with a value of 0, it shall be treated as having a value of 1. |

* **description**

  * ***PermitDuration*** == ***0x00*** : the NLME sets the MAC PIB attribute [*macAssociationPermit*](#macAssociationPermit) to ***FALSE*** . 
  * ***PermitDuration*** = ***0xff*** : the NLME sets [*macAssociationPermit*](#macAssociationPermit)  to ***TRUE***.
  * ***PermitDuration*** = ***0x01~0xfe*** : the NLME sets [*macAssociationPermit*](#macAssociationPermit) to ***TRUE***. Following the receipt of the MLME-SET.confirm primitive, the NLME starts a timer to expire after ***PermitDuration*** seconds. The NLME shall then start a timer to expire after the specified duration. On expiration of this timer, the NLME shall set the [*macAssociationPermit*](#macAssociationPermit) to ***FALSE.***

* **invoke**

  The Mgmt_Permit_Joining_req is generated from a Local Device requesting that a remote device or devices allow or disallow association.The Mgmt_Permit_Joining_req is generated by a management application or commissioning tool which directs the request to a remote device(s) where the <font color=red>NLME-PERMIT-JOINING.request</font> is executed using the ***PermitDuration*** parameter supplied by Mgmt_Permit_Joining_req.

* **Receipt**



### 2.2 Server Services

#### <span id="ZDP Server Services-Device and Service Discovery">2.2.1 Device and Service Discovery</span>



##### <span id="ZDP Server Services-Device and Service Discovery-Node_Desc_rsp">2.2.1.3 Node_Desc_rsp</span>

<font color=red>response to a [Node_Desc_req](#ZDP Client Services-Device and Service Discovery-Node_Desc_req) directed to the remote device</font>. 

| Octets          | 1                                                            | 2                            | Variable                                                     |
| --------------- | ------------------------------------------------------------ | ---------------------------- | ------------------------------------------------------------ |
| **Name**        | ***Status***                                                 | ***NWKAddrOfInterest***      | ***Node Descriptor***                                        |
| **Type**        | Integer                                                      | Device Address               | Node Descriptor                                              |
| **Valid Range** | [***SUCCESS***](#ZDP Enumeration Description-SUCCESS)<br/>[***DEVICE_NOT_FOUND***](#ZDP Enumeration Description-DEVICE_NOT_FOUND)<br/>[***INV_REQUESTTYPE***](#ZDP Enumeration Description-INV_REQUESTTYPE)<br/>[***NO_DESCRIPTOR***](#ZDP Enumeration Description-NO_DESCRIPTOR) | 16-bit NWK address           | = [***Node Descriptor***](#ZigBee Descriptors-Node) : ***Status==SUCCESS***<br />= ***NONE*** : otherwise |
| **Description** | The status of the Node_Desc_req command                      | NWK address for the request. |                                                              |

##### <span id="ZDP Server Services-Device and Service Discovery-Match_Desc_rsp">2.2.1.7 Match_Desc_rsp</span>

<font color=red>response to a [Match_Desc_req](#ZDP Client Services-Device and Service Discovery-Match_Desc_req) directed to the remote device</font>. 

| Octets          | 1                                                            | 2                            | 1                                                            | Variable                                                  |
| --------------- | ------------------------------------------------------------ | ---------------------------- | ------------------------------------------------------------ | --------------------------------------------------------- |
| **Name**        | *Status*                                                     | *NWKAddrOfInterest*          | *Match Length*                                               | *Match List*                                              |
| **Type**        | Integer                                                      | Device Address               |                                                              |                                                           |
| **Valid Range** | [***SUCCESS***](#ZDP Enumeration Description-SUCCESS)<br/>[***DEVICE_NOT_FOUND***](#ZDP Enumeration Description-DEVICE_NOT_FOUND)<br/>[***INV_REQUESTTYPE***](#ZDP Enumeration Description-INV_REQUESTTYPE)<br/>[***NO_DESCRIPTOR***](#ZDP Enumeration Description-NO_DESCRIPTOR) | ***16-bit NWK address***     | ***0x00-0xff***                                              |                                                           |
| **Description** | The status of the Match_Desc_req command                     | NWK address for the request. | The count of endpoints on the Remote Device that match the request criteria. | List of bytes each of which represents an 8-bit endpoint. |





## 3. ZDP Enumeration Description

| Enumeration                                              | Value     | Description                                                  |
| -------------------------------------------------------- | --------- | ------------------------------------------------------------ |
| <span id="ZDP Enumeration Description-SUCCESS">***SUCCESS***</span> | 0x00      | The requested operation or transmission was completed successfully. |
| −                                                        | 0x01-0x7f | Reserved.                                                    |
| <span id="ZDP Enumeration Description-INV_REQUESTTYPE">***INV_REQUESTTYPE***</span> | 0x80      | The supplied request type was invalid.                       |
| <span id="ZDP Enumeration Description-DEVICE_NOT_FOUND">***DEVICE_NOT_FOUND***</span> | 0x81      | The requested device did not exist on a device following a child descriptor request to a parent. |
| <span id="ZDP Enumeration Description-INVALID_EP">***INVALID_EP***</span> | 0×82 | The supplied endpoint was equal to 0x00 or 0xff.             |
| <span id="ZDP Enumeration Description-NOT_ACTIVE">***NOT_ACTIVE***</span> | 0×83 | The requested endpoint is not described by a simple descriptor. |
| <span id="ZDP Enumeration Description-NOT_SUPPORTED">***NOT_SUPPORTED***</span> | 0×84 | The requested optional feature is not supported on the target device. |
| <span id="ZDP Enumeration Description-TIMEOUT">***TIMEOUT***</span> | 0×85 | A timeout has occurred with the requested operation.         |
| <span id="ZDP Enumeration Description-NO_MATCH">***NO_MATCH***</span> | 0×86 | The end device bind request was unsuccessful due to a failure to match any suitable clusters. |
| −    | 0×87 | Reserved.                                                    |
| <span id="ZDP Enumeration Description-NO_ENTRY">***NO_ENTRY***</span> | 0 x 88                                | The unbind request was unsuccessful due to the coordinator or source device not having an entry in its binding table to unbind. |
| ***NO_DESCRIPTOR***       | 0×89      | A child descriptor was not available following a discovery request to a parent. |
| ***INSUFFICIENT_SPACE***  | 0x8a | The device does not have storage space to support the requested operation. |
| ***NOT_PERMITTED***       | 0x8b | The device is not in the proper state to support the requested operation. |
| ***TABLE_FULL***          | 0x8c | The device does not have table space to support the operation. |
| ***NOT_AUTHORIZED***      | 0x8d | The device has rejected the command due to security restrictions. |
| ***DEVICE_BINDING_TABLE_FULL*** | 0x8e | The device does not have binding table space to support the operation. |
| ***INVALID_INDEX***       | 0x8f                                  | The index in the received command is out of bounds.          |
| −                | 0x90-0xff                             | Reserved.                                                    |

# <span id="ZCL">ZCL</span>

>参考Zigbee Cluster Library specification

==ZCL frames are transmitted via the APS sub-layer by issuing the APSDE-DATA.request primitive.==

<font color=red>NOTE: ZCL是[APS Data Frame](#APS Data Frame)的Payload部分</font>，根据[APS Cluster Identifier](#APS Cluster Identifier)来制定具体的cluster。<font color=red>需要注意：每个设备可以理解为多个cluster的集合（list），而zcl 约定了这里cluster，同时对于每一个固定cluser又是同时包含一个或者多个**A**ttribute、**B**ehavior、**C**ommand、**D**ependency</font>

## 0. <span id="ZCL Cluster List">[Cluster List](#APS Cluster Identifier)</span>

> 参考Zigbee Cluster Library specification -> 3.1 General Description

| ID           | Cluster Name                     | Description                                                  |
| ------------ | -------------------------------- | ------------------------------------------------------------ |
| ***0x0000*** | Basic                            | Attributes for determining basic information about a device, setting user device information such as description of location, and enabling a device. |
| ***0x0001*** | Power Configuration              | Attributes for determining more detailed information about a device's power source(s), and for configuring under/over voltage alarms. |
| ***0x0002*** | Device Temperature configuration | Attributes for determining information about a device's internal temperature, and for configuring under/over temperature alarms. |
| ***0x0003*** | Identify                         | Attributes and commands for putting a device into Identification mode (e.g., flashing a light) |
| ***0x0004*** | Groups                      | Attributes and commands for allocating a device to one or more of a number of groups of devices, where each group is addressable by a group address.                   |
| ***0x0005*** | Scenes                      | Attributes and commands for setting up and recalling a number of scenes for a device. Each scene corresponds to a set of stored values of specified device attributes. |
| ***0x0006*** | [On/Off](#ZCL-典型Cluster-On/Off) | Attributes and commands for switching devices between 'On' and 'Off' states.                                                                                           |
| ***0x0007*** | On/Off Switch Configuration | Attributes and commands for configuring on/off switching devices                                                                                                       |
| ***0x0008*** | [Level Control](#ZCL-典型Cluster-Level Control) | Attributes and commands for controlling a characteristic of devices that can be set to a level between fully 'On' and fully 'Off'.                                     |



## 1. ZCL帧格式

![image-20210805144223362](/home/zhoushuai/.config/Typora/typora-user-images/image-20210805144223362.png)

| Bits    | 8                                   | 0/16                                        | 8                                                            | 8                                             | Variable                            |
| ------- | ----------------------------------- | ------------------------------------------- | ------------------------------------------------------------ | --------------------------------------------- | ----------------------------------- |
| **Des** | [Frame Control](#ZCL Frame Control) | [Manufacturer code](#ZCL Manufacturer code) | [Transaction sequence number](#ZCL Transaction sequence number) | [Command identifier](#ZCL Command identifier) | [Frame payload](#ZCL Frame payload) |

### <span id="ZCL Frame Control">1.1 Frame control</span>

| Bits:   0-1                                 | 2                                                            | 3                                         | 4                                                            | 5-7      |
| ------------------------------------------- | ------------------------------------------------------------ | ----------------------------------------- | ------------------------------------------------------------ | -------- |
| [Frame type](#ZCL Frame Control-Frame type) | [Manufacturer specific](#ZCL Frame Control-Manufacturer specific) | [Direction](#ZCL Frame Control-Direction) | [Disable Default Response](#ZCL Frame Control-Disable Default Response) | Reserved |

#### 1.1.1 <span id="ZCL Frame Control-Frame type">Frame type</span>

| Value       | Description                                                  |
| ----------- | ------------------------------------------------------------ |
| ***00***    | Command is global for all clusters, including manufacturer specific clusters |
| ***01***    | Command is specific or local to a cluster                    |
| ***10/11*** | Reserved                                                     |

#### 1.1.2 <span id="ZCL Frame Control-Manufacturer specific">Manufacturer specific</span>

| Value   | Description                                                  |
| ------- | ------------------------------------------------------------ |
| ***1*** | the [manufacturer code](#ZCL Frame Control-Manufacturer specific) field SHALL be present in the ZCL frame. |
| ***0*** | the [manufacturer code](#ZCL Frame Control-Manufacturer specific) field SHALL not be included in the ZCL frame |

#### 1.1.3 <span id="ZCL Frame Control-Direction">Direction</span>

| Value   | Description                                                  |
| ------- | ------------------------------------------------------------ |
| ***1*** | the command is being sent from the server side of a cluster to the client side of a cluster |
| ***0*** | the command is being sent from the client side of a cluster to the server side of a cluster. |

#### 1.1.4 <span id="ZCL Frame Control-Disable Default Response">Disable Default Response</span>

| Value   | Description                                                  | Option                                                       |
| ------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| ***1*** | the Default Response command will only be returned if there is an error | response frames generated as the immediate and direct effect of a previously received frame. ==MYQ(IR?)== |
| ***0*** | the Default Response command will be returned                |                                                              |

### <span id="ZCL Manufacturer code">1.2 Manufacturer code</span>

### <span id="ZCL Transaction sequence number">1.3 Transaction sequence number</span>

### <span id="ZCL Command identifier">1.4 Command identifier</span>

#### 1.4.1 通用Command

当[Frame type](#ZCL Frame Control-Frame type) == ***00***，对于任意Cluster下面的Attribute，zcl约定一系列的通用操作命令。

| Command Identifier Field Value | Description                           |
| ------------------------------ | ------------------------------------- |
| ***0x00***                     | Read Attributes                       |
| ***0x01***                     | Read Attributes Response              |
| ***0x02***                     | Write Attributes                      |
| ***0x03***                     | Write Attributes Undivided            |
| ***0x04***                     | Write Attributes Response             |
| ***0x05***                     | Write Attributes No Response          |
| ***0x06***                     | Configure Reporting                   |
| ***0x07***                     | Configure Reporting Response          |
| ***0x08***                     | Read Reporting Configuration          |
| ***0x09***                     | Read Reporting Configuration Response |
| ***0x0a***                     | Report attributes                     |
| ***0x0b***                     | Default Response                      |
| ***0x0c***                     | Discover Attributes                   |
| ***0x0d***                     | Discover Attributes Response          |

#### 1.4.2 特定Command

当[Frame type](#ZCL Frame Control-Frame type) == 01，针对特定类型的[cluster](#ZCL Cluster List)，有不同的[Command](#ZCL-典型Cluster)。

### <span id="ZCL Frame payload">1.5 Frame payload</span>

ZCL Frame payload存在与否视具体[ZCL Cluster](#ZCL Cluster List)和[ZCL Command identifier](#ZCL Command identifier)而定。

## <span id="ZCL-典型Cluster">2. 典型Cluster</span>



### <span id="ZCL-典型Cluster-On/Off">2.7 On/Off</span>

#### <span id="ZCL-典型Cluster-On/Off-Command">2.7.1 Command</span>

| [Command Identifier](#ZCL Command identifier) | Description                 | M//O | [Payload](#ZCL Frame payload)                                |
| --------------------------------------------- | --------------------------- | ---- | ------------------------------------------------------------ |
| ***0x00***                                    | Off                         | M    | NONE                                                         |
| ***0x01***                                    | On                          | M    | NONE                                                         |
| ***0x02***                                    | Toggle                      | M    | NONE                                                         |
| ***0x40***                                    | Off with effect             | O    | [Off with effect Payload](#ZCL-典型Cluster-On/Off-Command-Off with effect Payload) |
| ***0x41***                                    | On with recall global scene | O    | NONE                                                         |
| ***0x42***                                    | On with timed off           | O    | [On with timed off Payload](#ZCL-典型Cluster-On/Off-Command-On with timed off-On with timed off Payload) |

##### <span id="ZCL-典型Cluster-On/Off-Command-On with timed off-On with timed off Payload">2.7.1.1 Off with effect Payload</span>



##### <span id="ZCL-典型Cluster-On/Off-Command-On with timed off Payload">2.7.1.2 On with timed off Payload</span>

| Octets          | 1                                                            | 2                                                            | 2                                                            |
| --------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Data Type**   | uint8                                                        | uint 16                                                      | uint16                                                       |
| **Field Name**  | On/off Control                                               | On Time                                                      | Off Wait Time                                                |
| **Value**       | [***On/off Control***](#ZCL-典型Cluster-On/Off-Command-On with timed off Payload-On/off Control) | ***0x0000 ~ 0xfffe***                                        | ***0x0000 ~ 0xfffe***                                        |
| **Description** | contains information on how the device is to be operated.    | the length of time (in 1/10ths second) that the device is to remain “on” | the length of time (in 1/10ths second) that the device SHALL remain “off” |

* <span id="ZCL-典型Cluster-On/Off-Command-On with timed off Payload-On/off Control">**On/off Control**</span>

  | Bits      | 0                                                            | 1-7      |
  | --------- | ------------------------------------------------------------ | -------- |
  | **Name**  | Accept Only When On                                          | Reserved |
  | **Value** | ***1*** :  the On With Timed Off command SHALL only be accepted if the [OnOff](#ZCL-典型Cluster-On/Off-Attribute-OnOff) attribute is equal to 0x01<br />***0*** :  the On With Timed Off command SHALL be processed unconditionally |          |

#### 2.7.2 Behavior

#### 2.7.3 <span id="ZCL-典型Cluster-On/Off-Attribute">Attribute</span>

| Identifier                             | Name               | Type | Range                                                        | Access                     | Default                          | M/O        | Value  |
| -------------------------------------- | ------------------ | ---- | ------------------------------------------------------------ | -------------------------- | -------------------------------- | ---------- | ---------- |
| ***0x0000***                           | <span id="ZCL-典型Cluster-On/Off-Attribute-OnOff">OnOff</span> | bool | 0x00-0x01 | Read Only Reportable Scene | 0x00 | M | ***0*** : Off<br />***1*** : On |
| ***0x4000***                           | GlobalSceneControl | bool | 0x00-0x01 | Read Only                  | 0x01 | O |  |
| ***0x4001***                         | OnTime       | uint16 | ***0x0000 ~ 0xffff*** | Read Write | 0x0000  | O |  |
| ***0x4002*** | OffWaitTime | uint16 | ***0x0000 ~ 0xffff*** | Read Write | 0x0000 | O |  |



#### 2.7.4 Dependency



### <span id="ZCL-典型Cluster-Level Control">2.9 Level Control</span>

#### <span id="ZCL-典型Cluster-Level Control-Command">2.9.1 Command</span>

| [Command Identifier](#ZCL Command identifier) | Description                 | M//O | [Payload](#ZCL Frame payload)                                |
| --------------------------------------------- | --------------------------- | ---- | ------------------------------------------------------------ |
| ***0x00***                                    | Move to Level               | M    | [Move to Level Payload](#ZCL-典型Cluster-Level Control-Command-Move to Leve Payload) |
| ***0x01***                                    | Move                        | M    | [Move Payload](#ZCL-典型Cluster-Level Control-Command-Move Payload) |
| ***0x02***                                    | Step                        | M    | [Step Payload](#ZCL-典型Cluster-Level Control-Command-Step Payload) |
| ***0x03***                                    | Stop                        | M    |                                                              |
| ***0x04***                                    | Move to Level (with On/Off) | M    |                                                              |
| ***0x05***                                    | Move (with On/Off)          | M    |                                                              |
| ***0x06***                                    | Step (with On/Off)          | M    |                                                              |
| ***0x07***                                    | Stop                        | M    |                                                              |

##### 2.9.1.1 <span id="ZCL-典型Cluster-Level Control-Command-Move to Leve Payload">Move to Leve Payload</span>

##### 2.9.1.2 <span id="ZCL-典型Cluster-Level Control-Command-Move Payload">Move</span>

##### 2.9.1.3 <span id="ZCL-典型Cluster-Level Control-Command-Step Payload">Step</span>

| Octets          | 1                                      | 1                                                           | 2                                                            |
| --------------- | -------------------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------ |
| **Data Type**   | enum8                                  | uint8                                                       | uint16                                                       |
| **Field Name**  | *Step mode*                            | *Step size*                                                 | *Transition time*                                            |
| **Value**       | ***0x00*** : Up<br />***0x01*** : Down |                                                             | ***0xffff*** :  the device SHOULD move as fast as it is able<br />***0x0001 ~ 0xffff*** : others |
| **Description** |                                        | A step is a change in the CurrentLevel of 'Step size' units | the time that SHALL be taken to perform the step(in 1/10ths second) |



---

# ZigBee Descriptors

> 参考zigbee specification -> 2.3.2 ZigBee Descriptor

| Descriptor Name                  | Status | Description                                        |
| -------------------------------- | ------ | -------------------------------------------------- |
| [Node](#ZigBee Descriptors-Node) | M      | Type and capabilities of the node.                 |
| Node power                       | M      | Node power characteristics.                        |
| Simple                           | M      | Device descriptions contained in node.             |
| Complex                          | O      | Further information about the device descriptions. |
| User                             | O      | User-definable descriptor.                         |

## <span id="ZigBee Descriptors-Node">1.1 Node</span>



### <span id="ZigBee Descriptors-Node-MAC capability flags">1.1.6 MAC capability flags</span>

| Bits            | 0                                                            | 1                                                            | 2                                                            | 3                                                            | 4−5            | 6                                                            | 7                      |
| --------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------------- | ------------------------------------------------------------ | ---------------------- |
| **Name**        | ***Alternate PAN coordinator***                              | ***Device type***                                            | ***Power source***                                           | ***Receiver on when idle***                                  | ***Reserved*** | ***Security capability***                                    | ***Allocate address*** |
| **Description** |                                                              |                                                              |                                                              |                                                              |                |                                                              |                        |
| **Value**       | ***1***:  this node is capable of becoming a PAN coordinator<br />***0***: otherwise | ***1***:  this node is a full function device (FFD).<br />***0***: reduced function device (RFD). | ***1***: the current power source is mains power<br />***0***: otherwise | ***1***:  the device does not disable its receiver to conserve power during idle periods<br />***0***: otherwise |                | ***1***: the device is capable of sending and receiving frames secured using the security suite<br />***0***: otherwise |                        |



# 缩写

## A

**AIB** : APS information base

**APL** :  Application  Layer

**APS** :  Application Support  Sub-Layer

**APSDE** : APS data entity

**APSME** : APS management entity

**AR** :  acknowledgment request

## B

**BDB** :  Base Device Behavior

**BSN** : beacon sequence number 

## C

**CLI** : Command Line Interface

## D

DSN : data sequence number

DUT : device under test

## E

EBSN : enhanced beacon sequence number

Enh-Ack :  enhanced acknowledgment

## G

**GPDF** : Green Power Device Frame

## I

**IE** : Information Element

**Imm-Ack** :  immediate acknowledgment

## M

MSC : message sequence chart

## N

**NIB** : Network layer information base

**NLDE** : Network layer data entity

**NLME** : Network layer management entity

## P

**PAN** : personal area network

**PIB** : PAN information base

## S

**SAP** :  service access point

## Z

**ZCL** : Zigbee cluster library

**ZDO** : ZigBee device object

**ZDP** : Zigbee Device Profile ==(ZDO management plane)==

**ZED** : ZigBee End Device 

**ZGP**: Zigbee Green Power

# Attributes

## 1. MAC

参考ieee802154_802.15.4-2015 -> 8.4 MAC constants and PIB attributes

### 1.1 MAC Constans



### 1.2 MIB

| flag               | description                                                  |
| ------------------ | ------------------------------------------------------------ |
| <sup>&diams;</sup> | attribute is optional for an RFD                             |
| <sup>&clubs;</sup> | attribute is read-only  (i.e.,attribute can only be set by the MAC sublayer) |

| Attribute                                                    | Type         | Range                    | Description                                                  | Default                            |
| ------------------------------------------------------------ | ------------ | ------------------------ | ------------------------------------------------------------ | ---------------------------------- |
| <span id="macAssociationPermit">***macAssociationPermit***</span><sup>&diams;</sup> | Boolean      | ***TRUE/FALSE***         | Indication of whether a coordinator is currently allowing association. A value of TRUE indicates that association is permitted | FALSE                              |
| ***<span id="macBsn">macBsn</span>***<sup>&diams;</sup>      | Integer      | *0x00–0xff*              | The sequence number added to the transmitted beacon frame.   | Random value from within the range |
| ***<span id="macCoordExtendedAddress">macCoordExtendedAddress</span>*** | IEEE address | An extended IEEE address | The address of the coordinator through which the device is associated |                                    |
| ***<span id="macDsn">macDsn</span>***                        | Integer      | *0x00–0xff*              | The sequence number added to the transmitted Data frame or MAC command. | Random value from within the range |
| ***<span id="macCoordShortAddress">macCoordShortAddress</span>*** | Integer      | *0x0000–0xffff*          | The short address assigned to the coordinator through which the device is associated. A value of 0xfffe indicates that the coordinator is only using its extended address. A value of *0xffff* indicates that this value is unknown. |                                    |
| ***<span id="macExtendedAddress">macExtendedAddress</span>***<sup>&clubs;</sup> | IEEE address | Device specific          | The extended address assigned to the device.                 |                                    |
| ***<span id="macPanId">macPanId</span>***                    | Integer      | *0x0000–0xffff*          | The identifier of the PAN on which the device is operating. If this value is 0xffff, the device is not associated | *0xffff*                           |
| ***<span id="macRxOnWhenIdle">macRxOnWhenIdle</span>***      | Boolean      | TRUE, FALSE              | Indication of whether the MAC sublayer is to enable its receiver during idle periods. For a beacon-enabled PAN, this attribute is relevant only during the CAP of the incoming superframe. For a nonbeacon-enabled PAN, this attribute is relevant at all times | FALSE                              |
| ***<span id="macShortAddress">macShortAddress</span>***      | Integer      | *0x0000–0xffff*          | The address that the device uses to communicate in the PAN. If the device is the PAN coordinator, this value shall be chosen before a PAN is started. Otherwise, the short address is allocated by a coordinator during association | *0xffff*                           |

## 2. NWK

### 2.1 NWK Constans

| Constant                                                     | Description                                                  | Value                                                        |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| ***nwkcCoordinatorCapable***                                 | A Boolean flag indicating whether the device is capable of becoming the ZigBee coordinator. A value of 0x00 indicates that the device is not capable of becoming a coordinator while a value of 0x01 indicates that the device is capable of becoming a coordinator. | Configuration dependent                                      |
| ***nwkcDefaultSecurityLevel***                               | The default security level to be used (see Chapter 4).       | Defined in stack profile                                     |
| ***nwkcMinHeaderOverhead***                                  | The minimum number of octets added by the NWK layer to an NSDU. | 0x08                                                         |
| <span id="nwkcProtocolVersion">***nwkcProtocolVersion***</span> | The version of the ZigBee NWK protocol in the device.        | ***0x02***                                                   |
| ***nwkcWaitBeforeValidation***                               | The number of OctetDurations, on the originator of a multicast route request, between receiving a route reply and sending a message to validate the route. | 0 x9c40 (0x500 msec on $2.4 \mathrm{GHz})$                   |
| ***nwkcRouteDiscoveryTime***                                 | The number of OctetDurations until a route discovery expires. | $0 \mathrm{x} 4 \mathrm{c} 4 \mathrm{~b} 4(0 \mathrm{x} 2710$ $\mathrm{msec}$ on $2.4 \mathrm{GHz})$ |

### 2.2 NIB

| Attribute                                                    | Id               | Type    | Read Only | Range                            | Description                                                  | Default |
| ------------------------------------------------------------ | ---------------- | ------- | --------- | -------------------------------- | ------------------------------------------------------------ | ------- |
| nwkTimeStamp                                                 | 0x8C             | Boolean | No        | TRUE or FALSE                    | A flag that determines if a time stamp indication is provided on incoming and outgoing packets. TRUE= time indication provided. FALSE = no time indication provided. | FALSE   |
| <span id="nwkParentInformation">***nwkParentInformation***</span> | $0 \mathrm{xAB}$ | Bitmask | No        | $0 \mathrm{x} 00-0 \mathrm{xFF}$ | The behavior depends upon whether the device is an FFD or RFD. For an RFD, this records the information received in an End Device Timeout Response command indicating the parent information. The bitmask values are defined in Table 3-55. For an FFD, this records |         |



## 3. APS

## 4. Enums

### <span id="Association Status">Association Status</span>

![image-20210713152117501](/home/zhoushuai/.config/Typora/typora-user-images/image-20210713152117501.png)

### <span id="StandardKeyType Parameter">StandardKeyType</span>

(Transport-Key, Verify-Key, Confirm-Key)

| Enumeration                                                  | Value      | Description                                                  |
| ------------------------------------------------------------ | ---------- | ------------------------------------------------------------ |
| Reserved                                                     | ***0x00*** | Reserved                                                     |
| <span id="Standard network key-Standard network key">Standard network key</span> | ***0x01*** | Indicates that the key is a network key to be used in standard security mode |
| Reserved                                                     | ***0x02*** | Reserved                                                     |
| <span id="Standard network key-Application link key">Application link key</span> | ***0x03*** | Indicates the key is a link key used as a basis of security between two devices. |
| <span id="Standard network key-Trust-Center link key">Trust-Center link key</span> | ***0x04*** | Indicates that the key is a link key used as a basis for security between the Trust Center and another device. |
| Reserved                                                     | ***0x05*** | Reserved                                                     |

### **<span id="Broadcast Addresses">Broadcast Addresses</span>**

|  Broadcast Address  | Destination Group                                     |
| :-----------------: | ----------------------------------------------------- |
|    ***0xffff***     | All devices in PAN                                    |
|    ***0xfffe***     | Reserved                                              |
|    ***0xfffd***     | [***macRxOnWhenIdle***](#macRxOnWhenIdle) == **TRUE** |
|    ***0xfffc***     | All routers and coordinator                           |
|    ***0xfffb***     | Low power routers only                                |
| ***0xfff8-0xfffa*** | Reserved                                              |

### <span id="APS Status Values">APS Status Values</span>

![image-20210810163059609](/home/zhoushuai/.config/Typora/typora-user-images/image-20210810163059609.png)

![image-20210810163120439](/home/zhoushuai/.config/Typora/typora-user-images/image-20210810163120439.png)

![image-20210810163142183](/home/zhoushuai/.config/Typora/typora-user-images/image-20210810163142183.png)



# 典型工作流程

## 建立连接

ZC: Zigbee Coordinator

ZR : Zigbee Router 

ZED : Zigbee EndDevice

| index | dir                 | Command                                                      | Layer | note                                     |
| ----- | ------------------- | ------------------------------------------------------------ | ----- | ---------------------------------------- |
| 1     | ZR$ \longrightarrow $ZC | [Beacon Request](#Beacon Request)                            | MAC   |                                          |
|       | ZR$ \longleftarrow $ZC  | [Beacon](#Beacon frame)                                      | MAC   |                                          |
|       | ZR$ \longrightarrow $ZC | [Association Request](#Association Request)                  | MAC   |                                          |
|       | ZR$ \longleftarrow $ZC  | [Ack](#Ack frame)                                            | MAC   |                                          |
|       | ZR$ \longrightarrow $ZC | [Data Request](#Data Request)                                | MAC   |                                          |
|       | ZR$ \longleftarrow $ZC  | [Ack](#Ack frame)                                            | MAC   |                                          |
|       | ZR$ \longleftarrow $ZC  | [Association Response](#Association Response)                | MAC   | 给设备分配短地址                         |
|       | ZR$ \longrightarrow $ZC | [Ack](#Ack frame)                                            | MAC   |                                          |
|       | ZR$ \longleftarrow $ZC  | [Transport Key-Network Key](#APS Transport Key-Network Key)  | APS   | 给设备发送Network Key                    |
|       | ZR$ \longrightarrow $ZC | [Ack](#Ack frame)                                            | MAC   |                                          |
|       | ZR$ \longrightarrow $**Broadcast** | [Device Announcement](#ZDP Client Services-Device and Service Discovery-Device_annce) | ZDP   | 广播通知设备已入网                       |
| | ZC$ \longrightarrow $**Broadcast** | [Device Announcement](#ZDP Client Services-Device and Service Discovery-Device_annce) |  | ==MYQ：ZC转发上一条组网通知？== |
|       | ZR$ \longrightarrow $ZC | [Node Descriptor Request](#ZDP Client Services-Device and Service Discovery-Node_Desc_req) | ZDP   | 向Coordinator获取节点描述符              |
| | ZR$ \longleftarrow $ZC | [APS ACK](#APS Acknowledgement Frame) | APS |  |
|       | ZR$ \longleftarrow $ZC  | [Node Descriptor Response](#ZDP Server Services-Device and Service Discovery-Node_Desc_rsp) | ZDP   | Coordinator发送节点描述符                |
| | ZR$ \longrightarrow $ZC | [APS ACK](#APS Acknowledgement Frame) | APS |  |
|       | ZR$ \longrightarrow $ZC | [Request Key-Trust Center Link Key](#APS Command Frame-Request Key) | ZDP   | 向Coordinator获取Trust Center Link Key   |
|       | ZR$ \longleftarrow $ZC  | [Transport Key-Trust Center Link Key](#APS Transport Key-Trust Center Link Key) | ZDP   | Coordinator发送Trust Center Link Key     |
|       | ZR$ \longrightarrow $ZC | [Verify Key-Trust Center Link Key](#APS Command Frame-Verify Key) | ZDP   | 和Coordinator确认Trust Center Link Key   |
|       | ZR$ \longleftarrow $ZC  | [Confirm Key-Trust Center Link Key](#APS Command Frame-Confirm Key) | ZDP   | Coordinator确认Trust Center Link Key正确 |
|       | ZR$ \longrightarrow $**Broadcast** | [Permit Join Request](#ZDP Client Services-Network Management-Mgmt_Permit_Joining_req) | ZDP   | 广播可以加入该Rouer的网络                |
|       | ZR$ \longrightarrow $**Broadcast** | [Link Status](#NWK Command frame-Link Status)                | NWK   | Router广播连接信息                       |
|       | ZC$ \longrightarrow $**Broadcast** | [Link Status](#NWK Command frame-Link Status)                | NWK   | Coordinator广播连接信息                  |
| ... | ZED$\longleftrightarrow$ZC |  |  | ZED设备入网 |
| | ZED$ \longrightarrow $**Broadcast** | [Match Description Request](#ZDP Client Services-Device and Service Discovery-Match_Desc_req) | ZDP | ZED设备对Router设备配对请求 |
| | ZR$\longrightarrow $ZED | [Match Description Response](#ZDP Server Services-Device and Service Discovery-Match_Desc_rsp) | ZDP | ZR相应ZED配对请求 |
| | ZR$\longleftarrow $ZED | [APS ACK](#APS Acknowledgement Frame) | APS |  |
| | ZR$\longleftarrow $ZED | [ZCL OnOff](#ZCL-典型Cluster-On/Off) | ZCL | ZED向ZR发送On/Off指令 |
| | ZR$\longrightarrow $ZED | [APS ACK](#APS Acknowledgement Frame) | APS |  |
| | ZR$\longleftarrow $ZED | [ZCL Level Control](#ZCL-典型Cluster-Level Control) | ZCL | ZED向ZR发送Level调节指令 |
| | ZR$\longrightarrow $ZED | [APS ACK](#APS Acknowledgement Frame) | APS |  |

# Q

1. coordinator发送Transport Key-Network Key不需要remote device先进行Request Key?发送Transport Key-Trust Center Link Key需要remote device先进行Request Key?

2. [Permit Join Request](#ZDP Client Services-Network Management-Mgmt_Permit_Joining_req)发送过程，是否控制和哪个节点组网？为啥Coordinator不发送？

3. MAC的source adress和NWK的source adress为啥不一样？

   ![image-20210810200155086](/home/zhoushuai/.config/Typora/typora-user-images/image-20210810200155086.png)

4. 转发在什么情况下会出现？

   ![image-20210810200227710](/home/zhoushuai/.config/Typora/typora-user-images/image-20210810200227710.png)

5. Coordinator PAN ID设置没有作用？
