> 参考zigbee specification -> chapter 3 Network Specification

## NWK帧格式

[mac](MAC#典型MAC帧)

![image-20210714105701857](#image-20210714105701857)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210714105701857.png)

| Octets  | 2                                   | 2                                               | 2                                     | 1                     | 1                                       | 0/8                                                       | 0/8                                             | 0/1                                         | Variable              | Variable      |
| ------- | ----------------------------------- | ----------------------------------------------- | ------------------------------------- | --------------------- | --------------------------------------- | --------------------------------------------------------- | ----------------------------------------------- | ------------------------------------------- | --------------------- | ------------- |
| **Des** | [Frame Control](#nwk-frame-control) | [Destination Address](#nwk-destination-address) | [Source Address](#nwk-source-address) | [Radius](#nwk-radius) | [Sequence number](#nwk-sequence-number) | [Destination IEEE Address](#nwk-destination-ieee-address) | [Source IEEE Address](#nwk-source-ieee-address) | [Multicast Control](#nwk-multicast-control) | Source Route Subframe | Frame Payload |

### Frame Control

| Bits    |             0 - 1             |                   2 - 5                   |                 6 - 7                 |                    $\mathbf{8}$                     |              $\mathbf{9}$               |          $\mathbf{1 0}$           |                        $\mathbf{1 1}$                        |                        $\mathbf{1 2}$                        |                  $\mathbf{1 3}$                   | $\mathbf{1 4 - 1 5}$ |
| ------- | :---------------------------: | :---------------------------------------: | :-----------------------------------: | :-------------------------------------------------: | :-------------------------------------: | :-------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: | :-----------------------------------------------: | :------------------: |
| **Des** | [Frame type](#nwk-frame-type) | [Protocol version](#nwk-protocol-version) | [Discover route](#nwk-discover-route) | [Multicast flag](#nwk-frame-control-multicast-flag) | [Security](#nwk-frame-control-security) | [Source Route](#nwk-source-route) | [Destination IEEE Address](#nwk-frame-control-destination-ieee-address) | [Source IEEE Address](#nwk-frame-control-source-ieee-address) | [End Device Initiator](#nwk-end-device-initiator) |       Reserved       |

#### Frame Type

| Value    | Frame Type Name                   |
| -------- | --------------------------------- |
| ***00*** | [Data](#nwk-data-frame)           |
| ***01*** | [NWK Command](#nwk-command-frame) |
| ***10*** | Reserved                          |
| ***11*** | Inter-PAN                         |

#### Protocol version

= [***nwkcProtocolVersion***](#nwkcprotocolversion)

#### Discover route

<font color=red>For NWK layer command frames, the discover route sub-field shall be set to 0x00 indicating suppression of route 
discovery.</font>

![image-20210714152912703](#image-20210714152912703)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210714152912703.png)

#### Multicast flag

| Value   | Option            |
| ------- | ----------------- |
| ***0*** | unicast/broadcast |
| ***1*** | multicast         |

#### Security

| Value   | Option                                                       |
| ------- | ------------------------------------------------------------ |
| ***0*** | security for this frame is implemented at another layer or disabled entirely |
| ***1*** | the frame is to have NWK security operations enabled         |

<font color=red>when Security==***1***,  the frame is to have NWK security operations enabled, NWK frame refers to [Secured NPDU Frame](#nwk-secured-npdu-frame).</font>

#### Source Route

| Value   | Description                                        |
| ------- | -------------------------------------------------- |
| ***0*** | source route subframe is present in the NWK header |
| ***1*** | source route subframe is not present               |

#### Destination IEEE Address

| Value   | Description                                                  |
| ------- | ------------------------------------------------------------ |
| ***0*** | Broadcast/Multicast/others                                   |
| ***1*** | Unicast && the NWK header is to include the full IEEE address of the destination. |

#### Source IEEE Address

| Value   | Description                                                  |
| ------- | ------------------------------------------------------------ |
| ***0*** | otherwise                                                    |
| ***1*** | the NWK header is to include the full IEEE address of the source device |

#### End Device Initiator

| Value | Description                                                  |
| ----- | ------------------------------------------------------------ |
| 0     | otherwise                                                    |
| 1     | the source of the message is an end device and [***nwkParentInformation***](#nwkparentinformation) &ne; ***0*** |

### Destination Address

| Value(Octets: 2)                                             | Option                                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [***macShortAddress***](#macshortaddress) (destination device) / [***Broadcast Addresses***](#broadcast-addresses) | [***Multicast flag***](#nwk-frame-control-multicast-flag) == ***0*** |
| Group ID of the destination multicast group                  | [***Multicast flag***](#nwk-frame-control-multicast-flag) == ***1*** |

###  Source Address

= [***macShortAddress***](#macshortaddress)

###   Radius

 specifies the range of a radius-limited transmission. The field shall be decremented by 1 by each receiving device.

<font color=red>***Note*** : 网络层最大传输节点数</font>

###   Sequence Number

shall be incremented by 1 with each new frame transmitted.

###  Destination IEEE Address

| Value(Octets: 0/8)                                           | Option                                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [***macExtendedAddress***](#macextendedaddress) (destination device) | otherwise                                                    |
| ***NONE***                                                   | [***Destination Address***](#nwk-destination-address) == broadcast/multicast address |

### Source IEEE Address

### Multicast Control

| Value(Octets: 0/1)                                           | Option                                      |
| ------------------------------------------------------------ | ------------------------------------------- |
| ***NONE***                                                   | ***[Multicast flag](#nwk-allowable) == 0*** |
| ***[Multicast Control Format](#nwk-multicast-control-format)*** | ***[Multicast flag](#nwk-allowable) == 1*** |

* **Multicast Control Format**

| Bits    | 0-1            | 2-4             | 5-7                |
| ------- | -------------- | --------------- | ------------------ |
| **Des** | Multicast mode | NonmemberRadius | MaxNonmemberRadius |

TODO

## 典型NWK帧

### Data Frame

| Octets: 2                           | Variable       | Variable     |
| ----------------------------------- | -------------- | ------------ |
| [Frame control](#nwk-frame-control) | Routing fields | Data payload |

> <font color=red>注意</font>：当<font color=red>[NWK Frame Control-Security](#nwk-frame-control-security)</font>使能后，Data Frame会转化为<font color=red>[Secured NPDU Frame](#nwk-secured-npdu-frame)</font>模式，此时上图中的NWK payload (  Data payload)会被加密后放入<font color=red>Secured NPDU Frame-Encrypted payload</font>位置

### NWK Command Frame

| Octets: 2                           | Variable       | 1                                                            | Variable            |
| ----------------------------------- | -------------- | ------------------------------------------------------------ | ------------------- |
| [Frame Control](#nwk-frame-control) | Routing fields | [NWK command identifier](#nwk-command-frame-command-identifier) | NWK command payload |

> <font color=red>注意</font>：当<font color=red>[NWK Frame Control-Security](#nwk-frame-control-security)</font>使能后，Command Frame会转化为<font color=red>[Secured NPDU Frame](#nwk-secured-npdu-frame)</font>模式，此时上表中的NWK payload (Command identifier + Command payload)会被加密后放入<font color=red>Secured NPDU Frame-Encrypted payload</font>位置

#### NWK command identifier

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
| ***0x08***       | [Link Status](#nwk-command-frame-link-status) |
| ***0x09***       | Network Report                                |
| ***0x0A***       | Network Update                                |
| ***0x0B***       | End Device Timeout Request                    |
| ***0x0C***       | End Device Timeout Response                   |
| ***0x0D***       | Link Power Delta                              |
| ***0x0E～0xFF*** | Reserved                                      |



#### Link Status

#####  MAC Data Service Requirements



##### NWK Header Fields



##### NWK Payload Fields

* **format**

  | Octets: 1                                                    | Variable                                                     |
  | ------------------------------------------------------------ | ------------------------------------------------------------ |
  | [Command options](#link-status-nwk-payload-fields-command-options) | [Link status list](#link-status-nwk-payload-fields-link-status-list) |

  * **Command options**

    | Bit             | 0-4                                                          | 5                                                            | 6                                                            | 7        |
    | --------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- |
    | **Name**        | Entry count                                                  | First frame                                                  | Last frame                                                   | Reserved |
    | **Description** | the number of link status entries present in the link status list |                                                              |                                                              |          |
    | **Value**       |                                                              | ***1*** : this is the first frame of the sender's link status **or** the sender's link status fits into a single frame<br /> | ***1*** : this is the last frame of the sender's link status **or** the sender's link status fits into a single frame<br /> |          |

  * **Link status list**

    | Octets   | 2                        | 1                                                            |
    | -------- | ------------------------ | ------------------------------------------------------------ |
    | **Name** | Neighbor network address | [Link status](#link-status-nwk-payload-fields-link-status-list-link-status) |

    * **Link status**

      | Bits            | 0-2                                                     | 3        | 4-6                                                          | 7        |
      | --------------- | ------------------------------------------------------- | -------- | ------------------------------------------------------------ | -------- |
      | **Name**        | Incoming cost                                           | Reserved | Outgoing cost                                                | Reserved |
      | **Description** | the device's estimate of the link cost for the neighbor |          | the value of the outgoing cost field from the neighbor table. |          |
      | **Value**       | ***1~7***                                               |          |                                                              |          |

    

    

    







### Secured NPDU Frame

![image-20210720174850379](#image-20210720174850379)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210720174850379.png)

![image-20210721170329531](#image-20210721170329531)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210721170329531.png)

<font color=red>在NWK的原始帧的Frame Payload中划分出一部分作为Auxiliary
frame header和MIC，不进行加密。剩下的部分加密传输</font>

| Octets: Variable                  | 14                                                           | Variable          | Variable                               |
| --------------------------------- | ------------------------------------------------------------ | ----------------- | -------------------------------------- |
| [Original NWK header](#nwk-frame) | [Auxiliary Frame Header](#nwk-secured-npdu-frame-auxiliary-frame-header) | Encrypted payload | Encrypted message integrity code (MIC) |

####  2.3.1 Auxiliary Frame Header (Security Header)

| Octets: 1                                                    | 4             | 0/8                                                          | 0/1                                                          |
| ------------------------------------------------------------ | ------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| [Security Control](#nwk-secured-npdu-frame-auxiliary-frame-header-security-control) | Frame counter | [Source address](#nwk-secured-npdu-frame-auxiliary-frame-header-source-address) | [Key sequence number](#nwk-secured-npdu-frame-auxiliary-frame-header-key-sequence-number) |

##### ** 2.3.1.1 Security Control**

| Bit: 0-2                                                     | 3-4                                                          | 5                                                            | 6-7      |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- |
| [Security level](#nwk-secured-npdu-frame-auxiliary-frame-header-security-control-security-level) | [Key identifier](#nwk-secured-npdu-frame-auxiliary-frame-header-security-control-key-identifier) | [Extended nonce](#nwk-secured-npdu-frame-auxiliary-frame-header-security-control-extended-nonce) | Reserved |

- **Security level**

![image-20210720190037644](#image-20210720190037644)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210720190037644.png)

- **Key identifier**

  ![image-20210720191827940](#image-20210720191827940)(/home/zhoushuai/.config/Typora/typora-user-images/image-20210720191827940.png)

- **Extended nonce**

| Value   | Option                                                  |
| ------- | ------------------------------------------------------- |
| ***1*** | sender address field of the auxiliary header is present |
| ***0*** | otherwise                                               |

##### ** 2.3.1.3 Source address**

| Value                                                        | Option                                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| ***NONE***                                                   | [Extended nonce](#nwk-secured-npdu-frame-auxiliary-frame-header-security-control-extended-nonce) == ***0*** |
| extended 64-bit address of the device responsible for securing the frame | [Extended nonce](#nwk-secured-npdu-frame-auxiliary-frame-header-security-control-extended-nonce) == ***1*** |

##### ** 2.3.1.4 Key sequence number**

| Value (Octets: 0/1)                                          | Option                                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| the key sequence number of the network key used to secure the frame. | [Key identifier](#nwk-secured-npdu-frame-auxiliary-frame-header-security-control-key-identifier) == ***01*** |
| ***NONE***                                                   | otherwise                                                    |

---

# 