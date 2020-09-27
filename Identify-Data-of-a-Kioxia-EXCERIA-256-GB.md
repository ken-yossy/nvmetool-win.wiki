# Identify Controller Data

Note: Serial Number and NVM Subsystem NVMe Qualified Name (partially) are masked.

This drive supports Telemetry feature as bit 3 of LPA field 4 says.

```
[M] PCI Vendor ID (VID): 0x1E0F
[M] PCI Subsystem Vendor ID (SSVID): 0x1E0F
[M] SerialNumber (SN): ----
[M] Model Number (MN): KIOXIA-EXCERIA SSD
[M] Firmware Revision (FR): ECFA12.7
[M] Recommended Arbitration Burst (RAB): 1 (means 2)
[M] IEEE OUI Identifier (IEEE): 8C-E3-8E
[O] Controller Multi-Path I/O and Namespace Sharing Capabilities (CMIC):
        bit [      2] 0 = Associated with a PCI Function or a Fabrics connection
        bit [      1] 0 = Contains only a single controller
        bit [      0] 0 = Contains only a single NVM subsystem port
[M] Maximum Data Transfer Size (MDTS): 9 (means 512)
[M] Controller ID (CNTLID): 0x1
[M] Version (VER): 0x10300 (NVMe Revision 1.3.0)
[M] RTD3 Resume Latency (RTD3R): 10000000 (usec)
[M] RTD3 Entry Latency (RTD3E): 10000000 (usec)
[M] Optional Asynchronous Events Supported (OAES):
        bit [      9] 1 = Supports sending Firmware Activation Notices
        bit [      8] 0 = Does not support the Namespace Attribute Notices event nor the associated Changed Namespace List log page
[M] Controller Attributes (CTRATT):
        bit [      1] 1 = Supports host control of whether the controller may temporarily exceed the power of a non-operational power state for the purpose of executing controller initiated background operations in a non-operational power state
        bit [      0] 0 = Does not support a 128-bit Host Identifier
[O] FRU Globally Unique Identifier (FGUID): (not implemented)
[M] Optional Admin Command Support (OACS):
        bit [      8] 0 = Does not support the Doorbell Buffer Config command
        bit [      7] 0 = Does not support the Virtualization Management command
        bit [      6] 0 = Does not support the NVMe-MI Send and NVMe-MI Receive commands
        bit [      5] 0 = Does not support Directives
        bit [      4] 1 = Supports the Device Self-test command
        bit [      3] 0 = Does not support the Namespace Management and Namespace Attachment commands
        bit [      2] 1 = Supports the Firmware Commit and Firmware Image Download commands
        bit [      1] 1 = Supports the Format NVM command
        bit [      0] 1 = Supports the Security Send and Security Receive commands
[M] Abort Command Limit (ACL): 3 (means 4)
[M] Asynchronous Event Request Limit (AERL): 3 (means 4)
[M] Firmware Updates (FRMW):
        bit [      4] 1 = Supports firmware activation without a reset
        bit [  3:  1] 1 = The number of firmware slots that the controller supports
        bit [      0] 0 = The first firmware slot (slot 1) is read/write
[M] Log Page Attributes (LPA):
        bit [      3] 1 = Supports the Telemetry Host-Initiated and Telemetry Controller-Initiated log pages and sending Telemetry Log Notices
        bit [      2] 0 = Does not support extended data for Get Log Page
        bit [      1] 1 = Supports the Commands Supported and Effects log page
        bit [      0] 0 = Does not support the SMART / Health information log page on a per namespace basis
[M] Error Log Page Entries (ELPE): 62 (means 63)
[M] Number of Power States Support (NPSS): 4 (means 5)
[M] Admin Vendor Specific Command Configuration (AVSCC):
        bit [      0] 1 = All Admin Vendor Specific Commands use the format defined in the specification
[O] Autonomous Power State Transition Attributes (APSTA):
        bit [      0] 1 = Supports autonomous power state transitions
[M] Warning Composite Temperature Threshold (WCTEMP): 345 = 345 (K), 72 (C)
[M] Critical Composite Temperature Threshold (CCTEMP): 363 = 363 (K), 90 (C)
[O] Maximum Time for Firmware Activation (MTFA): 100 = 10000 msec
[O] Host Memory Buffer Preferred Size (HMPRE): 0 = HMB is not supported
[O] Host Memory Buffer Minimum Size (HMMIN): 0 = HMB is not supported
[O] Replay Protected Memory Block Support (RPMBS):
        bit [  2:  0] 0 = Does not support RPMB
[O] Extended Device Self-test Time (EDSTT): 10 = 10 minutes
[O] Device Self-test Options (DSTO):
        bit [      0] 0 = Supports one device self-test operation per controller at a time
[M] Firmware Update Granularity (FWUG): 01h = means 4 KiB
[M] Keep Alive Support (KAS): 0 = Not supported
[O] Host Controlled Thermal Management Attributes (HCTMA):
        bit [      0] 1 = Supports host controlled thermal management
[O] Minimum Thermal Management Temperature (MNTMT): 343 = 343 (K), 70 (C)
[O] Maximum Thermal Management Temperature (MXTMT): 351 = 351 (K), 78 (C)
[O] Sanitize Capabilities (SANICAP): 0 = The Sanitize command is not supported
[M] Submission Queue Entry Size (SQES):
        bit [  7:  4] 6 = 64 bytes = The maximum Submission Queue entry size when using the NVM Command Set
        bit [  3:  0] 6 = 64 bytes = The required Submission Queue Entry size when using the NVM Command Set
[M] Completion Queue Entry Size (SQES):
        bit [  7:  4] 4 = 16 bytes = The maximum Completion Queue entry size when using the NVM Command Set
        bit [  3:  0] 4 = 16 bytes = The required Completion Queue Entry size when using the NVM Command Set
[M] Maximum Outstanding Commands (MAXCMD): 256
[M] Number of Namespaces (NN): 1
[M] Optional NVM Command Support (ONCS):
        bit [      6] 1 = Supports the Timestamp feature
        bit [      5] 0 = Does not support Reservations
        bit [      4] 1 = Supports the Save field set to a non-zero value in the Set Features command and the Select field set to a non-zero value in the Get Features command
        bit [      3] 1 = Supports the Write Zeroes command
        bit [      2] 1 = Supports the Dataset Management command
        bit [      1] 1 = Supports the Write Uncorrectable command
        bit [      0] 1 = Supports the Compare command
[M] Fused Operation Support (FUSES):
        bit [      0] 0 = Does not support the Compare and Write fused operation
[M] Format NVM Attributes (FNA):
        bit [      2] 0 = Does not support cryptographic erase operation
        bit [      1] 0 = Cryptographic erase or user data erase as part of a format is performed on a per namespace basis.
        bit [      0] 0 = Format operation is specific to a particular namespace.
[M] Volatile Write Cache (VWC):
        bit [      0] 1 = A volatile write cache is present
[M] Atomic Write Unit Normal (AWUN): 00FFh = 256 sector(s)
[M] Atomic Write Unit Power Fail (AWUPF): 0000h = 1 sector(s)
[M] NVM Vendor Specific Command Configuration (NVSCC):
        bit [      0] 1 = All NVM Vendor Specific Commands use the format defined in the specification
[O] Atomic Compare & Write Unit (ACWU): 0 = Compare and Write is not a supported in fused command
[O] SGL Support (SGLS):
        bit [  1:  0] 0 = SGLs are not supported
[M] NVM Subsystem NVMe Qualified Name (SUBNQN): nqn.2019-10.com.kioxia:KIOXIA-EXCERIA SSD:----
[M] Power State 0 Descriptor (PSD0):
        bit [183:182] 0 = Active Power Scale (APS) is not reported
        bit [178:176] 0 = Active Power Workload (APW) is no workload
        bit [175:160] 0 = Active Power (ACTP) is not reported
        bit [151:150] 0 = Idle Power Scale (IPS) is not reported
        bit [143:128] 0 = Idle Power (IDLP) is not reported
        bit [124:120] 0 = Relative Write Latency (RWL)
        bit [116:112] 0 = Relative Write Throughput (RWT)
        bit [108:104] 0 = Relative Read Latency (RRL)
        bit [100: 96] 0 = Relative Read Throughput (RWT)
        bit [ 95: 64] 1 = Exit Latency (EXLAT) is 1 (msec)
        bit [ 63: 32] 1 = Entry Latency (ENLAT) is 1 (msec)
        bit [     25] 0 = Operational state
        bit [     24] 0 = Max Power Scale (MXPS) is 0.01 W (10 mW)
        bit [ 15:  0] 637 = Maximum Power (MP) is 6370.00 (mW)
[O] Power State 1 Descriptor (PSD1):
        bit [183:182] 0 = Active Power Scale (APS) is not reported
        bit [178:176] 0 = Active Power Workload (APW) is no workload
        bit [175:160] 0 = Active Power (ACTP) is not reported
        bit [151:150] 0 = Idle Power Scale (IPS) is not reported
        bit [143:128] 0 = Idle Power (IDLP) is not reported
        bit [124:120] 1 = Relative Write Latency (RWL)
        bit [116:112] 1 = Relative Write Throughput (RWT)
        bit [108:104] 1 = Relative Read Latency (RRL)
        bit [100: 96] 1 = Relative Read Throughput (RWT)
        bit [ 95: 64] 1 = Exit Latency (EXLAT) is 1 (msec)
        bit [ 63: 32] 1 = Entry Latency (ENLAT) is 1 (msec)
        bit [     25] 0 = Operational state
        bit [     24] 0 = Max Power Scale (MXPS) is 0.01 W (10 mW)
        bit [ 15:  0] 552 = Maximum Power (MP) is 5520.00 (mW)
[O] Power State 2 Descriptor (PSD2):
        bit [183:182] 0 = Active Power Scale (APS) is not reported
        bit [178:176] 0 = Active Power Workload (APW) is no workload
        bit [175:160] 0 = Active Power (ACTP) is not reported
        bit [151:150] 0 = Idle Power Scale (IPS) is not reported
        bit [143:128] 0 = Idle Power (IDLP) is not reported
        bit [124:120] 2 = Relative Write Latency (RWL)
        bit [116:112] 2 = Relative Write Throughput (RWT)
        bit [108:104] 2 = Relative Read Latency (RRL)
        bit [100: 96] 2 = Relative Read Throughput (RWT)
        bit [ 95: 64] 1 = Exit Latency (EXLAT) is 1 (msec)
        bit [ 63: 32] 1 = Entry Latency (ENLAT) is 1 (msec)
        bit [     25] 0 = Operational state
        bit [     24] 0 = Max Power Scale (MXPS) is 0.01 W (10 mW)
        bit [ 15:  0] 509 = Maximum Power (MP) is 5090.00 (mW)
[O] Power State 3 Descriptor (PSD3):
        bit [183:182] 0 = Active Power Scale (APS) is not reported
        bit [178:176] 0 = Active Power Workload (APW) is no workload
        bit [175:160] 0 = Active Power (ACTP) is not reported
        bit [151:150] 0 = Idle Power Scale (IPS) is not reported
        bit [143:128] 0 = Idle Power (IDLP) is not reported
        bit [124:120] 3 = Relative Write Latency (RWL)
        bit [116:112] 3 = Relative Write Throughput (RWT)
        bit [108:104] 3 = Relative Read Latency (RRL)
        bit [100: 96] 3 = Relative Read Throughput (RWT)
        bit [ 95: 64] 5000 = Exit Latency (EXLAT) is 5000 (msec)
        bit [ 63: 32] 7000 = Entry Latency (ENLAT) is 7000 (msec)
        bit [     25] 1 = Non-operational state
        bit [     24] 1 = Max Power Scale (MXPS) is 0.0001 W (0.1 mW)
        bit [ 15:  0] 500 = Maximum Power (MP) is 50.00 (mW)
[O] Power State 4 Descriptor (PSD4):
        bit [183:182] 0 = Active Power Scale (APS) is not reported
        bit [178:176] 0 = Active Power Workload (APW) is no workload
        bit [175:160] 0 = Active Power (ACTP) is not reported
        bit [151:150] 0 = Idle Power Scale (IPS) is not reported
        bit [143:128] 0 = Idle Power (IDLP) is not reported
        bit [124:120] 4 = Relative Write Latency (RWL)
        bit [116:112] 4 = Relative Write Throughput (RWT)
        bit [108:104] 4 = Relative Read Latency (RRL)
        bit [100: 96] 4 = Relative Read Throughput (RWT)
        bit [ 95: 64] 36000 = Exit Latency (EXLAT) is 36000 (msec)
        bit [ 63: 32] 13000 = Entry Latency (ENLAT) is 13000 (msec)
        bit [     25] 1 = Non-operational state
        bit [     24] 1 = Max Power Scale (MXPS) is 0.0001 W (0.1 mW)
        bit [ 15:  0] 50 = Maximum Power (MP) is 5.00 (mW)
```

# Identify Namespace Data

Same as WDC SN720 512 GB, it says that 4 KiB / sector is better on performance.

```
[M] Namespace Size (NSZE): 488397168 (sectors)
[M] Namespace Capacity (NCAP): 488397168 (sectors)
[M] Namespace Utilization (NUSE): 488397168 (sectors)
[M] Namespace Features (NSFEAT):
        bit [      3] 0 = NGUID and EUI64 may be reused.
        bit [      2] 0 = Does not support the Deallocated or Unwritten Logical Block error.
        bit [      1] 0 = Use AWUN, AWUPF, and ACWU.
        bit [      0] 0 = Does not support thin provisioning.
[M] Number of LBA Formats (NLBAF): 1 = Supports 2 format(s).
[M] Formatted LBA Size (FLBAS):
        bit [      4] 0 = All of the metadata is transferred as a separate contiguous buffer of data.
        bit [  3:  0] 0 = LBA format is no.0 (LBAF0).
[M] Metadata Capabilities (MC):
        bit [      1] 0 = Does not support the metadata being transferred as part of a separate buffer.
        bit [      0] 0 = Does not support the metadata being transferred as part of an extended data LBA.
[M] End-to-end Data Protection Capabilities (DPC):
        bit [      4] 0 = Does not support protection information transferred as the last eight bytes of metadata.
        bit [      3] 0 = Does not support protection information transferred as the first eight bytes of metadata.
        bit [      2] 0 = Does not support Protection Information Type 3.
        bit [      1] 0 = Does not support Protection Information Type 2.
        bit [      0] 0 = Does not support Protection Information Type 1.
[M] End-to-end Data Protection Settings (DPS):
        bit [      3] 0 = The protection information, if enabled, is transferred as the last eight bytes of metadata.
        bit [  2:  0] 0 = Protection information is not enabled.
[O] Namespace Multi-path I/O and Namespace Sharing Capabilities (NMIC):
        bit [      0] 0 = Is a private namespace and is able to be attached to only one controller at a time.
[O] Reservation Capabilities (RESCAP):
        bit [  7:  0] 00h = Does not support Reservations
[O] Format Progress Indicator (FPI):
        bit [      7] 0 = Does not support the Format Progress Indicator.
[O] Deallocate Logical Block Features (DLFEAT):
        bit [      4] 0 = The Guard field for the deallocated logical blocks that contain protection information is set to FFFFh.
        bit [      3] 1 = Supports the Deallocate bit in the Write Zeroes command for this namespace.
        bit [  2:  0] 1 = A deallocated logical block returns all bytes cleared to 0h
[O] Namespace Atomic Write Unit Normal (NAWUN): 0 (The same size as that reported in the AWUN field)
[O] Namespace Atomic Write Unit Power Fail (NAWUPF): 0 (The same size as that reported in the AWUPF field)
[O] Namespace Atomic Compare & Write Unit (NACWU): 0 (The same size as that reported in the ACWU field)
[O] Namespace Atomic Boundary Size Normal (NABSN): 0 (There are no atomic boundaries for normal write operations.)
[O] Namespace Atomic Boundary Offset (NABO): 0
[O] Namespace Atomic Boundary Size Power Fail (NABSPF): 0 (There are no atomic boundaries for power fail or error conditions.)
[O] Namespace Optimal IO Boundary (NOIOB): 0 (No optimal IO boundary is reported.)
[O] NVM Capacity (NVMCAP): 2216468735440 (bytes)
[O] Namespace Globally Unique Identifier (NGUID):
        byte [ 15: 11] 0300356D25 (Extension identifer assigned by the vendor)
        byte [ 10:  8] 8CE38E (Organizationally Unique Identifier (OUI))
        byte [  7:  0] 0000000000000000 (Vendor specific extension identifier)
[O] IEEE Extended Unique Identifier (EUI64):
        byte [  7:  3] 0300356D25 (Extension identifer assigned by the vendor)
        byte [  2:  0] 8CE38E (Organizationally Unique Identifier (OUI))
[M] LBA Format 0 Support (LBAF0):
        bit [ 25: 24] 2 = Relative Performance (RP): Good performance
        bit [ 23: 16] 9 = LBA Data Size (LBADS): 512 bytes / sector
        bit [ 15:  0] 0 = Metadata Size (MS): 0 bytes
[O] LBA Format 1 Support (LBAF1):
        bit [ 25: 24] 1 = Relative Performance (RP): Better performance
        bit [ 23: 16] 12 = LBA Data Size (LBADS): 4096 bytes / sector
        bit [ 15:  0] 0 = Metadata Size (MS): 0 bytes
```