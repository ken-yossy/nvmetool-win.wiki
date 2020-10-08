# Sample data

Following data is retrieved from Samsung 970 EVO Plus<sup>[1]</sup>, right after PSID revert.

```
        00  01  02  03  04  05  06  07   08  09  0A  0B  0C  0D  0E  0F
        ---------------------------------------------------------------
 0x000  00  00  00  B4  00  00  00  01   00  00  00  00  00  00  00  00   ........ ........
 0x010  00  00  00  00  00  00  00  00   00  00  00  00  00  00  00  00   ........ ........
 0x020  00  00  00  00  00  00  00  00   00  00  00  00  00  00  00  00   ........ ........
 0x030  00  01  01  0C  11  00  00  00   00  00  00  00  00  00  00  00   ........ ........
 0x040  00  02  10  0C  09  00  00  00   00  00  00  00  00  00  00  00   ........ ........
 0x050  00  03  10  1C  01  00  00  00   00  00  00  00  00  00  02  00   ........ ........
 0x060  00  00  00  00  00  00  00  08   00  00  00  00  00  00  00  00   ........ ........
 0x070  02  02  10  0C  00  00  00  09   00  A0  00  00  00  00  00  01   ........ ........
 0x080  02  03  10  10  10  04  00  01   00  00  04  00  09  00  00  00   ........ ........
 0x090  00  00  00  00  04  02  10  0C   02  01  00  00  00  00  00  00   ........ ........
 0x0A0  00  00  00  00  04  03  10  10   80  00  00  00  00  00  00  09   ........ ........
 0x0B0  00  00  00  09  00  00  00  08   00  00  00  00  00  00  00  00   ........ ........
```

# How to interpret
Level 0 Discovery header (48 bytes) exists at the head of Level 0 Discovery Data.

After the header, Feature Descriptor(s) are located.

Each Feature Descriptor has own Feature Code, for example, the code of TPer Feature is 1h, so you can find what type of feature descriptor is located right after.
 
According to the TCG spec<sup>[2][3][4][5][6]</sup>, this data is interpreted as follows.

## Byte [47:0]: Level 0 Discovery Header (48 bytes)

| Byte | Bit | Description | Data (Hex) | Data (Dec) | Note |
| ---: | --: | :---------- | ---------: | ---------: | :--- |
| 3:0 |  | Length of Parameter Data | B4h | 180 | Byte [183:4] = 180 bytes |
| 7:4 |  | Data structure revision  | 1h | 1 | |
| 15:8 |  | Reserved                | 0h | 0 | |
| 47:16 |  | Vendor Specific | 0h | 0 | |

## Byte [63:48]: TPer Feature Descriptor (16 bytes)

| Byte | Bit | Description | Data (Hex) | Data (Dec) | Note |
| ---: | --: | :---------- | ---------: | ---------: | :--- |
| 49:48 | | Feature Code | 1h |  | indicates TPer Feature Descriptor |
|    50 | 3:0 | Reserved  | 0h | 0 | |
|    50 | 7:4 | Version  | 1h | 1 | |
| 51    | | Length                | Ch | 12 | Byte [63:52] = 12 bytes |
| 52 | 0 | Sync Supported | 1h | 1 | |
| 52 | 1 | Async Supported | 0h | 0 | |
| 52 | 2 | ACK/NAK Supported | 0h | 0 | |
| 52 | 3 | Buffer Mgmt Supported | 0h | 0 | |
| 52 | 4 | Streaming Supported | 1h | 1 | |
| 52 | 5 | Reserved | 0h | 0 | |
| 52 | 6 | ComID Mgmt Supported | 0h | 0 | |
| 52 | 7 | Reserved | 0h | 0 | |
| 63:53 | | Reserved | 0h | 0 | |

## Byte [79:64]: Locking Feature Descriptor (16 bytes)

| Byte | Bit | Description | Data (Hex) | Data (Dec) | Note |
| ---: | --: | :---------- | ---------: | ---------: | :--- |
| 65:64 | | Feature Code | 2h |  | indicates Locking Feature Descriptor |
|    66 | 3:0 | Reserved  | 0h | 0 | |
|    66 | 7:4 | Version  | 1h | 1 | |
| 67    | | Length                | Ch | 12 | Byte [79:68] = 12 Byte|
| 68 | 0 | Locking Supported | 1h | 1 | |
| 68 | 1 | Locking Enabled | 0h | 0 | |
| 68 | 2 | Locked | 0h | 0 | |
| 68 | 3 | Media Encryption | 1h | 1 | |
| 68 | 4 | MBR Enabled | 0h | 0 | |
| 68 | 5 | MBR Done | 0h | 0 | |
| 68 | 7:6 | Reserved | 0h | 0 | |
| 79:69 | | Reserved | 0h | 0 | |

## Byte [111:80]: Geometry Reporting Feature Descriptor (32 bytes)

| Byte | Bit | Description | Data (Hex) | Data (Dec) | Note |
| ---: | --: | :---------- | ---------: | ---------: | :--- |
| 81:80 | | Feature Code | 3h |  | indicates Geometry Reporting Feature Descriptor |
|    82 | 3:0 | Reserved  | 0h | 0 | |
|    82 | 7:4 | Version  | 1h | 1 | |
| 83    | | Length                | 1Ch | 28 | byte [111:84] = 28 bytes |
| 84 | 0 | ALIGN | 1h | 1 | |
| 84 | 7:1 | Reserved | 0h | 0 | |
| 91:85 |  | Reserved | 0h | 0 | |
| 95:92 |  | Logical Block Size | 200h | 512 | sector size (in byte) |
| 103:96 |  | Alignment Granularity | 8h | 8 | number of logical blocks |
| 111:104 | | Lowest Aligned LBA | 0h | 0 | |

## Byte [127:113]: DataStore Table Feature Descriptor (16 bytes)

| Byte | Bit | Description | Data (Hex) | Data (Dec) | Note |
| ---: | --: | :---------- | ---------: | ---------: | :--- |
| 113:112 | | Feature Code | 202h |  | indicates DataStore Table Feature Descriptor |
|    114 | 3:0 | Reserved  | 0h | 0 | |
|    114 | 7:4 | Version  | 1h | 1 | |
| 115    | | Length                | Ch | 12 | Byte [127:116] = 12 Byte |
| 117:116 |  | Reserved | 0h | 0 | |
| 119:118 |  | Maximum number of DataStore tables | 9h | 9 | |
| 123:120 |  | Maximum total size of DataStore tables | A00000h | 10485760 | 10 MiB |
| 127:124 |  | DataStore table size alignment | 1h | 1 | in byte |

## Byte [147:128]: Opal SSC V2.00 Feature Descriptor (20 bytes)

| Byte | Bit | Description | Data (Hex) | Data (Dec) | Note |
| ---: | --: | :---------- | ---------: | ---------: | :--- |
| 129:128 | | Feature Code | 203h |  | indicates Opal SSC V2.00 Feature Descriptor |
|    130 | 3:0 | Reserved  | 0h | 0 | |
|    130 | 7:4 | Version  | 1h | 1 | |
| 131    | | Length                | 10h | 16 | Byte [147:132] = 16 Byte |
| 133:132 |  | Base ComID | 1004h | 4100 | vendor unique value |
| 135:134 |  | Number of ComIDs | 1h | 1 | `1' is minimum value |
|     136 | 0 | Range Crossing Behavior | 0h | 0 | this SSD supports commands addressing consecutive LBAs in more than one LBA range if all the LBA ranges addressed are unlocked. |
|     136 | 7:1 | Reserved | 0h | 0 | for future common SSC parameters |
| 138:137 |  | Number of Locking SP Admin Authorities Supported | 4h | 4 | `4' is minimum value |
| 140:139 |  | Number of Locking SP User Authorities Supported | 9h | 9 | minimum value is `8' |
| 141 |  | Initial C_PIN_SID PIN Indicator | 0h | 0 | initial C_PIN_SID PIN value is equal to the C_PIN_MSID PIN value |
| 142 |  | Behavior of C_PIN_SID PIN upon TPer Revert | 0h | 0 |  The C_PIN_SID PIN value becomes the value of the C_PIN_MSID PIN column after successful invocation of Revert on the Admin SP's object in the ```SP``` table |
| 147:143 | | Reserved | | | for future common SSC parameters |

## Byte [163:148]: Block SID Authentication Descriptor (16 bytes)

| Byte | Bit | Description | Data (Hex) | Data (Dec) | Note |
| ---: | --: | :---------- | ---------: | ---------: | :--- |
| 149:148 | | Feature Code | 402h |  | indicates Block SID Authentication Descriptor |
|    150 | 3:0 | Reserved  | 0h | 0 | |
|    150 | 7:4 | Version  | 1h | 1 | |
| 151    | | Length                | Ch | 12 | Byte [163:152] = 12 Byte |
| 152 |  0 | SID Value State | 0h | 0 | C_PIN_SID object's PIN column value is equal to the C_PIN_MSID object's PIN column value |
| 152 |  1 | SID Blocked State | 1h | 1 | authentication of the SID authority is currently blocked due to the Block SID Authentication command |
| 152 | 7:2| Reserved | 0h | 0 | |
| 153 |  0 | Hardware Reset | 1h | 1 | Hardware Reset was selected to be able to clear the SID Authentication block |
| 153 | 7:1| Reserved | 0h | 0 |  |
| 163:154 |  | Reserved | 0h | 0 |  |

## Byte [183:164]: Configurable Namespace Locking Feature Descriptor (20 bytes)

| Byte | Bit | Description | Data (Hex) | Data (Dec) | Note |
| ---: | --: | :---------- | ---------: | ---------: | :--- |
| 165:164 | | Feature Code | 403h | | indicates Configurable Namespace Locking Feature Descriptor |
|    166 | 3:0 | Reserved  | 0h | 0 | |
|    166 | 7:4 | Version  | 1h | 1 | |
| 167    | | Length                | 10h | 16 | Byte [183:168] = 16 Byte |
| 168 |  5:0 | Reserved | 0h | 0 | |
| 168 |  6 | Range_P | 0h | 0 | the Locking table does not contain any Namespace Non-Global Range Locking objects |
| 168 |  7 | Range_C | 1h | 1 | supports Namespace Non-Global Range Locking objects |
| 171:169 |   | Reserved | 0h | 0 |  |
| 175:172 | | Maximum Key Count | 9h | 9 | |
| 179:176 |  | Unused Key Count | 9h | 9 | |
| 183:180 | | Maximum Ranges Per Namespace | 8h | 8 |  |

# Acknowledgement

I appreciate Jason to comments and suggestions in [issue #2](https://github.com/ken-yossy/nvmetool-win/issues/2).
 
# Reference

[1] Samsung, _"[970 EVO Plus](https://www.samsung.com/semiconductor/minisite/jp/ssd/consumer/970evoplus/)"_, retrieved on September 26, 2020

[2] Trusted Computing Group, _"TCG Storage Architecture Core Specification"_, Version 2.01, Revision 1.00, August, 2015

[3] Trusted Computing Group, _"TCG Storage Security Subsystem Class: Opal"_, Version 2.01, Revision 1.00, August, 2015

[4] Trusted Computing Group, _"TCG Storage Opal SSC Feature Set: Additional DataStore Tables"_, Version 1.00, Revision 1.00, February, 2012

[5] Trusted Computing Group, _"TCG Storage Feature Set: Block SID Authentication"_, Version 1.00, Revision 1.00, August, 2015

[6] Trusted Computing Group, _"TCG Storage Opal SSC Feature Set: Configurable Namespace Locking"_, Version 1.00, Revision 1.31, Work in Progress, April, 2018