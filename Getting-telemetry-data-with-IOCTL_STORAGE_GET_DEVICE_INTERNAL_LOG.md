_writing in progress_

# Abstract

NVMe specification<sup>[1]</sup> defines two kinds of telemetry data; Host-Initiated and Controller-Initiated.

In [2], it is said that multiple ways to retrieve are supported in Windows 10. 

A straight forward way to do it is issuing `DeviceIoControl()` with `IOCTL_STORAGE_QUERY_PROPERTY`; the same as other log pages (ex. SMART / Health Information Log Page).

As far as I have tested, it is not able to issue a `Get Log Page` command with Log Identifier = `07h` (Telemetry Host-Initiated) and "Create Telemetry Host-Initiated Data" = `1b`.

But in [2], we can find the following description.
 
> For host telemetry, this is also available through IOCTL_STORAGE_GET_DEVICE_INTERNAL_LOG starting with Windows 10, version 2004.

And [@tim-oleksii](https://github.com/tim-oleksii) said "Create Telemetry Host-Initiated Data" bit can be set to `1b` by issuing `Get Log Page` command with `IOCTL_STORAGE_GET_DEVICE_INTERNAL_LOG`.

In this page, procedure and behavior of Windows along issuing `DeviceIoControl()` with `IOCTL_STORAGE_GET_DEVICE_INTERNAL_LOG`, and requirements for storage to successfully response to the request (command) that I found are summarized.

# Note

The content of this page includes descriptions that are not confirmed by official specification(s).

So it includes many guesses based on the observations from results of experiments. 

# Environment

I used qemu<sup>[3]</sup> emulated NVMe storage, it was attached to Windows 10 Insider Preview (build 20175) as a guest OS on qemu.

```
---------------------------------------------
| Qemu                                      |
| -------------- emulated  ---------------- |
| |            | PCIe/NVMe |              | |
| | Windows 10 |===========| emulated     | |
| |            | -> cmd    | NVMe storage | |
| -------------- <- resp   ---------------- |
---------------------------------------------
```
All changes and customizes to the behaviors of storage are made to the emulation codes of NVMe storage in qemu.

These are going to be pushed to [an another repository](https://github.com/ken-yossy/nvme-model-for-qemu) soon.

# Behavior of Windows 10

## Overview

When `DeviceIoControl()` with `IOCTL_STORAGE_GET_DEVICE_INTERNAL_LOG` targeted to NVMe storage is issued, Windows' inbox NVMe device driver ("the device driver") issues `Get Log Page` command **multiple times** if telemetry data is available. 

The first command is with "Create Telemetry Host-Initiated Data" is set to `1b`, and others are with "Create Telemetry Host-Initiated Data" is set to `0b`.

It seems that Windows tries to initiate telemetry logging at first, and to retrieve existing telemetry data after that (devided into multiple times if needed).

And NVMe storage needs to create the response data format for the first command to be adapted to Windows' expected data, not to the one NVMe specification defines.

Note that, the device driver does not use "Log Page Offset Lower" (LPOL) and "Log Page Offset Upper" (LPOU) for commands, so the value of "Create Telemetry Host-Initiated Data" is the only way to distinguish the device driver requests telemetry header or telemetry data.

## Response Data Format
In [4], it is said that the response data format for `DeviceIoControl()` with `IOCTL_STORAGE_GET_DEVICE_INTERNAL_LOG` is `DEVICE_INTERNAL_STATUS_DATA`.

Structure `DEVICE_INTERNAL_STATUS_DATA` is defined as follows<sup>[5]</sup>.
```
typedef struct _DEVICE_INTERNAL_STATUS_DATA {
  ULONG     Version;
  ULONG     Size;
  ULONGLONG T10VendorId;
  ULONG     DataSet1Length;
  ULONG     DataSet2Length;
  ULONG     DataSet3Length;
  ULONG     DataSet4Length;
  UCHAR     StatusDataVersion;
  UCHAR     Reserved[3];
  UCHAR     ReasonIdentifier[128];
  ULONG     StatusDataLength;
  UCHAR     StatusData[ANYSIZE_ARRAY];
} DEVICE_INTERNAL_STATUS_DATA, *PDEVICE_INTERNAL_STATUS_DATA;
```
The data layout of this structure is similar but DIFFERENT from the "Telemetry Host-Initiated Log" defined in NVMe spec.

The following C-style structure is the "Telemetry Host-Initiated Log" defined in NVMe spec.

```
typedef struct _Telemetry_Host_Initiated_Log {
  uint8_t   log_identifier; // shall be set to 07h
  uint8_t   reserved0[4];
  uint8_t   ieee[3];
  uint16_t  data_area_1_last_block;
  uint16_t  data_area_2_last_block;
  uint16_t  data_area_3_last_block;
  uint8_t   reserved1[368];
  uint8_t   ctlr_initiated_data_available;
  uint8_t   ctlr_initiated_data_gen_num;
  uint8_t   reason_identifier[128];
  uint8_t   host_initiated_data_block; // real data block follows
};
```
You can find the two format are similar but different...

The response for the first command should follow the data format of the structure `DEVICE_INTERNAL_STATUS_DATA`, and the one for others is seemed to be not specified (treated as raw data).

# Requirements for NVMe storage to successfully respond to the command

To successfully respond to the `Get Log Page` command for "Telemetry Host-Initiated" with "Create Telemetry Host-Initiated Data" is set to `1b` from the device driver (the first command), NVMe storage should not send the response data followed by the NVMe spec as mentioned above.

Only one thing is needed; the value of `DEVICE_INTERNAL_STATUS_DATA.T10VendorId` is properly set.

1. Allocate memory for the structure `DEVICE_INTERNAL_STATUS_DATA`
2. `DEVICE_INTERNAL_STATUS_DATA.T10VendorId` is properly set
3. Send the data to host

That's all.....it is ok that the values other than `DEVICE_INTERNAL_STATUS_DATA.T10VendorId` is set to zero.

As far as I tested, the _proper value_ for `DEVICE_INTERNAL_STATUS_DATA.T10VendorId` is `0x100000000`. Perhaps, it is one of the _proper values_. With `0x0`, `DeviceIoControl()` returns error. I'm afraid that the value of the member should be the official assigned value...

# Acknowledgement

I appreciate [@tim-oleksii](https://github.com/tim-oleksii) to comments and sample code in [issue #6](https://github.com/ken-yossy/nvmetool-win/issues/6). 
 
# Reference

[1] NVM Express, _"NVM Express<sup>TM</sup> Base Specification"_, Revision 1.3d, March 20, 2019

[2] Microsoft, _"[StorNVMe feature support](https://docs.microsoft.com/en-us/windows-hardware/drivers/storage/stornvme-feature-support)"_, retrieved October 7, 2020

[3] _[Qemu](https://www.qemu.org/)_, retrieved October 7, 2020

[4] Microsoft, _"[IOCTL_STORAGE_GET_DEVICE_INTERNAL_LOG IOCTL (ntddstor.h)](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddstor/ni-ntddstor-ioctl_storage_get_device_internal_log)"_, retrieved October 7, 2020

[5] Microsoft, _"[DEVICE_INTERNAL_STATUS_DATA structure (ntddstor.h)](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddstor/ns-ntddstor-device_internal_status_data)"_, retrieved October 7, 2020