# Identify Controller Data

Note: Serial Number is masked

The most significant feature that this drive supports is Host Memory Buffer (HMB).

But this drive does not support Cryptographic Erase, and no low power state is supported.

```
[M] PCI Vendor ID (VID): 0x126F
[M] PCI Subsystem Vendor ID (SSVID): 0x126F
[M] SerialNumber (SN): ----
[M] Model Number (MN): BIOSTAR M700-256GB
[M] Firmware Revision (FR): S0614B0
[M] Recommended Arbitration Burst (RAB): 6 (means 64)
[M] IEEE OUI Identifier (IEEE): 00-00-00
[O] Controller Multi-Path I/O and Namespace Sharing Capabilities (CMIC):
        bit [      2] 0 = Associated with a PCI Function or a Fabrics connection
        bit [      1] 0 = Contains only a single controller
        bit [      0] 0 = Contains only a single NVM subsystem port
[M] Maximum Data Transfer Size (MDTS): 6 (means 64)
[M] Controller ID (CNTLID): 0x1
[M] Version (VER): 0x10300 (NVMe Revision 1.3.0)
[M] RTD3 Resume Latency (RTD3R): 150000 (usec)
[M] RTD3 Entry Latency (RTD3E): 80000 (usec)
[M] Optional Asynchronous Events Supported (OAES):
        bit [      9] 1 = Supports sending Firmware Activation Notices
        bit [      8] 0 = Does not support the Namespace Attribute Notices event nor the associated Changed Namespace List log page
[M] Controller Attributes (CTRATT):
        bit [      1] 0 = Does not support host control of whether the controller may exceed the power of a non-operational state for the purpose of executing controller initiated background operations in a non-operational state
        bit [      0] 0 = Does not support a 128-bit Host Identifier
[O] FRU Globally Unique Identifier (FGUID): (not implemented)
[M] Optional Admin Command Support (OACS):
        bit [      8] 0 = Does not support the Doorbell Buffer Config command
        bit [      7] 0 = Does not support the Virtualization Management command
        bit [      6] 0 = Does not support the NVMe-MI Send and NVMe-MI Receive commands
        bit [      5] 0 = Does not support Directives
        bit [      4] 0 = Does not support the Device Self-test command
        bit [      3] 0 = Does not support the Namespace Management and Namespace Attachment commands
        bit [      2] 1 = Supports the Firmware Commit and Firmware Image Download commands
        bit [      1] 1 = Supports the Format NVM command
        bit [      0] 1 = Supports the Security Send and Security Receive commands
[M] Abort Command Limit (ACL): 4 (means 5)
[M] Asynchronous Event Request Limit (AERL): 7 (means 8)
[M] Firmware Updates (FRMW):
        bit [      4] 1 = Supports firmware activation without a reset
        bit [  3:  1] 1 = The number of firmware slots that the controller supports
        bit [      0] 0 = The first firmware slot (slot 1) is read/write
[M] Log Page Attributes (LPA):
        bit [      3] 0 = Does not support the Telemetry Host-Initiated and Telemetry Controller-Initiated log pages and sending Telemetry Log Notices
        bit [      2] 0 = Does not support extended data for Get Log Page
        bit [      1] 1 = Supports the Commands Supported and Effects log page
        bit [      0] 1 = Supports the SMART / Health information log page on a per namespace basis
[M] Error Log Page Entries (ELPE): 63 (means 64)
[M] Number of Power States Support (NPSS): 0 (means 1)
[M] Admin Vendor Specific Command Configuration (AVSCC):
        bit [      0] 0 = The format of all Admin Vendor Specific Commands are vendor specific
[O] Autonomous Power State Transition Attributes (APSTA):
        bit [      0] 1 = Supports autonomous power state transitions
[M] Warning Composite Temperature Threshold (WCTEMP): 343 = 343 (K), 70 (C)
[M] Critical Composite Temperature Threshold (CCTEMP): 353 = 353 (K), 80 (C)
[O] Maximum Time for Firmware Activation (MTFA): 100 = 10000 msec
[O] Host Memory Buffer Preferred Size (HMPRE): 16384 = 65536 KiB
[O] Host Memory Buffer Minimum Size (HMMIN): 8192 = 32768 KiB
[O] Replay Protected Memory Block Support (RPMBS):
        bit [  2:  0] 0 = Does not support RPMB
[O] Extended Device Self-test Time (EDSTT): 0 = DST is not supported
[O] Device Self-test Options (DSTO): 0 = DST is not supported
[M] Firmware Update Granularity (FWUG): 04h = means 16 KiB
[M] Keep Alive Support (KAS): 0 = Not supported
[O] Host Controlled Thermal Management Attributes (HCTMA):
        bit [      0] 1 = Supports host controlled thermal management
[O] Minimum Thermal Management Temperature (MNTMT): 0 = Does not report this field
[O] Maximum Thermal Management Temperature (MXTMT): 0 = Does not report this field
[O] Sanitize Capabilities (SANICAP): 0 = The Sanitize command is not supported
[M] Submission Queue Entry Size (SQES):
        bit [  7:  4] 6 = 64 bytes = The maximum Submission Queue entry size when using the NVM Command Set
        bit [  3:  0] 6 = 64 bytes = The required Submission Queue Entry size when using the NVM Command Set
[M] Completion Queue Entry Size (SQES):
        bit [  7:  4] 4 = 16 bytes = The maximum Completion Queue entry size when using the NVM Command Set
        bit [  3:  0] 4 = 16 bytes = The required Completion Queue Entry size when using the NVM Command Set
[M] Maximum Outstanding Commands (MAXCMD): 0 = unused
[M] Number of Namespaces (NN): 1
[M] Optional NVM Command Support (ONCS):
        bit [      6] 0 = Does not support the Timestamp feature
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
        bit [      0] 1 = Format operation applies to all namespaces
[M] Volatile Write Cache (VWC):
        bit [      0] 1 = A volatile write cache is present
[M] Atomic Write Unit Normal (AWUN): 0000h = 1 sector(s)
[M] Atomic Write Unit Power Fail (AWUPF): 0000h = 1 sector(s)
[M] NVM Vendor Specific Command Configuration (NVSCC):
        bit [      0] 0 = The format of all NVM Vendor Specific Commands are vendor specific
[O] Atomic Compare & Write Unit (ACWU): 0 = Compare and Write is not a supported in fused command
[O] SGL Support (SGLS):
        bit [  1:  0] 0 = SGLs are not supported
[M] NVM Subsystem NVMe Qualified Name (SUBNQN):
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
        bit [ 95: 64] 0 = Exit Latency (EXLAT) is not reported
        bit [ 63: 32] 0 = Entry Latency (ENLAT) is not reported
        bit [     25] 0 = Operational state
        bit [     24] 0 = Max Power Scale (MXPS) is 0.01 W (10 mW)
        bit [ 15:  0] 900 = Maximum Power (MP) is 9000.00 (mW)
```

# Identify Namespace Data

```
[M] Namespace Size (NSZE): 500118192 (sectors)
[M] Namespace Capacity (NCAP): 500118192 (sectors)
[M] Namespace Utilization (NUSE): 500118192 (sectors)
[M] Namespace Features (NSFEAT):
        bit [      3] 0 = NGUID and EUI64 may be reused.
        bit [      2] 1 = Supports the Deallocated or Unwritten Logical Block error.
        bit [      1] 0 = Use AWUN, AWUPF, and ACWU.
        bit [      0] 0 = Does not support thin provisioning.
[M] Number of LBA Formats (NLBAF): 0 = Supports 1 format(s).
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
        bit [      3] 0 = Does not support the Deallocate bit in the Write Zeroes command for this namespace.
        bit [  2:  0] 0 = The read behavior is not reported.
[O] Namespace Atomic Write Unit Normal (NAWUN): 0 (The same size as that reported in the AWUN field)
[O] Namespace Atomic Write Unit Power Fail (NAWUPF): 0 (The same size as that reported in the AWUPF field)
[O] Namespace Atomic Compare & Write Unit (NACWU): 0 (The same size as that reported in the ACWU field)
[O] Namespace Atomic Boundary Size Normal (NABSN): 0 (There are no atomic boundaries for normal write operations.)
[O] Namespace Atomic Boundary Offset (NABO): 0
[O] Namespace Atomic Boundary Size Power Fail (NABSPF): 0 (There are no atomic boundaries for power fail or error conditions.)
[O] Namespace Optimal IO Boundary (NOIOB): 0 (No optimal IO boundary is reported.)
[O] NVM Capacity (NVMCAP): 1885548180320 (bytes)
[O] Namespace Globally Unique Identifier (NGUID):
        byte [ 15: 11] 0000000000 (Extension identifer assigned by the vendor)
        byte [ 10:  8] 000000 (Organizationally Unique Identifier (OUI))
        byte [  7:  0] 0000000000000000 (Vendor specific extension identifier)
[O] IEEE Extended Unique Identifier (EUI64):
        byte [  7:  3] 0000000000 (Extension identifer assigned by the vendor)
        byte [  2:  0] 010000 (Organizationally Unique Identifier (OUI))
[M] LBA Format 0 Support (LBAF0):
        bit [ 25: 24] 0 = Relative Performance (RP): Best performance
        bit [ 23: 16] 9 = LBA Data Size (LBADS): 512 bytes / sector
        bit [ 15:  0] 0 = Metadata Size (MS): 0 bytes
```