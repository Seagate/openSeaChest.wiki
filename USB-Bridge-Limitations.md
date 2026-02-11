# USB Bridge Limitations

USB to SATA, USB to NVMe, and legacy USB to PATA bridge adapters introduce significant complexity when attempting to communicate with storage devices. This page documents known limitations, compatibility data, and workarounds that openSeaChest has implemented over years of testing and real-world use.

---

## 📑 Table of Contents

- [Why USB Bridges Are Complex](#why-usb-bridges-are-complex)
- [Understanding USB Bridge Compatibility](#understanding-usb-bridge-compatibility)
- [Passthrough Hack Abbreviation Reference](#passthrough-hack-abbreviation-reference)
- [Known USB Bridge Compatibility Data](#known-usb-bridge-compatibility-data)
- [Using openSeaChest_PassthroughTest](#using-openseachest_passthroughtest)
- [Contributing Your Findings](#contributing-your-findings)

---

## Why USB Bridges Are Complex

USB bridge adapters translate between USB protocols and storage device protocols (ATA, SCSI, NVMe). This translation layer introduces numerous compatibility issues:

**Standards Evolution:**
- **Pre-SAT Era (Legacy):** Each bridge chip vendor implemented proprietary ATA passthrough methods (Cypress, Prolific, TI, NEC, JMicron, Sunplus, etc.)
- **SAT Era (Modern):** SCSI to ATA Translation (SAT) became the standard for USB to SATA adapters
- **NVMe Era (Current):** No standardized SCSI to NVMe passthrough exists yet. T10 is developing the SNT (SCSI to NVMe Translation) specification, which includes a placeholder for passthrough command(s), but the passthrough definition is not yet complete. Currently, vendors use proprietary methods (JMicron, ASMedia, RealTek)

**Manufacturer Testing and Compliance:**

USB bridge manufacturers design their products to **pass the minimum compliance testing required by operating system vendors**. This ensures basic functionality: reading and writing data to storage devices. The typical minimum command set for mass storage device compliance includes:

- **Always Required:** Inquiry, Test Unit Ready, Request Sense, Read (10), Read (16), Write (10), Write (16)
- **Often Required:** Verify (10), Verify (16), Synchronize Cache (10), Synchronize Cache (16) - though Verify commands are used less frequently by operating systems

For ATA passthrough (SAT), the minimum typically includes:
- **ATA Identify** - Required to report drive model and serial number to the OS
- **SMART Read Data** - Common diagnostic request from OS utilities

Common VPD (Vital Product Data) pages often supported:
- **Unit Serial Number** (page 80h)
- **Device Identification** (page 83h) - note that some implementations use hard-coded values rather than following SAT-specified translation from the drive
- **Block Limits** (page B0h)

**Beyond Minimum Compliance:**

Manufacturers may perform more extensive testing during their development process, but we cannot independently confirm the scope of their internal testing. **Bridge chips that support commands beyond the minimum compliance requirements work better with openSeaChest and other disk diagnostic software.**

**Common Implementation Variations:**

One frequently observed behavior is that some SAT implementations only allow 28-bit ATA commands through the 12-byte SAT CDB (opcode A1h). Technically, the SAT specification allows 28-bit commands in the 16-byte CDB (opcode 85h) with the extend bit set to zero, but not all implementations support this. openSeaChest defaults to using the 12-byte CDB for 28-bit commands and automatically retries with the 16-byte CDB if 12-byte is not available, working around this common limitation.

**Zero-Length Transfer Edge Case:**

Another edge case involves zero-length read and write commands. The SCSI Block Commands (SBC) specification defines zero-length transfers as valid operations that complete successfully without transferring data or reporting an error. However, when translated to ATA/SATA, a zero-length transfer is interpreted as a request for the **maximum sized data transfer** the drive supports. This mismatch between SCSI and ATA semantics can cause unexpected behavior or crashes if not handled properly in the translation layer.

This is an example of why firmware developers benefit from studying not only the SAT specification, but also the fine details in SPC (SCSI Primary Commands) and SBC (SCSI Block Commands) specifications. Understanding these subtle differences helps create more robust products with better overall compatibility.

**Multi-Sector PIO Command Handling:**

While many older PATA adapters handle multi-sector PIO commands correctly, SATA emulation of this behavior is not always implemented properly in USB bridge firmware. This is not often a problem in openSeaChest when a DMA equivalent command exists (for example, Read Log Ext PIO vs Read Log Ext DMA), however not all DMA equivalent commands are supported by every drive's firmware. Properly handling multi-sector PIO transfers significantly improves compatibility with a wider range of storage devices.

Note that multi-sector PIO is different from the deprecated **Read/Write Multiple** command set, which modifies how much data is transferred per PIO transfer between interrupts. These are old, deprecated commands now, but they still affect multi-sector PIO behavior even on modern SATA drives and current USB adapter firmware.

**Legacy CHS (Cylinder-Head-Sector) Mode:**

USB bridge adapters only target modern ATA drives that support LBA (Logical Block Addressing) mode - essentially all drives manufactured since the early 1990s. However, there are occasional cases of users attempting to connect very old drives that only support ATA's legacy CHS (Cylinder-Head-Sector) access mode.

**These old CHS-only drives are not compatible with USB adapters.** Translation for these legacy devices is not defined in any USB bridge specification. While it is technically possible to implement CHS to LBA translation (openSeaChest handles this for directly attached PATA/IDE drives by reading the CHS geometry, converting it to LBA, then converting requested LBAs back to CHS using standard formulas during read/write operations), no known USB bridge firmware implements this translation today.

This limitation only affects directly attached PATA/IDE drives from the 1980s and early 1990s. Such drives are increasingly rare as most have failed due to age.

**Invalid Operation Code Misuse:**

A common incorrect USB bridge behavior involves returning the SCSI sense code **"Invalid operation code"** when the vendor is blocking a specific ATA command opcode. This sense code is meant **only** for the SCSI operation code (CDB byte 0) and indicates that the SCSI command itself is not supported.

When a USB bridge blocks a specific ATA command that is being passed through a valid, supported SCSI operation code (like SAT passthrough), it should return **"Invalid field in CDB"** instead - the proper sense code for any CDB field at any byte other than byte 0 that is not allowed. This incorrect sense code usage makes supporting these adapters more difficult because they respond with "Invalid operation code" on supported SCSI operation codes when they are only trying to filter specific SATA operation codes.

**Why Compatibility Varies:**

USB bridges are designed to be low-cost solutions for mass market storage applications. Limited testing resources and the complexity of supporting every possible ATA, SCSI, and NVMe command mean that some edge cases and advanced features may not be fully validated. This does not reflect a lack of care from manufacturers - it reflects the practical constraints of developing cost-effective consumer electronics.

**For Bridge Manufacturers:**

If you develop USB to SATA, USB to NVMe, or USB to PATA bridge firmware, **openSeaChest_PassthroughTest can help you validate your SAT implementation** and identify compatibility issues. Running this test during your development process can:
- Identify commands that crash your bridge firmware
- Validate Return Task File Register (RTFR) handling
- Test edge cases (zero-length transfers, uncommon commands, etc.)
- Improve compatibility not just with openSeaChest, but with any disk diagnostic software

We welcome collaboration and feedback from bridge manufacturers. Improving USB passthrough compatibility benefits the entire storage ecosystem.

**Common Problems:**
- Incomplete SAT implementation (missing commands, incorrect sense data, transfer size limits)
- Non-standard command filtering (some commands crash the bridge chip)
- Incorrect Return Task File Registers (RTFRs) handling
- Performance issues requiring Test Unit Ready workarounds
- Firmware bugs specific to bridge chip revisions
- Zero-length transfer handling that causes hangs
- Passthrough commands beyond Identify and SMART Read Data untested by manufacturer
- Multi-sector PIO command emulation errors
- Invalid operation code misuse for blocked ATA commands
- Legacy CHS (Cylinder-Head-Sector) mode not supported

**Why This Matters:**
- Diagnostic commands may not work through certain bridges
- Firmware updates may be blocked or unstable
- SMART data may be unavailable or incorrectly reported
- Advanced features (ATA Security, sanitize, TCG) may be filtered
- Commands that work on direct-attached drives may fail or crash USB adapters

---

## Understanding USB Bridge Compatibility

### USB Identification

Every USB device reports two critical identifiers used by openSeaChest for automatic workaround detection:
- **VID (Vendor ID):** 16-bit identifier for the manufacturer (e.g., 0BC2h for Seagate)
- **PID (Product ID):** 16-bit identifier for the specific product (e.g., AB31h for Backup+ Desk)

A third identifier exists but is currently unused:
- **Revision:** Device firmware revision number (read but not used for filtering at this time)

openSeaChest uses VID and PID to automatically apply known workarounds for specific bridge chips.

**Platform Support:**

USB VID/PID lookup is currently implemented on **Windows and Linux only**. Other operating systems supported by openSeaChest (FreeBSD, OpenBSD, NetBSD, DragonFlyBSD, Solaris, Illumos) do not yet have VID/PID detection implemented, so all USB adapters on those platforms default to generic SAT behavior.

**If you would like to contribute VID/PID lookup support for any other OS openSeaChest supports, please open a pull request with this change!**

**Linux Kernel Passthrough Blocking:**

On Linux, USB devices with Seagate's VID (0BC2h) are **blocked from issuing passthrough commands** by the kernel due to buggy devices released many years ago. This affects all Seagate-branded USB products on Linux by default.

**Workaround:** See [Enabling Access To Additional Commands In Linux](Enabling-Access-To-Additional-Commands-In-Linux) for instructions on how to allow passthrough commands for these devices. The kernel block can be overridden using kernel parameters.

**Note on Buggy Devices:** Internally, efforts have been made to identify which specific USB devices are buggy and collect their IDs for an upstream kernel fix, but the openSeaChest development team does not have access to all the data needed to determine which specific products are problematic. It is extremely likely these problems have been resolved on devices manufactured from 2016 and newer, but there is no easy way to confirm this without trial-and-error testing of every USB product released during this timeframe. The openSeaChest team does not have access to every USB device model for comprehensive testing.

**Industry-Wide Practice:**

This VID/PID-based workaround approach is not unique to openSeaChest. Other disk diagnostic software that supports USB adapters often implements similar VID/PID filtering to achieve correct operation across the wide variety of bridge chip implementations in the market.

### Automatic Workaround Application

When you connect a USB device, openSeaChest:
1. Reads the USB VID, PID, and revision from the OS (Windows and Linux only)
2. Looks up known issues for that specific adapter in its internal database
3. Automatically applies workarounds (called "hacks") to maximize compatibility
4. Falls back to generic SAT behavior if the adapter is unknown or on unsupported OSes

**Important:** Legacy USB to ATA vendor-unique passthrough methods (Cypress, Prolific, TI, NEC, etc.) are **NOT auto-discovered**. They can only be identified through VID/PID matching. openSeaChest includes many known legacy adapters from searching USB ID databases, but coverage may not be complete.

### Unknown USB Adapter Handling

For unknown USB adapters not in openSeaChest's internal database, the software uses conservative default settings and retry strategies:

**Default Settings:**
- **SAT Passthrough:** 12-byte CDB (A1h) for 28-bit ATA commands, 16-byte CDB (85h) for 48-bit ATA commands
- **SCSI Commands:** Read (10) and Read (16) with retries to other variants as needed
- **DMA Mode:** Defaults to UDMA protocol options specified in SAT, retries to DMA protocol on failure
- **Transfer Sizes:** Conservative 64KB SCSI maximum, 32KB passthrough maximum
- **Error Recovery:** Test Unit Ready after failures (TURF) with retries

**Adaptive Retry Strategy:**

openSeaChest includes extensive retry logic scattered throughout the codebase to work around unknown USB adapter behaviors. As commands fail to respond as expected, the software dynamically updates and sets workaround flags during execution. This means retries are typically needed only once per run of the software.

**Important:** openSeaChest does not store workaround settings in non-volatile storage. The software must rediscover and reapply workarounds each time it runs. However, once identified within a single execution session, the workarounds remain active for subsequent operations on that device.

**Contributing New Adapters:**

Users can contribute test results for unknown adapters (see Contributing section below). When new adapters are added to the internal database, it reduces the number of retries needed for those devices, improving performance and reliability for all users.

### Viewing Active Workarounds

To see what workarounds are active for your USB device, use the `--llInfo` option with any openSeaChest utility:

```bash
openSeaChest_Info -d <handle> --llInfo
```

This displays the USB VID, PID, revision, and all active passthrough hacks currently in use.

---

## Passthrough Hack Abbreviation Reference

openSeaChest tracks workarounds using shorthand abbreviations. This table explains what each abbreviation means and what it does:

### Generic Hacks

| Abbreviation | Full Name | Description |
|--------------|-----------|-------------|
| **TURF** | Test Unit Ready After Failure | Number of times longer a device takes to respond without Test Unit Ready after command failures. Higher values indicate slower error recovery. |
| **NOPT** | No Passthrough | Device does not support any ATA or NVMe passthrough (flash drives, card readers, etc.). |

### SCSI Translation Hacks

| Abbreviation | Full Name | Description |
|--------------|-----------|-------------|
| **UNA** | Unit Serial Number Available | Device supports Unit Serial Number VPD page even if other VPD pages do not work. |
| **RW6** | Read/Write 6-byte | Device supports 6-byte read/write commands. |
| **RW10** | Read/Write 10-byte | Device supports 10-byte read/write commands. |
| **RW12** | Read/Write 12-byte | Device supports 12-byte read/write commands. |
| **RW16** | Read/Write 16-byte | Device supports 16-byte read/write commands. |
| **NVPD** | No VPD Pages | Device does not support VPD (Vital Product Data) pages. |
| **NMP** | No Mode Pages | Device does not support mode pages. |
| **NLP** | No Log Pages | Device does not support log pages. |
| **NLPS** | No Log Sub-Pages | Device does not support log sub-pages. |
| **MP6** | Mode 6-byte | Device only supports 6-byte mode sense/select commands. |
| **NMSP** | No Mode Sub-Pages | Device does not support mode sub-pages. |
| **NRSUPOP** | No Report Supported Operations | Device does not support Report Supported Operation Codes command. |
| **SUPSOP** | Report Single Op Codes | Device supports reporting individual operation codes (not all at once). |
| **REPALLOP** | Report All Op Codes | Device supports reporting all operation codes at once. |
| **SECPROT** | Security Protocol Supported | Device supports SCSI Security Protocol In/Out commands. |
| **SECPROTI512** | Security Protocol INC512 | Security Protocol commands only work with INC512 bit set. |
| **PRESCSI2** | Pre-SCSI-2 Inquiry Data | Device uses pre-SCSI-2 inquiry format requiring custom parsing of vendor/product/revision fields. |
| **NORWZ** | No Read/Write Zero Length | Device does not handle zero-length read/write commands (may crash or hang). |
| **MXFER** | Max Transfer Length (SCSI) | Maximum transfer size in bytes for SCSI commands. |
| **MP6FORSPZ** | Mode 6 For Subpage Zero | Use mode sense/select 6-byte commands for pages with subpage 0 (some adapters only support page access this way). |

### ATA Passthrough Hacks

| Abbreviation | Full Name | Description |
|--------------|-----------|-------------|
| **SCTSM** | SCT with SMART Log Commands Only | SCT features only accessible via SMART Read Log (not Read Log Ext). Some adapters hang with GPL commands to SCT logs. |
| **A1** | Use A1h Opcode (12-byte) | Prefer 12-byte ATA passthrough (A1h opcode) when possible. Default for unknown adapters on 28-bit commands. |
| **NA1** | A1 Never Supported | 12-byte ATA passthrough (A1h) is not supported; do not retry with it. |
| **A1EXT** | A1 Extended Command | Use 12-byte passthrough for 48-bit commands when extended registers are not required. Major hack for adapters not supporting 16-byte (85h) passthrough. |
| **RS** | Return Response Info Supported | Adapter supports SAT Return Response Information for retrieving RTFRs. |
| **RSTD** | Return Response Needs T_DIR | Return Response Info requires T_DIR bit set to work properly. |
| **RSIE** | Return Response Ignore Extend | Adapter supports Return Response Info but does not set extend bit correctly; copy extended RTFRs anyway. |
| **TPSIU** | Always Use TPSIU | This specifies a particular value in the SAT T_Length field indicating the device has better support for determining transfer length from this transport-specific location instead of calculating it from other command fields (sector count register, features register, or non-data protocol). Some USB devices only work with this field and others have no knowledge of this field at all. Some only allow this for Identify Device commands. |
| **CHK** | Check Condition Available | Adapter supports check condition bit for RTFR retrieval (not supported by all SAT translators). |
| **NCHK** | No Check Condition | Do not use check condition bit (causes problems on this adapter). |
| **CHKE** | Check Condition Empty | Adapter accepts check condition bit but returns empty sense data. |
| **FDMA** | Force DMA Instead of UDMA | Use DMA protocol mode instead of UDMA for passthrough commands (adapter does not support UDMA). |
| **NDMA** | No DMA Supported | DMA passthrough is not available of any kind (PIO only). |
| **PARTRTFR** | Partial RTFRs | Only 28-bit Return Task File Registers available (not full 48-bit RTFRs). |
| **NORTFR** | No RTFRs Possible | Cannot retrieve Return Task File Registers on command responses. |
| **MMPIO** | Multi-Sector PIO with Multiple Mode | Multi-sector PIO only works after Set Multiple Mode command has been sent. |
| **SPIO** | Single Sector PIO Only | Adapter only supports single-sector PIO transfers. |
| **ATA28** | ATA 28-bit Only | Adapter passthrough limited to 28-bit commands even if target drive supports 48-bit. |
| **NOMMPIO** | No Multiple Mode Commands | Do not use read/write multiple commands (bridge does not handle them correctly). |
| **MPTXFER** | Max Transfer Length (Passthrough) | Maximum ATA passthrough transfer size in bytes. May differ from SCSI max. |
| **TPID** | TPSIU On Identify | Limited TPSIU usage - only works for Identify command, not other data transfers. |
| **ATANVEMU** | ATA/NVMe Emulation | Adapter emulates ATA identify data for NVMe drive (RealTek chips). Limited support, treat mostly as SCSI. |

### NVMe Passthrough Hacks

| Abbreviation | Full Name | Description |
|--------------|-----------|-------------|
| **JMNVME** | JMicron NVMe Passthrough | Use JMicron vendor-specific NVMe passthrough (opcode A1h). |
| **ASMNVME** | ASMedia NVMe Passthrough | Use ASMedia packet NVMe passthrough (full command set). |
| **ASMNVMEBASIC** | ASMedia NVMe Basic | Use ASMedia basic NVMe passthrough (limited to Identify and Get Log Page). |
| **RTNVME** | RealTek NVMe Passthrough | Use RealTek vendor-specific NVMe passthrough. |
| **RTNVMEBASIC** | RealTek NVMe Basic | Use RealTek basic NVMe passthrough (limited commands). |
| **LIMPT** | Limited Passthrough Capabilities | Only specific NVMe commands are supported (not full command set). |
| **IDGLP** | Identify and Get Log Page Only | Only NVMe Identify and Get Log Page commands work. |

---

## Known USB Bridge Compatibility Data

This section documents USB adapters with known issues and the workarounds automatically applied by openSeaChest. Data is extracted directly from the opensea-transport source code (the definitive source of truth).

**Table Columns:**
- **USB VID:PID** - Vendor ID and Product ID in hexadecimal
- **Revision** - USB device revision (when specific revision matters for filtering)
- **Product Name** - Product identification string reported by device
- **Passthrough Type** - SAT, Legacy (Cypress/Prolific/TI/NEC/JMicron/Sunplus), JMicron NVMe, ASMedia NVMe, RealTek NVMe, or None
- **SCSI Max** - Maximum SCSI command transfer size (bytes)
- **PT Max** - Maximum passthrough transfer size (bytes)
- **Hacks** - Abbreviated list of active workarounds (see [Hack Abbreviation Reference](#passthrough-hack-abbreviation-reference))

**Note:** This data represents tested configurations from years of real-world usage. Unknown USB adapters default to generic SAT behavior with conservative settings (64KB SCSI max, 32KB passthrough max, DMA mode, Test Unit Ready after failures, 12B SAT for 28-bit, 16B SAT for 48-bit).

**Data Limitations:**
- Product names are from device inquiry strings or internal testing notes
- Empty fields (-) indicate default behavior or not applicable
- Some PIDs may share similar configurations (fall-through case statements in source code)
- Vendor-specific variations exist even within same VID/PID due to firmware differences

### Generic/Unknown USB Adapters (Default Behavior)

| USB VID:PID | Passthrough Type | SCSI Max | PT Max | Hacks |
|-------------|------------------|----------|--------|-------|
| N/A (Unknown) | SAT | 65536 | 32768 | TURF, DMA mode, 12B SAT (28-bit), 16B SAT (48-bit), Read 10/16 with retries |

*Unknown adapters receive conservative generic settings with extensive retry logic. Performance may be slower than known adapters due to adaptive workaround discovery.*

---

### Seagate (VID: 0BC2)

**Note:** Seagate-branded USB storage products have extensive testing and compatibility data. These represent consumer external hard drives, SSDs, and portable storage.

<details>
<summary>Click to expand Seagate compatibility table (85+ entries)</summary>

| USB VID:PID | Revision | Product Name | Passthrough Type | SCSI Max | PT Max | Hacks |
|-------------|----------|--------------|------------------|----------|--------|-------|
| 0BC2:0500 | - | ST3750640A | None | 122880 | - | TURF=5, RW6, RW10, NVPD, NLP, NRSUPOP, PRESCSI2 |
| 0BC2:0501 | 0002h | (Older Seagate) | Cypress | 65536 | 65536 | TURF=6, NVPD, NLP, NRSUPOP, PRESCSI2, NDMA, ATA28 |
| 0BC2:0502 | 0200h | (Older Seagate) | TI | 65536 | 65536 | TURF=14, NVPD, NMP, NLP, NRSUPOP, NDMA, ATA28, NOMMPIO |
| 0BC2:0503 | 0240h | Seagate External Drive | Cypress | 65536 | 65536 | TURF=6, NVPD, NLP, NRSUPOP, PRESCSI2, NDMA, ATA28 |
| 0BC2:0888 | - | (NEC passthrough) | NEC | - | - | NOSATVPD |
| 0BC2:1000 | - | FreeAgent Go Small | SAT | 65536 | 65536 | TURF=9, UNA, RW10, NLP, NMSP, NRSUPOP, TPSIU, CHK, NDMA, ATA28 |
| 0BC2:200D | - | Game Drive XBox | SAT | 524288 | 130560 | TURF=34, UNA, RW6, RW10, RW16, NMP, NLP, NLPS, NRSUPOP, RS, RSTD, CHK, TPID |
| 0BC2:200F | - | Game Drive XBox | SAT | 524288 | 130560 | TURF=34, UNA, RW6, RW10, RW16, NMP, NLP, NLPS, NRSUPOP, RS, RSTD, CHK, TPID |
| 0BC2:2013 | - | Expansion SSD | SAT | 524288 | 0 | TURF=7, RW6, RW10, RW12, RW16, NMP, NLP, NRSUPOP, SECPROT, NDMA, ATA28 |
| 0BC2:2020 | - | Firecuda HDD | SAT | 524288 | 130560 | TURF=33, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, CHK, TPID |
| 0BC2:2021 | - | Firecuda HDD | SAT | 524288 | 130560 | TURF=33, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, CHK, TPID |
| 0BC2:2022 | - | Firecuda HDD Hub | SAT | 524288 | 130560 | TURF=33, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, CHK, TPID |
| 0BC2:202D | - | Game Drive SSD | SAT | 524288 | 0 | TURF=7, RW6, RW10, RW12, RW16, NMP, NLP, NRSUPOP, SECPROT, NDMA, ATA28 |
| 0BC2:2030 | - | Expansion HDD | SAT | 524288 | 130560 | TURF=34, RW6, RW10, RW16, NMP, NLP, NLPS, NRSUPOP, RS, RSTD, CHK, TPID |
| 0BC2:2031 | - | Expansion HDD | SAT | 524288 | 130560 | TURF=34, RW6, RW10, RW16, NMP, NLP, NLPS, NRSUPOP, RS, RSTD, CHK, TPID |
| 0BC2:2036 | - | Expansion HDD | SAT | 524288 | 130560 | TURF=33, RW6, RW10, RW12, RW16, NLPS, NRSUPOP, RS, RSTD, CHK, TPID |
| 0BC2:2037 | - | Expansion HDD | SAT | 524288 | 130560 | TURF=33, RW6, RW10, RW12, RW16, NLPS, NRSUPOP, RS, RSTD, CHK, TPID |
| 0BC2:203C | - | One Touch SSD | SAT | 524288 | 0 | TURF=7, RW6, RW10, RW12, RW16, NMP, NLP, NRSUPOP, SECPROT, NDMA, ATA28 |
| 0BC2:203E | - | One Touch SSD | SAT | 524288 | 0 | TURF=7, RW6, RW10, RW12, RW16, NMP, NLP, NRSUPOP, SECPROT, NDMA, ATA28 |
| 0BC2:204B | - | FireCuda HDD | SAT | 524288 | 130560 | TURF=34, UNA, RW6, RW10, RW16, NMP, NLP, NLPS, NRSUPOP, RS, RSTD, CHK, TPID |
| 0BC2:204C | - | FireCuda HDD | SAT | 524288 | 130560 | TURF=34, UNA, RW6, RW10, RW16, NMP, NLP, NLPS, NRSUPOP, RS, RSTD, CHK, TPID |
| 0BC2:2060 | - | Game Drive PS | SAT | 524288 | 524288 | TURF=34, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, CHK, TPID |
| 0BC2:2061 | - | Game Drive PS | SAT | 524288 | 524288 | TURF=34, RW6, RW10, RW16, NMP, NLP, NRSUPOP, SECPROT, RS, RSTD, CHK, TPID |
| 0BC2:2064 | - | Ultra Touch HDD | SAT | 524288 | 524288 | TURF=14, RW6, RW10, RW12, RW16, NLPS, NRSUPOP, SECPROT, RS, RSTD, CHK |
| 0BC2:2065 | - | Ultra Touch HDD | SAT | 524288 | 524288 | RW6, RW10, RW12, RW16, NLPS, NRSUPOP, SECPROT, RS, RSTD, CHK |
| 0BC2:207B | - | Ultra Touch SSD | SAT | 524288 | 512 | TURF=15, RW6, RW10, RW12, RW16, NLP, NRSUPOP, SECPROT, CHK, NDMA, TPID |
| 0BC2:207C | - | Ultra Touch SSD | SAT | 524288 | 512 | TURF=15, RW6, RW10, RW12, RW16, NLPS, NRSUPOP, SECPROT, CHK, NDMA, TPID |
| 0BC2:2088 | - | Firecuda eSSD | RealTek NVMe | 524288 | 262144 | TURF=34, RW6, RW10, RW12, RW16, NLP, NLPS, NMSP, NRSUPOP, SECPROT, SECPROTI512, NOSATVPD, TPSIU, SPIO, NOMMPIO |
| 0BC2:208C | - | Basic SSD | SAT | 524288 | 0 | TURF=34, RW6, RW10, RW12, RW16, NMP, NLP, NRSUPOP, SECPROT, NDMA, ATA28 |
| 0BC2:208E | - | (Unknown Model) | SAT | 524288 | 0 | TURF=34, RW6, RW10, RW12, RW16, NMP, NLP, NRSUPOP, SECPROT, NDMA, ATA28 |
| 0BC2:208F | - | Expansion Free | SAT | 524288 | 130560 | TURF=15, RW6, RW10, RW12, RW16, NLP, NRSUPOP, RS, RSTD, CHK |
| 0BC2:2100 | - | FreeAgent Go | SAT | 65536 | 65536 | TURF=15, UNA, RW10, NLP, NMSP, NRSUPOP, RS, RSTD, TPSIU, CHK, SCTSM |
| 0BC2:2101 | - | FreeAgent Go | SAT | 65536 | 65536 | TURF=15, UNA, RW10, RW12, NMP, NLPS, NRSUPOP, TPSIU, CHK, NDMA |
| 0BC2:2120 | - | FreeAgent Go | SAT | 65536 | 65536 | TURF=14, UNA, RW10, RW12, NVPD, NMP, NLPS, NRSUPOP, RS, RSTD, TPSIU, CHK, NDMA |
| 0BC2:2300 | - | Portable | SAT | 65536 | 65536 | TURF=11, UNA, RW10, RW12, NLPS, NMSP, NRSUPOP, TPSIU, CHK, NDMA |
| 0BC2:2320 | - | Expansion | SAT | 524288 | 130560 | TURF=11, RW6, RW10, RW16, NMP, NLP, NRSUPOP, CHK |
| 0BC2:2321 | - | Expansion | SAT | 524288 | 130560 | TURF=10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, CHK |
| 0BC2:2322 | - | Expansion (Xbox) | SAT | 524288 | 130560 | TURF=33, RW16, NMP, NLP, NRSUPOP, RS, RSTD, CHK |
| 0BC2:2330 | - | Portable | SAT | 524288 | 512 | TURF=10, UNA, NVPD, NMP, NLP, NRSUPOP, TPSIU, NDMA, SPIO |
| 0BC2:2332 | - | Portable | SAT | 65536 | 8192 | TURF=6, RW6, RW10, RW12, RW16, NVPD, NMP, NLP, NRSUPOP, RS, RSTD, TPSIU, CHK, NDMA |
| 0BC2:2344 | - | Portable | SAT | 524288 | 130560 | TURF=33, RW6, RW10, RW12, RW16, NLPS, NRSUPOP, RS, RSTD, CHK, TPID |
| 0BC2:2400 | - | Backup | SAT | 65536 | 65536 | TURF=10, UNA, RW10, RW12, NVPD, NLPS, NMSP, NRSUPOP, TPSIU, NDMA |
| 0BC2:2700 | - | BlackArmor DAS25 | SAT | 524288 | 131072 | TURF=12, UNA, RW10, NVPD, NMP, NLP, NRSUPOP, TPSIU, SCTSM, ATA28 |
| 0BC2:3000 | - | (Unknown Model) | SAT | 65536 | 65536 | TURF=16, UNA, RW10, NMP, NLP, NRSUPOP, RS, RSTD, TPSIU, CHK, SCTSM |
| 0BC2:3001 | - | FreeAgent | SAT | 65536 | 65536 | TURF=15, UNA, RW10, NLP, NMSP, NRSUPOP, RS, RSTD, TPSIU, CHK, SCTSM |
| 0BC2:3010 | - | FreeAgent Pro | SAT | 122880 | 122880 | TURF=16, RW10, RW16, NLP, NMSP, NRSUPOP, RS, RSTD, TPSIU, CHK |
| 0BC2:3300 | - | Desktop | SAT | 65536 | 65536 | TURF=17, UNA, RW10, RW12, NMP, NLPS, NRSUPOP, TPSIU, CHK, NDMA |
| 0BC2:3320 | - | Expansion Desk | SAT | 524288 | 524288 | TURF=14, RW6, RW10, RW16, NMP, NLP, SUPSOP, REPALLOP, RS, RSTD, TPSIU, CHK |
| 0BC2:3330 | - | External | SAT | 524288 | 512 | TURF=11, UNA, RW6, RW10, RW12, RW16, NMP, NLPS, SUPSOP, REPALLOP, TPSIU, CHK, NDMA, SPIO |
| 0BC2:3332 | - | External | SAT | 65536 | 1024 | TURF=31, RW6, RW10, RW12, RW16, NVPD, NMP, NLP, SUPSOP, REPALLOP, RS, RSTD, TPSIU, CHK, NDMA |
| 0BC2:3340 | - | Expansion+ Desk | SAT | 524288 | 130560 | TURF=11, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, CHK |
| 0BC2:5020 | - | USB 2.0 Cable | SAT | 524288 | 524288 | TURF=16, UNA, RW10, RW12, NMP, NLPS, NRSUPOP, RS, RSTD, TPSIU, CHK, NDMA |
| 0BC2:5021 | - | FreeAgent GoFlex | SAT | 65536 | 65536 | TURF=14, UNA, RW10, RW12, NVPD, NMP, NLPS, NRSUPOP, RS, RSTD, TPSIU, CHK, NDMA |
| 0BC2:5030 | - | (Unknown Model) | SAT | 524288 | 524288 | TURF=16, RW6, RW10, RW16, NMP, NLP, NRSUPOP, SECPROT, RS, RSTD, TPSIU, CHK |
| 0BC2:5031 | - | FreeAgent GoFlex | SAT | 524288 | 65024 | TURF=14, UNA, NVPD, NMP, NLP, NRSUPOP, TPSIU, CHK, ATA28 |
| 0BC2:5060 | - | FreeAgent | SAT | 65536 | 65536 | TURF=15, UNA, RW10, RW12, NVPD, NMP, NLPS, NRSUPOP, RS, RSTD, TPSIU, CHK, NDMA |
| 0BC2:5070 | - | FA GoFlex Desk | SAT | 65536 | 65536 | TURF=15, UNA, RW10, RW12, NVPD, NMP, NLPS, NRSUPOP, RS, RSTD, TPSIU, CHK, NDMA |
| 0BC2:5071 | - | GoFlex Desk | SAT | 65536 | 65536 | TURF=16, UNA, RW10, RW12, NVPD, NMP, NLPS, NRSUPOP, RS, RSTD, TPSIU, CHK, NDMA |
| 0BC2:50A5 | - | GoFlex Desk | SAT | 524288 | 524288 | TURF=15, RW6, RW10, RW16, NMP, NLP, SUPSOP, REPALLOP, RS, RSTD, CHK, NDMA |
| 0BC2:50A7 | - | GoFlex Desk | SAT | 524288 | 512 | TURF=11, UNA, RW6, RW10, RW12, RW16, NMP, NLPS, SUPSOP, REPALLOP, SECPROT, CHK, NDMA, SPIO |
| 0BC2:5130 | - | GoFlex Cable | SAT | 65536 | 65536 | TURF=12, RW10, RW16, NVPD, NMP, NLP, NRSUPOP, RS, RSTD, TPSIU, CHK |
| 0BC2:5170 | - | USB 3.0 Cable | SAT | 524288 | 524288 | TURF=10, RW10, RW16, NVPD, NMP, NLP, NRSUPOP, RS, RSTD, TPSIU, CHK |
| 0BC2:6126 | - | D3 Station | SAT | 65536 | 65536 | TURF=10, RW6, RW10, RW12, RW16, NLPS, NMSP, NRSUPOP, RS, RSTD, TPSIU, CHK |
| 0BC2:617A | - | GoFlex Slim Mac | SAT | 524288 | 524288 | TURF=2, UNA, RW10, RW16, NVPD, NMP, NLP, NRSUPOP, RS, RSTD, TPSIU, CHK |
| 0BC2:61B5 | - | M3 Portable | SAT | 524288 | 130560 | TURF=11, RW6, RW10, RW16, NLPS, NRSUPOP, RS, RSTD, CHK |
| 0BC2:A003 | - | GoFlex Slim | SAT | 209920 | 512 | TURF=12, RW10, RW12, RW16, NLPS, NMSP, NRSUPOP, RS, RSTD, TPSIU, CHK, SPIO |
| 0BC2:A013 | - | Backup+ RD | SAT | 65536 | 65536 | TURF=14, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, TPSIU, CHK |
| 0BC2:A014 | - | Slim BK | SAT | 65536 | 65536 | TURF=3, UNA, RW6, RW10, RW12, RW16, NVPD, NMP, NLP, NRSUPOP, RS, RSTD, TPSIU, CHK |
| 0BC2:A0A4 | - | GoFlex Desk | SAT | 524288 | 130560 | TURF=33, RW6, RW10, RW16, NMP, NLP, NRSUPOP, TPID |
| 0BC2:A313 | - | Wireless | SAT | 524288 | 524288 | TURF=13, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, TPSIU, CHK |
| 0BC2:A314 | - | Wireless Plus | SAT | 524288 | 130560 | TURF=12, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, CHK |
| 0BC2:AA17 | - | FireCuda Gaming SSD | ASMedia NVMe | 524288 | - | TURF=33, RW10, RW16, NMP, NLP, NRSUPOP, NA1 |
| 0BC2:AA1A | - | FireCuda Gaming SSD | SAT | - | - | - |
| 0BC2:AB00 | - | Slim BK | SAT | 524288 | 130560 | TURF=11, RW6, RW10, RW16, NMP, NLP, NRSUPOP, CHK |
| 0BC2:AB01 | - | BUP Fast SSD | SAT | 524288 | 130560 | TURF=8, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, CHK |
| 0BC2:AB02 | - | Fast | SAT | 524288 | 130560 | TURF=33, RW6, RW10, RW16, NMP, NLP, NRSUPOP, CHK |
| 0BC2:AB10 | - | BUP Slim SL | SAT | 82944 | 8192 | TURF=13, RW10, RW12, RW16, NLPS, NMSP, NRSUPOP, RS, RSTD, TPSIU, CHK, SPIO |
| 0BC2:AB20 | - | Backup+ SL | SAT | 524288 | 130560 | TURF=10, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, CHK |
| 0BC2:AB21 | - | Backup+ BL | SAT | 524288 | 512 | TURF=13, RW6, RW10, RW12, RW16, NLPS, NMSP, NRSUPOP, RS, RSTD, TPSIU, CHK, SPIO |
| 0BC2:AB24 | - | BUP Slim | SAT | 524288 | 130560 | TURF=33, NMP, NLP, NRSUPOP, RS, RSTD, CHK |
| 0BC2:AB2A | - | Fast HDD | SAT | 524288 | 130560 | TURF=33, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, CHK, TPID |
| 0BC2:AB31 | - | Backup+ Desk | SAT | 524288 | 8192 | TURF=14, RW10, RW12, RW16, NLPS, NMSP, NRSUPOP, RS, RSTD, TPSIU, CHK, SPIO |
| 0BC2:AB38 | - | Backup+ Hub BK | SAT | 524288 | 524288 | TURF=34, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, CHK, TPID |
| 0BC2:AB80 | - | One Touch Hub | SAT | 524288 | 130560 | TURF=34, RW6, RW10, RW16, NMP, NLP, NRSUPOP, SECPROT, RS, RSTD, CHK, TPID |
| 0BC2:AC30 | - | BUP Slim | SAT | 524288 | 130560 | TURF=34, UNA, RW6, RW10, RW12, RW16, NLPS, NRSUPOP, SECPROT, NOSATVPD, RS, RSTD, CHK, TPID |

</details>

---

### LaCie (VID: 059F)

**Note:** LaCie (a Seagate brand) products primarily serve professional and creative markets.

<details>
<summary>Click to expand LaCie compatibility table (22 entries)</summary>

| USB VID:PID | Revision | Product Name | Passthrough Type | SCSI Max | PT Max | Hacks |
|-------------|----------|--------------|------------------|----------|--------|-------|
| 059F:0951 | - | (Unknown Model) | SAT | - | - | - |
| 059F:1010 | - | (Unknown Model) | SAT | - | - | - |
| 059F:1019 | - | (Unknown Model) | SAT | - | - | - |
| 059F:101D | - | (Unknown Model) | SAT | - | - | - |
| 059F:1021 | - | (Unknown Model) | SAT | - | - | - |
| 059F:102A | - | (Unknown Model) | SAT | - | - | - |
| 059F:1043 | - | Blade Runner | None | 524288 | - | TURF=10, RW6, RW10, RW16, NVPD, NMP, NLP, NRSUPOP |
| 059F:1053 | - | Porsche | SAT | 524288 | 524288 | TURF=15, RW10, RW16, NVPD, NMP, NLP, NRSUPOP, RS, RSTD, RSIE, TPSIU, CHK |
| 059F:1064 | - | RuggedKey | None | 524288 | - | TURF=13, RW6, RW10, RW12, RW16, NLP, SUPSOP, REPALLOP |
| 059F:1065 | - | (Unknown Model) | SAT | 65536 | 65536 | TURF=13, RW10, RW16, NVPD, NMP, NLP, NRSUPOP, RS, RSTD, TPSIU, CHK |
| 059F:1072 | - | Fuel | SAT | 524288 | 130560 | TURF=33, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, CHK |
| 059F:1091 | - | Rugged USB-C | SAT | 524288 | 130560 | TURF=11, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, CHK |
| 059F:10CD | - | Rugged SSD | JMicron NVMe | 524288 | - | TURF=13, RW6, RW10, RW12, RW16, NLPS, NRSUPOP, SECPROT, SECPROTI512, NA1 |
| 059F:10EE | - | Mobile SSD | SAT | - | - | - |
| 059F:10EF | - | Mobile SSD | SAT | 524288 | 0 | TURF=7, RW6, RW10, RW12, RW16, NMP, NLP, NRSUPOP, SECPROT, NDMA, ATA28 |
| 059F:1105 | - | Mobile Drive | SAT | - | - | - |
| 059F:1106 | - | Mobile Drive | SAT | - | - | - |
| 059F:1107 | - | Mobile Secure | SAT | 524288 | 130560 | TURF=34, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, CHK, TPID |
| 059F:1120 | - | (Unknown Model) | SAT | - | - | - |
| 059F:1131 | - | (Unknown Model) | SAT | - | - | - |
| 059F:1132 | - | Rugged Mini SSD | SAT | 524288 | 512 | TURF=15, UNA, RW6, RW10, RW12, RW16, NLP, NLPS, NRSUPOP, SECPROT, NOSATVPD, RS, RSTD, CHK, NDMA, TPID |
| 059F:113B | - | Rugged SSD4 | SAT | 524288 | 0 | TURF=7, RW6, RW10, RW12, RW16, NLP, NRSUPOP, SECPROT, CHK, NDMA, ATA28 |

</details>

---

### Maxtor (VID: 0D49)

**Note:** Maxtor (legacy Seagate brand) external drives, primarily from 2000s era.

| USB VID:PID | Revision | Product Name | Passthrough Type | SCSI Max | PT Max | Hacks |
|-------------|----------|--------------|------------------|----------|--------|-------|
| 0D49:5020 | - | 5000DV | None | 65536 | - | TURF=13, RW10, NLP, NRSUPOP, PRESCSI2 |
| 0D49:7310 | - | OneTouch | SAT | 65536 | 65536 | TURF=10, UNA, RW6, RW10, RW12, RW16, NVPD, NLPS, NMSP, SUPSOP, REPALLOP, SECPROT, TPSIU, CHK |
| 0D49:7410 | - | Basics Desktop | SAT | 65536 | 65536 | TURF=13, UNA, RW10, RW12, NLPS, NMSP, NRSUPOP, TPSIU, CHK, NDMA |
| 0D49:7550 | - | BlackArmor | SAT | 65536 | 65536 | TURF=15, RW10, NVPD, NLP, NLPS, NMSP, NRSUPOP, PRESCSI2, NOSATVPD, RS, RSTD, CHK, SCTSM, SPIO, ATA28, NOMMPIO |

---

### JMicron USB to SATA/NVMe Bridges (VID: 152D)

**Note:** JMicron chips found in many third-party USB adapters and enclosures. Some PIDs support both SAT and legacy JMicron passthrough (requires retry detection).

| USB VID:PID | Revision | Product Name | Passthrough Type | SCSI Max | PT Max | Hacks |
|-------------|----------|--------------|------------------|----------|--------|-------|
| 152D:0539 | 0100h | (Older JMicron) | JMicron Legacy | - | - | (Legacy passthrough) |
| 152D:0539 | Other | (Newer JMicron) | SAT | 65536 | 65536 | TURF=14, RW10, RW16, NVPD, NLP, NRSUPOP, RS, RSTD, TPSIU, CHK |
| 152D:0551 | - | USB 3.0 to SATA/PATA | SAT | 512512 | 130560 | TURF=14, RW10, RW12, RW16, NVPD, NLP, NRSUPOP, RS, RSTD, TPSIU, CHK |
| 152D:0562 | 0204h | USB to NVMe Adapter | JMicron NVMe | 524288 | 65536 | TURF=33, RW6, RW10, RW12, RW16, NLPS, NRSUPOP, SECPROT, NA1 |
| 152D:0567 | 0005h | USB to SATA Adapter | SAT | 1048576 | 130560 | TURF=11, RW6, RW10, RW16, NLP, NLPS, NMSP, REPALLOP, RS, RSTD, RSIE, CHKE, TPSIU |
| 152D:0583 | 0205h | USB to NVMe Adapter | JMicron NVMe | 524288 | 65536 | TURF=33, RW6, RW10, RW12, RW16, NLPS, NRSUPOP, SECPROT, NA1 |
| 152D:2329 | - | (Legacy JMicron) | JMicron Legacy | - | - | (Legacy passthrough) |
| 152D:2336 | - | (Legacy JMicron) | JMicron Legacy | - | - | (Legacy passthrough) |
| 152D:2337 | - | (Legacy JMicron) | JMicron Legacy | - | - | (Legacy passthrough) |
| 152D:2338 | - | Sabrent USB 2.0 to SATA/PATA | SAT | 122880 | 122880 | TURF=13, NLP, NRSUPOP, RS, RSTD, TPSIU, CHK |
| 152D:2339 | - | (Custom Firmware) | SAT | 65536 | 65536 | TURF=13, UNA, NVPD, NLP, NRSUPOP, SECPROT, RS, RSTD, TPSIU, CHK |
| 152D:2352 | - | (Legacy JMicron) | JMicron Legacy | - | - | (Legacy passthrough) |
| 152D:2509 | - | (Legacy JMicron) | JMicron Legacy | - | - | (Legacy passthrough) |
| 152D:2566 | - | (Legacy JMicron) | JMicron Legacy | - | - | (Legacy passthrough) |
| 152D:2567 | - | USB 3.0 to SATA Adapter Box | SAT | 524288 | 130560 | TURF=34, RW6, RW10, RW16, NLP, NRSUPOP, SECPROT, SECPROTI512, RS, RSTD, RSIE |

**Important:** JMicron adapters may support SAT or legacy passthrough depending on firmware revision. openSeaChest automatically retries with legacy JMicron passthrough when SAT fails. Some products (especially PID 0539 and 2338) may require this retry detection.

---

### ASMedia USB to SATA/NVMe Bridges

**Note:** ASMedia bridge chips found in third-party enclosures and docking stations.

| USB VID:PID | Revision | Product Name | Passthrough Type | SCSI Max | PT Max | Hacks |
|-------------|----------|--------------|------------------|----------|--------|-------|
| Multiple:2362 | - | USB to NVMe Adapter | ASMedia NVMe Basic | 524288 | - | TURF=33, RW10, RW16, NMP, NLP, NRSUPOP, NA1 |
| Multiple:5106 | 0001h | ThermalTake BlackX 5G | SAT | 122880 | 524288 | TURF=15, RW6, RW10, RW16, NMP, NLP, SUPSOP, REPALLOP, RS, RSTD, CHK, SCTSM, TPID |
| Multiple:55AA | - | ASMT 2105 | SAT | 524288 | 130560 | TURF=14, RW6, RW10, RW16, NMP, NLP, NRSUPOP, RS, RSTD, CHK |

---

### RealTek USB to SATA/NVMe Bridges

**Note:** RealTek chips support both SATA and NVMe drives with same PID (auto-detect in firmware).

| USB VID:PID | Revision | Product Name | Passthrough Type | SCSI Max | PT Max | Hacks |
|-------------|----------|--------------|------------------|----------|--------|-------|
| Multiple:9210 | - | USB to SATA OR NVMe | SAT | 524288 | 4096 | TURF=34, RW6, RW10, RW12, RW16, NLP, NLPS, NMSP, NRSUPOP, SECPROT, SECPROTI512, NOSATVPD, TPSIU, SPIO, NOMMPIO |

---

### Samsung External Drives

**Note:** Samsung-branded external storage products.

| USB VID:PID | Revision | Product Name | Passthrough Type | SCSI Max | PT Max | Hacks |
|-------------|----------|--------------|------------------|----------|--------|-------|
| Multiple:1F05 | 0000h | S2 Portable | SAT | 65536 | 65536 | TURF=14, RW6, RW10, RW12, RW16, NVPD, NLP, NRSUPOP, PRESCSI2, RS, RSTD, RSIE, TPSIU, SCTSM |
| Multiple:2F03 | - | (Unknown Model) | SAT | - | - | - |
| Multiple:2F06 | - | (Unknown Model) | SAT | - | - | - |
| Multiple:5F12 | 1302h | Story Station | SAT | 524288 | 130560 | TURF=33, RW6, RW10, RW12, RW16, NLP, NRSUPOP, SECPROT, SECPROTI512, RS, RSTD, RSIE |
| Multiple:6032 | - | (Unknown Model) | SAT | - | - | - |
| Multiple:6093 | 0100h | S2 Portable 3 | SAT | 524288 | 524288 | TURF=14, RW6, RW10, RW12, RW16, NMP, NLP, NRSUPOP, RS, RSTD, TPSIU, CHK, SCTSM |
| Multiple:61C3 | 0E00h | P3 Portable | SAT | 524288 | 523776 | TURF=16, RW6, RW10, RW16, NVPD, NLP, NRSUPOP, RS, RSTD, RSIE, TPSIU |

---

### Prolific Legacy USB to IDE/SATA Bridges

**Note:** Prolific chips from pre-SAT era and early SAT implementations.

| USB VID:PID | Revision | Product Name | Passthrough Type | SCSI Max | PT Max | Hacks |
|-------------|----------|--------------|------------------|----------|--------|-------|
| Multiple:0600 | - | IDE Bridge | SAT | - | - | - |
| Multiple:2307 | - | PL2307 USB-ATAPI4 Bridge | SAT | - | - | - |
| Multiple:2507 | - | PL2507 Hi-speed USB to IDE | SAT | - | - | - |
| Multiple:2528 | - | USB Flash Drive | SAT | - | - | - |
| Multiple:2571 | - | (Unknown Model) | SAT | - | - | - |
| Multiple:2771 | - | (Unknown Model) | SAT | - | - | - |
| Multiple:2773 | - | (Unknown Model) | SAT | - | - | - |
| Multiple:2775 | 0000h | (Prolific Legacy) | Prolific | 65536 | 65536 | TURF=14, RW6, RW10, RW12, RW16, NVPD, NLP, NRSUPOP |
| Multiple:3507 | - | PL3507 ATAPI6 Bridge | Legacy | - | - | - |

---

### Cypress Legacy USB to IDE Bridges

**Note:** Cypress chips from early 2000s, primarily USB 1.1/2.0 to PATA adapters.

| USB VID:PID | Revision | Product Name | Passthrough Type | SCSI Max | PT Max | Hacks |
|-------------|----------|--------------|------------------|----------|--------|-------|
| Multiple:6830 | - | CY7C68300 USB to ATA Adapter | SAT | - | - | - |
| Multiple:6831 | 0000h | ISD-300LP | Cypress | 65536 | 65536 | TURF=6, NVPD, NLP, NRSUPOP, PRESCSI2, NDMA, ATA28 |

---

### Texas Instruments USB to IDE/SATA Bridges

**Note:** TI bridge chips - TUSB6250 (625F) from early 2000s era with legacy passthrough, TUSB926x (9261) is a modern chip with SAT support.

| USB VID:PID | Revision | Product Name | Passthrough Type | SCSI Max | PT Max | Hacks |
|-------------|----------|--------------|------------------|----------|--------|-------|
| Multiple:625F | - | TUSB6250 | TI | 65536 | 65536 | TURF=14, NVPD, NMP, NLP, NRSUPOP, NDMA, ATA28, NOMMPIO |
| Multiple:9261 | - | TUSB926x | SAT | - | 65536 | TURF=14, RW10, RW16, NLP, NLPS, NMSP, NRSUPOP, RS, RSTD, CHK |

---

### Sunplus USB Bridges

**Note:** Sunplus (now related to SunplusIT) legacy bridge chips.

| USB VID:PID | Revision | Product Name | Passthrough Type | SCSI Max | PT Max | Hacks |
|-------------|----------|--------------|------------------|----------|--------|-------|
| Multiple:0C05 | - | (Unknown Model) | SAT | - | - | - |
| Multiple:0C15 | - | (Unknown Model) | SAT | - | - | - |
| Multiple:0C25 | - | (Unknown Model) | SAT | - | - | - |

---

### SunplusIT USB Bridges

**Note:** SunplusIT (successor to Sunplus) bridge chips.

| USB VID:PID | Revision | Product Name | Passthrough Type | SCSI Max | PT Max | Hacks |
|-------------|----------|--------------|------------------|----------|--------|-------|
| Multiple:0C31 | - | (Unknown Model) | SAT | - | - | - |

---

## Using openSeaChest_PassthroughTest

The `openSeaChest_PassthroughTest` utility is an automated testing tool that determines what commands and workarounds are needed for a specific USB adapter. It systematically tests various passthrough methods and documents what works and what does not.

### Basic Testing Procedure

**Step 1: Initial Test with Hints**

Run the test with drive type and passthrough type hints to guide the detection:

```bash
# For SAT-compliant USB to SATA adapter:
openSeaChest_PassthroughTest -d <handle> --runPTTest --ptDriveHint ata --ptTypeHint sat

# For legacy pre-SAT USB to ATA adapter:
openSeaChest_PassthroughTest -d <handle> --runPTTest --ptDriveHint ata --ptTypeHint legacyATA

# For USB to NVMe adapter:
openSeaChest_PassthroughTest -d <handle> --runPTTest --ptDriveHint nvme
```

**Hint Parameters (Optional but Recommended):**
- `--ptDriveHint <ata|nvme>` - Tells the test what type of drive is connected
- `--ptTypeHint <sat|legacyATA>` - Tells the test what passthrough method to try (ATA only; NVMe passthrough is auto-detected)

These hints are optional but help the software focus testing on the correct path, reducing test time and avoiding incorrect detection attempts.

**Step 2: Extended Testing with Hang-Prone Commands**

After completing Step 1, **disconnect the USB device, power it off, then reconnect it**. This ensures the adapter is in a clean state.

Run the test again with additional commands that have caused hangs on some adapters:

```bash
openSeaChest_PassthroughTest -d <handle> --runPTTest --enableHangCmdsTest all
```

**Hang-Prone Command Tests:**
- `all` - Enable all hang-prone command tests
- `zlr` - Test SCSI read commands with zero-length transfers (some adapters crash)
- `sctgpl` - Test SCT log access via GPL vs SMART Read Log (one known adapter requires SMART method)
- `rrTdir` - Test SAT Return Response protocol T_DIR bit handling (one adapter reads this bit incorrectly)

**Why Disconnect Between Tests?**
Some adapters enter unstable states after encountering unexpected commands. Powering off and reconnecting ensures clean results for the extended tests.

### Force Retesting Known Adapters

By default, if openSeaChest already has workarounds for your USB VID/PID, the passthrough test will skip testing and just report the known configuration. To force a retest:

```bash
openSeaChest_PassthroughTest -d <handle> --runPTTest --forceRetest
```

**When to Use --forceRetest:**
- Verifying that known workarounds are still accurate
- Testing a newer firmware revision of a known adapter
- Identifying differences between adapters with identical VID/PID (rare but seen with some JMicron chips where one revision supports SAT and another only supports legacy JMicron passthrough)

### Interpreting Test Output

The passthrough test output includes:
- Detected USB VID, PID, and revision
- Passthrough type detected (SAT, legacy, vendor-specific NVMe, or none)
- SCSI command size support (6/10/12/16-byte variants)
- VPD page support status
- Mode page and log page support
- Maximum transfer sizes (SCSI and passthrough)
- ATA passthrough capabilities (RTFR support, DMA modes, 28/48-bit)
- NVMe passthrough capabilities (for USB to NVMe adapters)
- Recommended hack abbreviations for this adapter

**Save the complete output** - it provides valuable data for contributing back to the project or troubleshooting issues.

---

## Contributing Your Findings

If you test a USB adapter not listed in openSeaChest's internal database, you can contribute your findings:

1. **Run the complete test procedure** (both Step 1 and Step 2 with hang commands)
2. **Save all output** from both test runs
3. **Note the USB VID, PID, and revision** from the test output
4. **Document the adapter manufacturer and model** (if known)
5. **Report any additional quirks** you observe (commands that crash, data corruption, etc.)

**Where to Contribute:**
- GitHub Issues: [https://github.com/Seagate/openSeaChest/issues](https://github.com/Seagate/openSeaChest/issues)
- Include test output, adapter details, and any additional observations

Your contributions help improve USB compatibility for all openSeaChest users.

---

## Additional Resources

- **[All Known Limitations](All-Known-Limitations)** - Main limitations page with references to USB bridge issues
- **[Translator Limitations (SAT, SNT)](All-Known-Limitations#translator-limitations-sat-snt)** - Detailed SAT and SCSI translation issues
- **[How To Check Drive Health](How-To-Check-Drive-Health)** - SMART data through USB considerations
- **[How To Update Drive Firmware](How-To-Update-Drive-Firmware)** - Firmware updates through USB (high-risk)

---

**Last Updated:** February 2026  
**Data Source:** opensea-transport source code (definitive)  
**Test Utility Version:** openSeaChest_PassthroughTest 1.5.2+
