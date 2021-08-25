## MAC帧格式

![image-20210714104651444](#image-20210714104651444)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210714104651444.png)

| Octets  | 1/2                             | 0/1             | 0/2                                       | 0/2/8                                       | 0/2           | 0/2/8          | variable                  | variable                  | variable                    | variable      | 2/4  |
| ------- | ------------------------------- | --------------- | ----------------------------------------- | ------------------------------------------- | ------------- | -------------- | ------------------------- | ------------------------- | --------------------------- | ------------- | ---- |
| **Des** | [Frame Control](#frame-control) | Sequence Number | [Destination PAN ID](#destination-pan-id) | [Destination Address](#destination-address) | Source PAN ID | Source Address | Auxiliary Security Header | [Header IEs](#header-ies) | [Payload IEs](#payload-ies) | Frame Payload | FCS  |

### Frame Control

| Bits:0-2                  | 3                                     | 4                               | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ------------------------- | ------------------------------------- | ------------------------------- | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#frame-type) | [Security Enabled](#security-enabled) | [Frame Pending](#frame-pending) | [AR](#ar) | [PAN ID Compression](#pan-id-compression) | Reserved | [Sequence Number Suppression](#sequence-number-suppression) | [IE Present](#ie-present) | [Destination Addressing Mode](#destination/source-addressing-mode) | [Frame Version](#frame-version) | [Source Addressing Mode](#destination/source-addressing-mode) |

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

![image-20210712164044991](#image-20210712164044991)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210712164044991.png)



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

![image-20210712173237527](#image-20210712173237527)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210712173237527.png)

#### Sequence Number Suppression

| value | condition                                              | description                                                  |
| ----- | ------------------------------------------------------ | ------------------------------------------------------------ |
| 0     | * Frame Version field == ***0b00/0b01***<br />* others | the Sequence Number field is present                         |
| 1     |                                                        | the Sequence Number field in the frame is suppressed, and the sequence number shall be omitted |

#### IE Present

#### Destination/Source Addressing Mode

![image-20210712173837286](#image-20210712173837286)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210712173837286.png)

#### Frame Version

![image-20210712164029999](#image-20210712164029999)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210712164029999.png)

### Destination PAN ID

| Value                             | Option                                                       |
| --------------------------------- | ------------------------------------------------------------ |
| ***NONE***                        | [Destination Addressing Mode](#destination/source-addressing-mode) == ***00*** |
| *unique PAN ID*                   | [Destination Addressing Mode](#destination/source-addressing-mode) == ***10/11*** |
| ***0xffff*** (broadcast address ) | [Destination Addressing Mode](#destination/source-addressing-mode) == ***10/11*** |

### Destination Address

| Value                                                   | Option                                                       |
| ------------------------------------------------------- | ------------------------------------------------------------ |
| ***NONE***                                              | [Destination Addressing Mode](#destination/source-addressing-mode) == ***00*** |
| ***short address***                                     | [Destination Addressing Mode](#destination/source-addressing-mode) == ***10*** |
| ***extended address***                                  | [Destination Addressing Mode](#destination/source-addressing-mode) == ***11*** |
| ***0xffff/0xffff ffff ffff ffff*** (broadcast address ) | [Destination Addressing Mode](#destination/source-addressing-mode) == ***10/11*** |

### IEs

![image-20210719094910470](#image-20210719094910470)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210719094910470.png)

<font color=red>Header IEs属于Header，不需要加密。Payload IEs属于payload，可能需要加密。</font>



#### Header IEs

##### format

|                   Bits: $0 - 6$                    |              $7 - 1 4$               |   $1 5$   | Octets: $0 - 1 2 7$ |
| :------------------------------------------------: | :----------------------------------: | :-------: | :-----------------: |
| Length (the number of octets in the Content field) | [Element ID](#header-ies-element-id) | Type $=0$ |       Content       |

* **Element ID**

  <font color=red>&radic; -  the IE may be used in that frame. If there is not an &radic;  in the column, then the IE shall not be used in that frame</font>

  <font color=red>UL -  the layers above the MAC.</font>

  | Element ID | Name                                             | Enhanced Beacon | Enhanced ACK | Data | Multipurpose | MAC command | Used by | Created by |
  | ---------- | ------------------------------------------------ | --------------- | ------------ | ---- | ------------ | ----------- | ------- | ---------- |
  | ***0x2b*** | [DA IE](#header-ies-da-ie) (Device Announcement) | &radic;         |              |      |              |             | UL      | UL         |

##### DA IE

| Bits    | 0                                                            | 1                                                            | 2-5      | 6-15                                                         | 16-20                                                        | 21-23                                                        | variable                                                  |
| ------- | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | --------------------------------------------------------- |
| **Des** | Address Mode    | Addresses Pending | Reserved | Number of Addresses | Sequence Number | Page Number      | Address List |
| **Val** | = ***0*** : each address included in Address List is a short address<br />= ***1*** :  each address included in Address List is an extended address | = ***0*** :  the set of addresses to be announced is contained in a single DA IE.<br />= ***1*** :the set of neighbor addresses is to be announced in multiple Beacon frames ( indicates that this IE contains a subset of the set of neighbor addresses known by the device and more neighbor addresses are to be sent in following Beacon frames with a DA IE) |          | the number of neighbor addresses included in the Address List field of this DA IE | = ***0*** : [Addresses Pending](#mac-header-ies-da-ie-addresses-pending)== ***0***<br /> = ***x*** (the set of addresses to be announced) | = ***0*** : [Addresses Pending](#mac-header-ies-da-ie-addresses-pending)== ***0***<br />= ***1*** : for the first subset of address<br />= ***++*** : for each subsequent subset of addresses | the addresses of the device’s neighbors.                  |










#### Payload IEs







## 典型MAC帧

### Beacon frame

![image-20210712163851124](#image-20210712163851124)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210712163851124.png)

![image-20210712163914756](#image-20210712163914756)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210712163914756.png)

#### Beacon

*<font color=red>Frame Version=0b00/0b01</font>*

| Octets: 2                                    | 0/1             | 2                           | 2/8                                                 | variable                  | 2                        | variable | variable        | variable       | 2/4  |
| -------------------------------------------- | --------------- | --------------------------- | --------------------------------------------------- | ------------------------- | ------------------------ | -------- | --------------- | -------------- | ---- |
| Frame Control                                | Sequence Number | Source PAN ID               | Source Address                                      | Auxiliary Security Header | Superframe Specification | GTS Info | Pending address | Beacon Payload | FCS  |
| [Frame Control](#beacon-frame-frame-control) | ***macBsn***    | [***macPanId***](#macpanid) | ***address of the device transmitting the beacon*** |                           |                          |          |                 |                |      |

* **Frame Control**

| Bits:0-2                      | 3                                     | 4                                                            | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------------------------------------ | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#mac-frame-type) | [Security Enabled](#security-enabled) | [Frame Pending](#frame-pending)                              | [AR](#ar) | [PAN ID Compression](#pan-id-compression) | Reserved | [Sequence Number Suppression](#sequence-number-suppression) | [IE Present](#ie-present) | [Destination Addressing Mode](#destination/source-addressing-mode) | [Frame Version](#frame-version) | [Source Addressing Mode](#destination/source-addressing-mode) |
| ***000***                     | ***0/1***                             | ***1*** : broadcast frame is pending<br />***0*** : otherwise | ***0***   | ***0***                                   | ***0***  | ***0***                                                     | ***0***                   | ***0***                                                      | ***00/01***                     | ***10/11***                                                  |

#### Enhanced Beacon

*<font color=red>Frame Version=0b10</font>*TODO

| Octets: 2                                                   | 0/1                                                          | 0/2                | 0/2/8               | 0/2           | 0/2/8          | variable                  | variable   | variable    | variable       | 2/4  |
| ----------------------------------------------------------- | ------------------------------------------------------------ | ------------------ | ------------------- | ------------- | -------------- | ------------------------- | ---------- | ----------- | -------------- | ---- |
| Frame Control                                               | Sequence Number                                              | Destination PAN ID | Destination Address | Source PAN ID | Source Address | Auxiliary Security Header | Header IEs | Payload IEs | Beacon Payload | FCS  |
| [***Frame Control***](#enhanced-beacon-frame-frame-control) | =***macEbsn*** : Sequence Number Suppression=0<br />***=NONE*** : Sequence Number Suppression=1 |                    |                     |               |                |                           |            |             |                |      |

* **Frame Control**

| Bits:0-2                      | 3                                     | 4                                                            | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------------------------------------ | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#mac-frame-type) | [Security Enabled](#security-enabled) | [Frame Pending](#frame-pending)                              | [AR](#ar) | [PAN ID Compression](#pan-id-compression) | Reserved | [Sequence Number Suppression](#sequence-number-suppression) | [IE Present](#ie-present) | [Destination Addressing Mode](#destination/source-addressing-mode) | [Frame Version](#frame-version) | [Source Addressing Mode](#destination/source-addressing-mode) |
| ***000***                     | ***0/1***                             | ***1*** : broadcast frame is pending<br />***0*** : otherwise | ***x***   | ***x***                                   | ***x***  | ***0/1***                                                   | ***1***                   | ***x***                                                      | ***10***                        | ***10/11*** : Frame Version==00/01<br />other                |

### Data frame

![image-20210713153809865](#image-20210713153809865)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210713153809865.png)

| Octets: 2                                            | 0/1                                                          | 0/2                | 0/2/8               | 0/2           | 0/8            | variable                  | variable   | variable    | variable     | 2/4  |
| ---------------------------------------------------- | ------------------------------------------------------------ | ------------------ | ------------------- | ------------- | -------------- | ------------------------- | ---------- | ----------- | ------------ | ---- |
| Frame Control                                        | Sequence Number                                              | Destination PAN ID | Destination Address | Source PAN ID | Source Address | Auxiliary Security Header | Header IEs | Payload IEs | Data Payload | FCS  |
| [***Frame Control***](#mac-data-frame-frame-control) | = [***macDsn***](#macdsn) : Sequence Number Suppression==*0*<br />= ***NONE*** : Sequence Number Suppression==*1* |                    |                     |               |                |                           |            |             |              |      |

* **Frame Control**

| Bits:0-2                      | 3                                     | 4                                                            | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------------------------------------ | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#mac-frame-type) | [Security Enabled](#security-enabled) | [Frame Pending](#frame-pending)                              | [AR](#ar) | [PAN ID Compression](#pan-id-compression) | Reserved | [Sequence Number Suppression](#sequence-number-suppression) | [IE Present](#ie-present) | [Destination Addressing Mode](#destination/source-addressing-mode) | [Frame Version](#frame-version) | [Source Addressing Mode](#destination/source-addressing-mode) |
| ***000***                     | ***0/1***                             | ***1*** : broadcast frame is pending<br />***0*** : otherwise |           |                                           |          | ***0/1***                                                   |                           |                                                              | ***00/01/10***                  | ***10/11***                                                  |

### Ack frame

![image-20210713112259523](#image-20210713112259523)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210713112259523.png)

![image-20210713112309843](#image-20210713112309843)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210713112309843.png)

#### Imm-Ack frame structure

*<font color=red>Frame Version=0b00/0b01</font>*

| Octets: 2                                           | 1               | 2/4  |
| --------------------------------------------------- | --------------- | ---- |
| Frame Control                                       | Sequence Number | FCS  |
| [***Frame Control***](#imm-ack-frame-frame-control) |                 |      |

* **Frame Control**

| Bits:0-2                      | 3                                     | 4                                                            | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------------------------------------ | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#mac-frame-type) | [Security Enabled](#security-enabled) | [Frame Pending](#frame-pending)                              | [AR](#ar) | [PAN ID Compression](#pan-id-compression) | Reserved | [Sequence Number Suppression](#sequence-number-suppression) | [IE Present](#ie-present) | [Destination Addressing Mode](#destination/source-addressing-mode) | [Frame Version](#frame-version) | [Source Addressing Mode](#destination/source-addressing-mode) |
| ***010***                     | ***0***                               | ***0*** : Ack frame is being sent in response to either a Data frame or another type of MAC command<br />***1*** : TODO | ***0***   | ***0***                                   | ***0***  | ***0***                                                     | ***0***                   | ***0***                                                      | ***00/01***                     | ***00***                                                     |

#### Enh-Ack frame format

*<font color=red>Frame Version=0b10</font>*

TODO

### MAC commands frame

![image-20210712195659704](#image-20210712195659704)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210712195659704.png)

#### Command Type

| Command ID      | Command name                                                 | RFD-TX  | RFD-RX  |
| --------------- | ------------------------------------------------------------ | ------- | ------- |
| ***0x01***      | [Association Request command](#association-request)          | &radic; |         |
| ***0x02***      | [Association Response command](#association-response-command) |         | &radic; |
| ***0x03***      | Disassociation Notification command                          | &radic; | &radic; |
| ***0x04***      | [Data Request command](#data-request)                        | &radic; |         |
| ***0x05***      | PAN ID Conflict Notification command                         | &radic; |         |
| ***0x06***      | Orphan Notification command                                  | &radic; |         |
| ***0x07***      | [Beacon Request command](#beacon-request)                    |         |         |
| ***0x08***      | Coordinator realignment command                              |         | &radic; |
| ***0x09***      | GTS request command                                          |         |         |
| ***0x0a***      | TRLE Management Request command                              |         |         |
| ***0x0b***      | TRLE Management Response command                             |         |         |
| ***0x0c–0x12*** | Reserved                                                     |         |         |
| ***0x13***      | DSME Association Request command                             |         |         |
| ***0x14***      | DSME Association Response command                            |         |         |



#### Association Request

<font color=red>All devices, except for RFD-RX and RFD-TX devices, shall be capable of transmitting this command</font>

**Frame structure**

| Octets: 2                                           | 0/1             | 0/2                                  | 0/2/8                                 | 0/2                                                          | 0/8                                                          | variable                  | variable   | variable    | 1          | 1                                                            | 2/4  |
| --------------------------------------------------- | --------------- | ------------------------------------ | ------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------- | ---------- | ----------- | ---------- | ------------------------------------------------------------ | ---- |
| Frame Control                                       | Sequence Number | Destination PAN ID                   | Destination Address                   | Source PAN ID                                                | Source Address                                               | Auxiliary Security Header | Header IEs | Payload IEs | Command ID | Content                                                      | FCS  |
| [Frame Control](#association-request-frame-control) |                 | = ***Beacon frame - Source PAN ID*** | = ***Beacon frame - Source Address*** | = ***NONE*** : Frame Version=10<br />= ***0xffff*** (broadcast PAN ID) | = ***NONE*** : Frame Version=10<br />= ***macExtendedAddress*** (8 bytes) |                           |            |             | ***0x01*** | [Capability Information](#association-request-capability-information) |      |

* **Frame Control**

| Bits:0-2                      | 3                                     | 4                               | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------- | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#mac-frame-type) | [Security Enabled](#security-enabled) | [Frame Pending](#frame-pending) | [AR](#ar) | [PAN ID Compression](#pan-id-compression) | Reserved | [Sequence Number Suppression](#sequence-number-suppression) | [IE Present](#ie-present) | [Destination Addressing Mode](#destination/source-addressing-mode) | [Frame Version](#frame-version) | [Source Addressing Mode](#destination/source-addressing-mode) |
| ***011***                     |                                       | ***0***                         | ***0***   |                                           |          |                                                             |                           | = ***beacon frame-Frame Control - Source Addressing Mode***  | ***00/01/10***                  | ***11***                                                     |

* **Capability Information**

| Bits: 0  | 1                                                           | 2                                                            | 3                                                            | 4                                                            | 5        | 6                                                            | 7                                                            |
| -------- | ----------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Reserved | Device Type                                                 | Power Source                                                 | Receiver On When Idle                                        | Association Type                                             | Reserved | Security Capability                                          | Allocate Address                                             |
| ***0***  | ***1*** : device is an FFD<br />***0*** :  device is an RFD | ***1*** : the device is receiving power from the alternating current mains.(由交流电供电)<br />***0*** : otherwise | ***1*** :  the device does not disable its receiver to conserve power during idle periods(设备空闲期间不关闭接收)<br />***0*** : otherwise | ***1*** :  device requests fast association<br />***0*** : otherwise | ***0***  | ***1*** : device is capable of sending and receiving cryptographically protected MAC frames<br />***0*** : otherwise | ***1*** : device wishes the coordinator to allocate a short address<br />***0*** : otherwise |

#### Association Response

<font color=red>This command shall only be sent by the PAN coordinator or coordinator to a device that is currently trying
to associate.All devices, except for RFD-RX and RFD-TX devices, shall be capable of receiving this command.</font>

**Frame structure**

| Octets: 2                                                  | 0/1             | 0/2                         | 0/2/8                                                   | 0             | 0/8                                                          | variable                  | variable   | variable    | 1          | 3                                                          | 2/4  |
| ---------------------------------------------------------- | --------------- | --------------------------- | ------------------------------------------------------- | ------------- | ------------------------------------------------------------ | ------------------------- | ---------- | ----------- | ---------- | ---------------------------------------------------------- | ---- |
| Frame Control                                              | Sequence Number | Destination PAN ID          | Destination Address                                     | Source PAN ID | Source Address                                               | Auxiliary Security Header | Header IEs | Payload IEs | Command ID | Content                                                    | FCS  |
| [***Frame Control***](#association-response-frame-control) |                 | [***macPanId***](#macpanid) | [***macExtendedAddress***](#macextendedaddress)(device) | ***NONE***    | [***macExtendedAddress***](#macextendedaddress)(coordinator) |                           |            |             | ***0x02*** | [***Content field***](#association-response-content-field) |      |

* **Frame Control**

| Bits    | 0-2                           | 3                                     | 4                               | 5         | 6                                               | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ------- | ----------------------------- | ------------------------------------- | ------------------------------- | --------- | ----------------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| **des** | [Frame Type](#mac-frame-type) | [Security Enabled](#security-enabled) | [Frame Pending](#frame-pending) | [AR](#ar) | [PAN ID Compression](#pan-id-compression)       | Reserved | [Sequence Number Suppression](#sequence-number-suppression) | [IE Present](#ie-present) | [Destination Addressing Mode](#destination/source-addressing-mode) | [Frame Version](#frame-version) | [Source Addressing Mode](#destination/source-addressing-mode) |
| **val** | ***011***                     | ***0/1***                             | ***0***                         | ***1***   | [***PAN ID Compression***](#pan-id-compression) | ***0***  | ***0***                                                     | ***0***                   | ***11***                                                     | ***00/01/10***                  | ***11***                                                     |

* **Content field**

  | Octets  | 2                                                            | 1                                               |
  | ------- | ------------------------------------------------------------ | ----------------------------------------------- |
  | **des** | Short Address                                                | Association Status                              |
  | **val** | = ***0xffff*** : coordinator was not able to associate the device to its PAN<br />= ***0xfffe*** :  device has been successfully associated with a PAN but has not been allocated a short address. In this case, the device shall communicate on the PAN using only its extended address<br />= ***others*** :  device may use in its communications on the PAN until it is disassociated. | [***Association Status***](#association-status) |

  

#### Data Request

<font color=red>All devices, except for RFD-TX devices, shall be capable of transmitting this command</font>

##### type

| type | description                                                  |
| ---- | ------------------------------------------------------------ |
| 1    | [response to the receipt of a Beacon frame](#type1)          |
| 2    | [triggered by the reception of an MLME-POLL.request primitive](#type2) |
| 3    | [following the acknowledgment to an Association Request command](#type3) |

##### type1

**Frame structure**

| Octets: 2                                    | 0/1             | 0/2                             | 0/2/8                                  | 0/2           | 0/8            | variable                  | variable   | variable    | 1          | 2/4  |
| -------------------------------------------- | --------------- | ------------------------------- | -------------------------------------- | ------------- | -------------- | ------------------------- | ---------- | ----------- | ---------- | ---- |
| Frame Control                                | Sequence Number | Destination PAN ID              | Destination Address                    | Source PAN ID | Source Address | Auxiliary Security Header | Header IEs | Payload IEs | Command ID | FCS  |
| [Frame Control](#data-request-frame-control) |                 | ***0xffff*** (broadcast PAN ID) | ***0xffff*** (broadcast short address) |               |                |                           |            |             | ***0x04*** |      |

* **Frame Control**

| Bits:0-2                      | 3                                     | 4                               | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------- | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#mac-frame-type) | [Security Enabled](#security-enabled) | [Frame Pending](#frame-pending) | [AR](#ar) | [PAN ID Compression](#pan-id-compression) | Reserved | [Sequence Number Suppression](#sequence-number-suppression) | [IE Present](#ie-present) | [Destination Addressing Mode](#destination/source-addressing-mode) | [Frame Version](#frame-version) | [Source Addressing Mode](#destination/source-addressing-mode) |
| ***011***                     | ***0***                               | ***0***                         | ***0***   |                                           |          |                                                             |                           | ***10***                                                     | ***00/01/10***                  | ***00***                                                     |

##### type2

##### type3

**Frame structure**

| Octets: 2                                          | 1               | 2                           | 2/8                                                          | 0/2           | 8                                               | variable                  | variable   | variable    | 1          | 2/4  |
| -------------------------------------------------- | --------------- | --------------------------- | ------------------------------------------------------------ | ------------- | ----------------------------------------------- | ------------------------- | ---------- | ----------- | ---------- | ---- |
| Frame Control                                      | Sequence Number | Destination PAN ID          | Destination Address                                          | Source PAN ID | Source Address                                  | Auxiliary Security Header | Header IEs | Payload IEs | Command ID | FCS  |
| [Frame Control](#data-request-type3-frame-control) |                 | [***macPanId***](#macpanid) | = ***[macCoordExtendedAddress](#maccoordextendedaddress)*** : Destination Addressing Mode=11<br />= [***macCoordShortAddress***](#maccoordshortaddress) : Destination Addressing Mode=10 |               | [***macExtendedAddress***](#macextendedaddress) |                           |            |             | ***0x04*** |      |

* **Frame Control**

| Bits:0-2                      | 3                                     | 4                               | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------- | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#mac-frame-type) | [Security Enabled](#security-enabled) | [Frame Pending](#frame-pending) | [AR](#ar) | [PAN ID Compression](#pan-id-compression) | Reserved | [Sequence Number Suppression](#sequence-number-suppression) | [IE Present](#ie-present) | [Destination Addressing Mode](#destination/source-addressing-mode) | [Frame Version](#frame-version) | [Source Addressing Mode](#destination/source-addressing-mode) |
| ***011***                     |                                       | ***0***                         | ***1***   |                                           | ***0***  |                                                             |                           | = ***11*** : [*macCoordShortAddress*](#maccoordshortaddress)==*0xfffe*<br />= ***10*** : otherwise | ***00/01/10***                  | ***11***                                                     |

#### Beacon Request

<font color=red>This command is optional for an RFD.</font>

**Frame structure**

| Octets: 2                                      | 0/1             | 0/2                             | 0/2/8                                  | 0/2           | 0/8            | variable                  | variable   | variable    | 1          | 2/4  |
| ---------------------------------------------- | --------------- | ------------------------------- | -------------------------------------- | ------------- | -------------- | ------------------------- | ---------- | ----------- | ---------- | ---- |
| Frame Control                                  | Sequence Number | Destination PAN ID              | Destination Address                    | Source PAN ID | Source Address | Auxiliary Security Header | Header IEs | Payload IEs | Command ID | FCS  |
| [Frame Control](#beacon-request-frame-control) |                 | ***0xffff*** (broadcast PAN ID) | ***0xffff*** (broadcast short address) |               |                |                           |            |             | ***0x07*** |      |

* **Frame Control**

| Bits:0-2                      | 3                                     | 4                               | 5         | 6                                         | 7        | 8                                                           | 9                         | 10-11                                                        | 12-13                           | 14-15                                                        |
| ----------------------------- | ------------------------------------- | ------------------------------- | --------- | ----------------------------------------- | -------- | ----------------------------------------------------------- | ------------------------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [Frame Type](#mac-frame-type) | [Security Enabled](#security-enabled) | [Frame Pending](#frame-pending) | [AR](#ar) | [PAN ID Compression](#pan-id-compression) | Reserved | [Sequence Number Suppression](#sequence-number-suppression) | [IE Present](#ie-present) | [Destination Addressing Mode](#destination/source-addressing-mode) | [Frame Version](#frame-version) | [Source Addressing Mode](#destination/source-addressing-mode) |
| ***011***                     | ***0***                               | ***0***                         | ***0***   |                                           |          |                                                             |                           | ***10***                                                     | ***00/01/10***                  | ***00***                                                     |

# 