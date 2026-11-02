# Sanitizing Storage Devices

Sanitizing, deleting, or erasing data is an important part of a storage device when you are done using it and ready to repurpose it or destroy or recycle it.

> **⚠️ Important:** Sanitization operations are **data-destructive**. Always verify you have the correct drive and ensure all important data is backed up before proceeding. See **[How To Check Drive Health](How-To-Check-Drive-Health)** if you need to verify drive health before sanitization.

Over the years, advice on the best methods to remove all data from a device has changed, but often that information is still readily found searching the web. So what is the recommendation for today's storage devices?

To help with this, there are a couple of standards around sanitizing storage devices:

* NIST 800-88
* IEEE 2883r2022

The NIST 800-88 came around first and IEEE 2883 has continued that work to make sure all current storage device features and technology are handled.

Both of these standards focus on the most thorough way to remove all data from the device as well as describe different techniques to verify that data has been removed.

This page will review the various methods available to sanitize your storage device according to these standards and assist with clearing up old advice and misinformation as best it can.

## 📖 Modern Terminology

One way to improve our understanding of sanitization is to use clear terminology describing what has been done to sanitize the data from it.

Below are terms to help best describe the method in which the device was sanitized of user data:

>Clear - Logical techniques are applied to all addressable storage location, protecting against simple, non-invasive data recovery techniques.

>Purge - Logical techniques that target user data, overprovisioning, unused space, and bad blocks rendering data recovery infeasible even with state-of-the-art laboratory techniques.

### Poor Terminology

"This drive has been freshly formatted" is a statement seen on many web listings for used drives, but this is extremely vague on what the seller has done to the drive.

Have they done a full sanitization of all previous data?

Have they simply gone into the Windows disk manager and told it to create a new NTFS partition using the "quick format" option?

The term "format" is not nearly as useful as modern terms like "sanitize", "clear", or "purge" which are described above.

If you are seeing a listing for storage like this, ask a few questions to make sure you understand exactly what was done with previous user-data, and if you are sanitizing a drive yourself to resell, be descriptive about exactly what you have done!

## Bad Advice

There is a lot of bad advice on the web or even something as a complete misunderstanding on what is necessary to really remove all user data from a device.

>Delete the file-system

While this may seem like it removed your data, it most likely did not do that at all. Many filesystem tools will simply remove the information at the beginning of the drive, but they will not overwrite any of your files. The faster this completes, the more likely your data is still accessible by simple software tools you can find on the web free of charge.

>Reformat the file-system

This is most likely the exact same situation as the previous piece of bad advice. While writing a new file system over the old one will appear to remove files, the data in those files will still be untouched on your drive. This is not a secure way to remove your data.

>Smash it with a hammer

Physical destruction of a disk, without first overwriting it, is bad advice. While it is very unlikely that someone will be able to recover data from broken HDD platters, it is still possible. Always attempt a clear or purge before physical destruction!

# Modern Sanitization Methods

Now that we have all the old and bad advice and some terminology to use, lets talk about and classify methods to sanitize your drive!

The best practice is to always use a method capable of meeting a `purge` in order to ensure all data is sanitized as securely as possible.

Be aware that businesses in some countries may have specific requirements for user-data erasure. For example, The EU's GDPR and Lot 9 set specific requirements for businesses to remove a user's data. This wiki will not be able to capture all of these requirements, but the methods described in here will help you figure out how to best meet these legal requirements.

This table shows the classification of various erase methods by IEEE2883r2022.
Be aware that this is based on the way the standards describe each method and the areas required to be sanitized by each method.
A vendor may have their own classification of each method based on what they know their drives and firmware are capable of.
For example, Seagate publishes this page to give an honest review of device capabilities and the complexities that arise with bad sectors, misaligned writes, bad heads, depopulated heads, and more that can affect the realistic level of sanitization that will be accomplished:
[https://www.seagate.com/support/secure-erase-matrix/](https://www.seagate.com/support/secure-erase-matrix/)

| Sanitization Method | Drive Type Supported | IEEE Classification |
|---------------------|----------------------|----------------|
| Sanitize Crypto Erase| SAS, SATA, NVMe     | Purge          |
| Sanitize Block Erase | SAS, SATA, NVMe     | Purge          |
| Sanitize Overwrite   | SAS, SATA, NVMe     | Purge          |
| ATA Enhanced Security Erase | SATA         | Purge          |
| Revert SP <sub>1</sub>| SAS, SATA, NVMe     | Purge          |
| Revert <sub>1</sub>  | SAS, SATA, NVMe     | Purge          |
| ATA Normal Security Erase   | SATA                | Clear          |
| NVM Format with Secure User Erase | NVMe   | Clear          |
| NVM Format with Secure Crypto Erase | NVMe | Clear <sub>2</sub>       |
| Format Unit          | SAS                 | Clear <sub>3</sub> |
| Format Unit with Security Initialize | SAS | Purge <sub>4</sub> |
| Write Same           | SAS, SATA           | Clear          |
| Simple Overwrite     | SAS, SATA, NVMe     | Clear          |

1. Revert and RevertSP are only Purge on Opal, Opalite, Ruby, and Enterprise TCG devices. Pyrite devices do not perform a purge as the hardware is not capable of cryptographic erasure. Revert/RevertSP are recommended to be used on Pyrite as a step before performing another kind of erase to ensure any pyrite configuration settings have been removed first.
2. NVM Format with secure erase set to cryptographic erase is not considered a `purge` unless the device vendor has provided supporting documentation otherwise.
3. Format Unit may not perform any data erasure unless an initialization pattern is provided in some cases. SSDs may perform a TRIM/Unmap instead of an overwrite which is not secure as the NAND blocks themselves may still contain user data. TRIM/Unmap/Deallocate operations are hints to a storage controller that the data in the specified logical blocks is no longer needed. The controller may or may not erase them leaving them able to be recovered in a data recovery lab.
4. Format Unit with the security initialize bit set performs the same as a single-pass sanitize overwrite, however Seagate does not support this bit on any products. T10 standards recommend use of Sanitize instead of this method!

Each of the features listed above, other than simple overwrite, are controlled by a device's firmware and may be optional in their command standard. A vendor may support some of these methods, or they may support only the simple overwrite. In `openSeaChest_Erase`, the option `--showEraseSupport` will check what the device supports and provide a list of what methods are supported and whether they are capable of `purge` or `clear`.

## Selecting a Sanitization Method

With so many options one question that can come up is what method is the best?

There is no direct answer to this question as it may depend on other factors like whether the cryptographic erase is a trusted method or not (some people or organizations may not consider this good enough).
Another factor is how long do you want to wait for the sanitization to complete? Cryptographic erase is instantaneous and overwrite can take hours or days to complete.

The best thing to do is first figure out what your device supports from the `openSeaChest_Erase -d <handle> --showEraseSupport` output.
If any of the supported methods are considered a `purge` as showing in that output or the table above, that is a preferred method above any `clear`. Some devices may not support `purge` and only a clear is available. This is still worth doing in any case as it removes easily accessible user data for you.

The output of the `--showEraseSupport` also attempts to organize the list from fastest method to slowest method. A time estimate is also provided, but be aware it is only an estimate and the real time may vary.

If cryptographic erase is supported on the device, but it is not trusted for one reason or another, another option you could do is first run the cryptographic erase, then follow it with another trusted method such as an overwrite. The benefit in this case is data is instantly changed by changing the cryptographic key and when an overwrite is started afterwards it will begin writing new data before the cryptographic key can be reversed (if it is even possible to reverse the cryptographic key).

For users with drives that require a write after cryptographic erase, write after block erase, or have a PI formatted drive the best option would be to first run the cryptographic or block erase for the quickest possible erase, then the following overwrite will make the drive completely ready for reading and writing again. While this overwrite is not required, some host operating systems and software expect to be able to read some portions of the disk without error to even write a partition table, so this overwrite will make it possible to bypass this issue.

## Practical Command Examples

This section provides command-line examples for the various sanitization methods available in openSeaChest_Erase.

### Discovery: What Does My Drive Support?

Before choosing a sanitization method, check what your drive supports:

```bash
openSeaChest_Erase -d PDx --showEraseSupport
```

This will display:
- All supported sanitization methods
- Whether each method is Purge or Clear level
- A time estimate for completion
- Methods organized from fastest to slowest (to the best of the software's ability)

### Automatic Selection: Quickest Erase

For most users, the simplest option is to let openSeaChest choose the fastest supported purge method:

```bash
openSeaChest_Erase -d PDx --performQuickestErase --poll --confirm this-will-erase-data
```


### Sanitize Commands (Purge Level)

Sanitize commands are the modern, standards-based approach to data erasure and provide purge-level security.

#### Sanitize Crypto Erase (Fastest)

```bash
openSeaChest_Erase -d PDx --sanitize cryptoErase --poll --confirm this-will-erase-data
```

Instantaneous erasure by changing the encryption key. All data becomes unreadable immediately.

#### Sanitize Block Erase (Fast)

```bash
openSeaChest_Erase -d PDx --sanitize blockErase --poll --confirm this-will-erase-data
```

Erases all NAND blocks on SSDs. Faster than overwrite, slower than crypto erase.

#### Sanitize Overwrite (Thorough)

Basic overwrite with default pattern (zeros):
```bash
openSeaChest_Erase -d PDx --sanitize overwrite --poll --confirm this-will-erase-data
```

Custom pattern with multiple passes:
```bash
openSeaChest_Erase -d PDx --sanitize overwrite --pattern=repeat:0x1234ABCD --overwritepasses=16 --poll --confirm this-will-erase-data
```

With invert pattern between passes (IPBP - Invert Pattern Between Passes):
```bash
openSeaChest_Erase -d PDx --sanitize overwrite --pattern=repeat:0x1234ABCD --ipbp --overwritepasses=3 --poll --confirm this-will-erase-data
```

**Pattern Options:**
- `repeat:0xABCD` - Repeat a hex pattern
- `random` - Generates one 32-bit random number and duplicates it across all sectors (only available on some methods)
- Default behavior if `--pattern` omitted typically uses zeroes (rarely manufacturer-specific patterns on some methods like ATA Enhanced Security Erase)

**Overwrite Passes:**
- `--overwritepasses=1` - Single pass (sufficient for modern drives)
- `--overwritepasses=3` - Three passes (common regulatory requirement)
- `--overwritepasses=16` - Maximum for SATA and NVMe
- `--overwritepasses=31` - Maximum for SAS

### ATA Security Erase (SATA Drives)

#### Enhanced Security Erase (Purge Level - Recommended)

Enhanced mode is purge-level and does not require restoring max LBA:

```bash
openSeaChest_Erase -d PDx --ataSecureErase enhanced --poll --confirm this-will-erase-data
```

#### Normal Security Erase (Clear Level)

Normal mode is clear-level and **requires** restoring max LBA first:

**Step 1: Restore Max LBA**
```bash
openSeaChest_Erase -d PDx --eraseRestoreMaxPrep
```

If DCO is active, you may need to reboot and run again.

**Step 2: Normal Security Erase**
```bash
openSeaChest_Erase -d PDx --ataSecureErase normal --poll --confirm this-will-erase-data
```

**Note:** If the erase is interrupted (power loss, system crash), the drive will be in a locked state. openSeaChest will attempt to automatically unlock and remove the password to prevent you from being stuck in this state. See **[ATA Security Feature](ATA-Security-Feature)** for additional recovery information if needed.

### NVMe Format

NVMe drives use the Format NVM command with secure erase options. Available in both openSeaChest_Erase and openSeaChest_Format:

#### Secure User Erase (Clear Level)
```bash
openSeaChest_Erase -d PDx --nvmFormat current --secureErase userErase --poll --confirm this-will-erase-data
```

Alternatively using openSeaChest_Format:
```bash
openSeaChest_Format -d PDx --nvmFormat current --secureErase userErase --poll --confirm this-will-erase-data
```

#### Crypto Erase (Clear/Purge depending on vendor documentation)
```bash
openSeaChest_Erase -d PDx --nvmFormat current --secureErase cryptoErase --poll --confirm this-will-erase-data
```

Alternatively using openSeaChest_Format:
```bash
openSeaChest_Format -d PDx --nvmFormat current --secureErase cryptoErase --poll --confirm this-will-erase-data
```

**Note:** Check vendor documentation to determine if crypto erase is considered purge-level for your specific drive.

### SCSI/SAS Format Unit

Format Unit on SCSI/SAS drives. Available in both openSeaChest_Erase and openSeaChest_Format:

#### Basic Format (Clear Level)
```bash
openSeaChest_Erase -d /dev/sgx --formatUnit current --poll --confirm this-will-erase-data
```

Alternatively using openSeaChest_Format:
```bash
openSeaChest_Format -d /dev/sgx --formatUnit current --poll --confirm this-will-erase-data
```

#### With Security Initialize (Purge Level - rarely supported)
```bash
openSeaChest_Erase -d /dev/sgx --formatUnit current --securityInitialize --poll --confirm this-will-erase-data
```

Alternatively using openSeaChest_Format:
```bash
openSeaChest_Format -d /dev/sgx --formatUnit current --securityInitialize --poll --confirm this-will-erase-data
```

**Note:** Seagate does not support the security initialize bit. T10 standards recommend using Sanitize instead.

### Write Same (SATA/SAS)

Write a specific pattern to all blocks. Requires a starting LBA (use 0 for full drive):

```bash
openSeaChest_Erase -d /dev/sgx --writeSame 0 --pattern random --poll --confirm this-will-erase-data
```

To specify a specific range instead of the full drive:
```bash
openSeaChest_Erase -d /dev/sgx --writeSame 0 --writeSameRange 1000 --pattern repeat:0x00 --poll --confirm this-will-erase-data
```

This is a clear-level method. Use sanitize overwrite for purge-level security.

### Monitoring Progress

All erase operations support the `--poll` flag to show progress. For operations you start without `--poll`, you can check status separately using the `--progress` option.

For sanitize operations:
```bash
openSeaChest_Erase -d PDx --progress sanitize
```

For format operations:
```bash
openSeaChest_Erase -d PDx --progress format
```

For write same operations:
```bash
openSeaChest_Erase -d PDx --progress writesame
```

This displays:
- Whether the specified erase operation is in progress
- Estimated time remaining (if available)
- Current operation status

## Before Sanitization

Before you begin sanitizing your data, there are a few steps you should take in order to ensure as much data is removed as possible:

* Restore the Max LBA to original capacity
* Remove Security settings (Revert or RevertSP)

### Restoring Max LBA

While restoring the Max LBA is not technically necessary for any `purge` level erase, it is still a best practice to ensure all data is sanitized and verify that all data is sanitized.

For a `clear` level erase, even one like ATA Security Erase, that is managed by the firmware of the device, you **MUST** restore the Max LBA before the erase. The standards only require ATA Security Erase (normal mode) to overwrite between LBA 0 and the last user-accessible LBA, which means if the drive has had a lower max LBA set, there may still be user data left on the device.

For SAS drives, this is easy as there is only one way to change the Max LBA: mode sense/mode select to modify the block descriptor.

For SATA it depends on what features the drive supports: HPA (Host Protected Area), DCO (Device Configuration Overlay), and/or AMAC (Accessible Max Address Configuration).

To keep things simple in `openSeaChest_Erase`, just use the `--eraseRestoreMaxPrep` option. 

**NOTE**: You may need to reboot after running this option and run it again if DCO is active due to requirements from the ATA standards. In some cases, the system may block or `freezelock` these features. If this option is unable to restore the MaxLBA to the native maximum address, try using a USB adapter or move to another system.

### Removing Security Settings

For TCG enabled devices, performing a `revert` or `revertSP` may be necessary. If the TCG SSC is Opal v2, Ruby, Enterprise, or Opalite then this will also change the cryptographic key and perform a purge. 

For Pyrite devices, `revert` and `revertSP` do not necessarily remove any user data...it might or it might not depending on the device's firmware and if it is new enough to specify what to do when these methods are sent to the device.
It is best to perform a `revert` or `revertSP` if at anytime this feature was activated, then follow it with one of the other sanitization methods in the table.

**NOTE:** openSeaChest tools do not currently support `revert` or `revertSP`, however these options are available in the closed-source SeaChest_Erase and SeaChest_Security tools. Seagate has it on the internal Jira tracker to make these part of openSeaChest, but a timeline is not currently available.

## Multiple Overwrite Passes

Performing multiple overwrite passes can be useful to mitigate some unlikely issues that can arise during a data sanitization using a method that does an overwrite. The downside to more overwrite passes is how much more time it will take to complete a sanitization. For HDD's, a good approximation of the time it takes to complete a single pass is ~2 hours per Terabyte.

An issue that can occur on HDDs is that when writing, if the head goes off-track or is not perfectly aligned over a track when writing, it may leave behind some information. Multiple overwrite passes allows the drive multiple opportunities to write to the sector and further minimize the possibilities of these issues occuring.

Inside openSeaChest, as well as the Sanitize Overwrite specifications, it is possible to request multiple overwrite passes during sanitize as well as to invert the data pattern between each pass. On SATA and NVMe devices the maximum is 16 passes and on SAS devices the maximum is 31 passes.

Inverting the data pattern forces each bit to change states during each pass and this may reduce the probability of leaving behind any previous data.

Note that modern HDD tracks are significantly closer to each other than in the past. The effort and technology required to even attempt recovery between tracks is extremely high. Even if the technology is available to a person trained for this level of recovery, the cost will also be extremely high to attempt this recovery. There is no guarantee recovery of data between tracks or due to off-track writes will even be successful; even after a single overwrite pass.

Approximate sanitize overwrite times of a 16TB HDD:
| # of Passes | Approximate Time to Complete |
|-------------|------------------------------|
|     1       | 32 Hours (1 day, 8 hours)|
|     2       | 64 Hours (2 days, 16 hours) |
|     3       | 96 Hours (4 days)           |
|     4       | 128 Hours (5 days, 8 hours) |
|     5       | 175 Hours (7 days, 8 hours) |
|     6       | 192 Hours (8 days)          |
|     7       | 224 Hours (9 days, 8 hours) |
|     8       | 256 Hours (10 days, 16 hours) |
|     9       | 288 Hours (12 days)         |
|    10       | 320 Hours (13 days, 8 hours)|
|    11       | 352 Hours (14 days, 16 hours)|
|    12       | 384 Hours (16 days)         |
|    13       | 416 Hours (17 days, 8 hours)|
|    14       | 448 Hours (18 days, 16 hours)|
|    15       | 480 Hours (20 days)         |
|    16       | 512 Hours (21 days, 8 hours)|

Due to the time required and the remaining theoretical data after an overwrite a crypto erase is a far better alternative than overwriting data alone.

## Seagate Sanitization Certifications

Seagate has had reviews of hardware and software to certify that they sanitize data according to the standards.

These are published here: https://www.seagate.com/enterprise-storage/enterprise-security/data-sanitization/

## Physical Destruction

Physical destruction should **only be performed after** all other sanitization methods have been attempted. Always try a purge-level or clear-level erasure first.

### Why Sanitize Before Physical Destruction?

Even destroyed drives can potentially have data recovered in specialized laboratories:
- **HDDs:** Individual platters can be read if not severely damaged, even after being removed from the drive
- **SSDs:** NAND chips can be removed from destroyed circuit boards and read with specialized equipment
- **Shredded drives:** Large fragments may still contain readable data

Performing a purge-level sanitization before physical destruction ensures data is cryptographically or physically unrecoverable, even if destruction is incomplete.

### Required Personal Protective Equipment (PPE)

**⚠️ CRITICAL SAFETY WARNING:** Always wear appropriate PPE during physical destruction to protect yourself from serious injury.

#### Mandatory PPE for All Destruction Methods:

- **👁️ Eye Protection:** Safety glasses or goggles rated for impact protection
  - Protects from airborne debris, fragments, and particles
  - Must meet ANSI Z87.1 or equivalent safety standard
  - Side shields recommended for additional protection

- **🧤 Gloves:** Heavy-duty work gloves or cut-resistant gloves
  - Protects from sharp edges, metal fragments, and chemical exposure
  - Choose chemical-resistant gloves if using chemical destruction methods
  - Replace if damaged or contaminated

- **😷 Face Mask/Respirator:** Dust mask (N95/FFP2) or respirator
  - Protects from airborne particles, dust, and fumes
  - Essential when drilling, grinding, or using chemicals
  - Use chemical-rated respirator for acid/chemical methods

- **👂 Ear Protection:** Earplugs or earmuffs (for loud methods)
  - Protects hearing from damage during drilling, crushing, or shredding
  - Required for any method producing sustained noise above 85 dB
  - Use both plugs and muffs for very loud operations

#### Additional Safety Considerations:

- **Ventilation:** Perform destruction in well-ventilated areas or outdoors
- **Workspace:** Use a stable work surface and secure the drive before destruction
- **Containment:** Use a containment box or tarp to catch debris and fragments
- **Disposal:** Follow local regulations for disposal of electronic waste and hazardous materials
- **Professional Services:** Consider professional shredding/destruction services for large volumes or high-security requirements

### Destruction Methods (After Sanitization)

Once sanitization is complete, these methods ensure physical destruction:

#### Mechanical Methods:
- **Professional shredding:** Industrial shredders designed for electronics (recommended for bulk)
- **Drilling:** Multiple holes through platters (HDDs) or NAND chips (SSDs)
- **Crushing:** Industrial crushers or hydraulic presses
- **Disassembly + platter destruction:** Remove platters and physically bend/break them
  - **⚠️ Glass Platter Warning:** Modern drives often use glass platters which shatter into very small, sharp shards when dropped or broken. Do not attempt to repurpose platters (e.g., as mirrors) as they are coated with various chemicals for drive operation that may not be safe for other uses. Glass platters can shatter unexpectedly, creating dangerous sharp fragments.

#### Chemical Methods (Specialized):
- **Acid dissolution:** Only in controlled, professional environments with proper hazmat handling
- **Not recommended for general users** due to extreme safety and environmental risks

### Professional Services

For organizations with compliance requirements (GDPR, HIPAA, DoD, etc.), professional destruction services offer:
- Certified purge-level sanitization
- Witnessed destruction
- Certificates of destruction for compliance documentation
- Proper recycling and disposal
- Protection from liability

**Remember:** Physical destruction alone, without prior sanitization, is **not sufficient** for high-security data. Always sanitize first, then destroy.

---

## Related Pages

- **[Sanitize Feature](Sanitize-Feature)** - In-depth technical details about sanitize commands
- **[How To Check Drive Health](How-To-Check-Drive-Health)** - Verify drive health before sanitization operations
- **[ATA Security Feature](ATA-Security-Feature)** - ATA Security Erase as a sanitization method
- **[Format, Fast Format, And Sector Sizes](Format,-Fast-Format,-And-Sector-Sizes)** - Understanding format vs sanitization
- **[Introduction To Command Line Tools](Introduction-To-Command-Line-Tools)** - Getting started with openSeaChest
