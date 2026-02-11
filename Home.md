# Welcome to openSeaChest!

Thank you for choosing openSeaChest for your storage device management needs. Whether you're diagnosing drive health, updating firmware, or performing advanced configurations, these command-line tools provide comprehensive capabilities across SATA, SAS, NVMe, and USB devices.

This wiki will help you use openSeaChest effectively and also educate you about how modern storage devices work and the features they implement. If you are new to command-line tools, we have included guides to help you get started. Experienced users will find detailed documentation for all 200+ commands throughout this wiki.

We appreciate your feedback and contributions to make these tools even better. Please do not hesitate to ask questions in [Issues](https://github.com/Seagate/openSeaChest/issues) or [Discussions](https://github.com/Seagate/openSeaChest/discussions)!

**Important:** Always maintain current backups of your data. While many commands are completely data-safe, others (like firmware updates or secure erase) will modify your drive. Please review each command's documentation carefully before use.

---

## 🚀 New User? Start Here!

Get your first success in under 5 minutes! Here's how to scan for drives and check basic health:

**Step 1: Download and Install**
- Download the latest release from [GitHub Releases](https://github.com/Seagate/openSeaChest/releases)
- Extract the tools to a directory of your choice (e.g., `Documents/openSeaChest`)

**Step 2: Open Command Line with Administrator/Root Privileges**
- **Windows:** Right-click Command Prompt or PowerShell → "Run as Administrator"
- **Linux/BSD:** Open terminal and use `sudo` before commands

**Step 3: Scan for Your Drives**
```bash
# Navigate to openSeaChest directory first
openSeaChest_Basics -s
```

This command scans and lists all detected storage devices with their handles (e.g., `/dev/sg0` on Linux, `PD0` on Windows).

**Step 4: Check Drive Health**
```bash
# Replace <deviceHandle> with your drive (e.g., /dev/sg0 or PD0)
openSeaChest_SMART --device <deviceHandle> --smartCheck
```

This performs a quick SMART health check and tells you if your drive is healthy.

**Next Steps:** For detailed guidance on using command-line tools, see [Introduction To Command Line Tools](Introduction-To-Command-Line-Tools).

---

## 🎯 What Do You Need to Do?

### 🏠 Home & NAS Users

**Common tasks for home users and lab administrators:**
- **[How To Check Drive Health](How-To-Check-Drive-Health)** - Step-by-step diagnostic workflow from quick checks to thorough testing
- **[How To Update Drive Firmware](How-To-Update-Drive-Firmware)** - Safely update drive firmware with step-by-step guidance
- **[Drive Health and SMART](Drive-Health-and-SMART)** - Comprehensive SMART documentation and interpretation
- **[Securely erase a drive](Sanitizing-Storage-Devices)** - Before selling, repurposing, or retiring drives
- **[Troubleshoot performance issues](Home#performance)** - Identify and resolve slowdowns (coming soon)

### 🏢 Enterprise & Data Centers

**Automation and scale for system administrators:**
- **[Automate drive testing](Home#automation)** - Batch processing and scripting examples (coming soon)
- **[Enterprise deployment guide](Home#enterprise)** - Large-scale management best practices (coming soon)
- **[Monitoring integration](Home#monitoring)** - Connect to Prometheus, Grafana, syslog (coming soon)
- **[Compliance documentation](Home#compliance)** - NIST 800-88, IEEE 2883 guidance (coming soon)

### 🔧 Solve a Specific Problem

**Quick links to common operations:**
- [Get detailed drive information](Drive-Health-and-SMART)
- [Run diagnostic tests (DST)](Drive-Health-and-SMART#diagnostic-tests)
- [Configure drive features](Home#configuration) (write cache, power settings) (coming soon)
- [Manage ATA security](ATA-Security-Feature) (passwords, secure erase)
- [Format or sanitize](Sanitizing-Storage-Devices) (overwrite, crypto-erase, TRIM)
- [Work with logs](Home#logs) (SMART logs, device statistics, FARM) (coming soon)
- [Enable commands in Linux](Enabling-Access-To-Additional-Commands-In-Linux) (libATA security unlock)

---

## 💡 Why Choose openSeaChest?

**openSeaChest is the storage expert so you do not have to be.** Instead of requiring deep knowledge of low-level ATA, SCSI, or NVMe command sets, openSeaChest provides task-focused utilities that handle the complexity for you.

### Key Advantages

**🎯 Task-Focused Design**
- **18 specialized utilities** organized by what you want to accomplish (check health, erase data, update firmware, configure settings)
- No need to know which specific SCSI or ATA command to issue - just choose the utility that matches your goal
- Consistent command-line interface across all utilities and device types

**🌐 True Cross-Platform**
- Same commands work identically on Windows, Linux, FreeBSD, OpenBSD, NetBSD, DragonFlyBSD, Solaris, and Illumos
- Single tool for managing storage across your entire infrastructure
- Extensive USB device support with compatibility testing ([PassthroughTest utility](Home#usb-compatibility))

**🔄 Unified Interface Across Device Types**
- One set of commands works across ATA/SATA, SCSI/SAS, and NVMe devices
- openSeaChest translates your intent into the correct low-level commands for each interface
- No need to learn different tools or syntax for different drive types

**📊 Comprehensive Feature Set**
- 200+ commands covering diagnostics, configuration, firmware, security, erasure, and more
- Advanced features: FARM logs, SCSI reservations, Zoned Block Devices (ZAC/ZBC), raw command passthrough
- Enterprise and home user features in one toolset

### How openSeaChest Compares

| Aspect | openSeaChest | smartctl | sg3_utils | hdparm | nvme-cli |
|--------|-------------|----------|-----------|---------|----------|
| **Learning curve** | Task names (--smartCheck, --sanitize) | Need to know monitoring concepts | Need to know SCSI command names | Need to know ATA registers | Need to know NVMe admin commands |
| **Cross-platform** | Windows, Linux, BSD, Solaris | Yes (cross-platform) | Linux primarily, some BSD | Linux only | Linux primarily |
| **Cross-interface** | ATA + SCSI + NVMe in same tool | ATA + SCSI + NVMe (different syntax each) | SCSI focus (some ATA via SAT) | ATA/SATA only | NVMe only |
| **USB support** | Extensive testing & workarounds | Basic | Basic | No passthrough | No passthrough |
| **Firmware updates** | ATA, SCSI, NVMe | No | Yes (sg_write_buffer) | Yes (ATA only) | Yes (NVMe only) |
| **FARM logs** | Yes | Yes | No | No | No |
| **Task organization** | 18 specialized utilities by task | Single tool | ~80 utilities by SCSI command | Single tool | Single tool |
| **Raw commands** | Yes (openSeaChest_Raw for all interfaces) | Limited | Yes (SCSI commands) | Limited ATA | Yes (NVMe commands) |

**Note:** We have the utmost respect for [smartctl](https://www.smartmontools.org/), [sg3_utils](https://sg.danny.cz/sg/sg3_utils.html), [hdparm](https://sourceforge.net/projects/hdparm/), [sdparm](https://sg.danny.cz/sg/sdparm.html), [nvme-cli](https://github.com/linux-nvme/nvme-cli), and [camcontrol](https://www.freebsd.org/cgi/man.cgi?query=camcontrol). These are excellent, proven tools used by professionals worldwide. Each has strengths - smartctl's monitoring focus, sg3_utils' comprehensive SCSI coverage, nvme-cli's NVMe expertise. openSeaChest complements them by providing a task-focused, cross-platform approach where you do not need to be a low-level command expert to accomplish your goals.

---

## �️ Platform Support

openSeaChest runs on Windows, Linux, FreeBSD, OpenBSD, NetBSD, DragonFlyBSD, Solaris, Illumos, and more. Support varies by operating system and interface type (SATA/SAS vs NVMe), with most platforms providing comprehensive support.

For detailed platform compatibility matrices, known limitations, and interface-specific notes, see the [Platform Compatibility Tables in README.md](https://github.com/Seagate/openSeaChest#source-compatibility-with-various-oss).

---

## �📚 Explore the Wiki

**Getting Started:**
- [Introduction To Command Line Tools](Introduction-To-Command-Line-Tools) - Perfect for beginners
- [Terminology, Definitions, and Acronyms](Terminology,-Definitions,-and-Acronyms) - Understanding storage terms

**Drive Health & Diagnostics:**
- [Drive Health and SMART](Drive-Health-and-SMART) - Comprehensive guide to monitoring drive health
- [Background Operations](Background-Operations) - Understanding DST and background tasks

**Security & Data Erasure:**
- [ATA Security Feature](ATA-Security-Feature) - Passwords, frozen state, secure erase
- [Sanitize Feature](Sanitize-Feature) - Technical details on sanitize commands
- [Sanitizing Storage Devices](Sanitizing-Storage-Devices) - Practical erasure guide

**Advanced Topics:**
- [Format, Fast Format, And Sector Sizes](Format,-Fast-Format,-And-Sector-Sizes) - Low-level formatting
- [Secure File And Path](Secure-File-And-Path) - Security implementation details
- [All Known Limitations](All-Known-Limitations) - Platform and interface constraints

**Reference:**
- [Standards and Specifications](Standards-and-Specifications) - ANSI, INCITS, NVMe standards
- [Storage Capacity and Performance](Storage-Capacity-and-Performance) - Units and terminology
- [openSeaChest VS SeaChest](openSeaChest-VS-SeaChest) - Understanding the differences

---

## 🤝 About the Team

openSeaChest is written by Seagate's Field Tools team. This team specializes in assisting customers with software to diagnose drive issues, configure drives for use with various features, sanitize and repurpose drives, and much more.

This team writes openSeaChest, SeaChest, SeaTools, Seagate internal test software, return site software, and custom software for customers as needed.

All these different use-cases and system requirements have led this team to write cross-platform software that meets customer needs no matter their environment.

---

## 🔗 Additional Resources

**[Building from Source](BUILDING)** - Compile instructions
**[Contributing Guide](CONTRIBUTING)** - Help improve openSeaChest