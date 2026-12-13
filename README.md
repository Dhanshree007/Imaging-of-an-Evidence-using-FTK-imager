# Imaging-of-an-Evidence-using-FTK-imager

## 1. Objective

To acquire selected sample evidence files and directories using FTK Imager by creating a forensic image container in E01 format. The objective is to understand the logical acquisition process and verify the integrity of the acquired data using cryptographic hash values.

## 2. Theory and Concepts

### 2.1 Logical vs. Physical Imaging

- **Physical Imaging:** Involves acquiring data from an entire storage device or partition on a sector-by-sector basis. It can include allocated space, unallocated space, and other data remnants.
- **Logical Imaging:** Captures selected files, folders, or logical data accessible through the file system. It does not necessarily include deleted files or unallocated space.

### 2.2 Forensic Image Formats

Common forensic image formats include:

- **E01 (Expert Witness Format):** A forensic image format that supports metadata, compression, segmentation, and integrity verification.
- **RAW (.dd / .raw):** A bit-for-bit representation of acquired data without additional forensic container metadata.

### 2.3 Integrity Verification and Hashing

Cryptographic hash functions generate fixed-length values that help verify data integrity.

- **MD5:** Generates a 128-bit hash value.
- **SHA-1:** Generates a 160-bit hash value.
- **SHA-256:** Generates a 256-bit hash value and is recommended for stronger modern integrity verification.

Matching hash values indicate that the compared data has not changed with respect to the calculated hash, subject to the limitations of the hash algorithm.

## 3. Requirements and Tools Used

| Component | Description |
|---|---|
| Operating System | Windows |
| Forensic Tool | FTK Imager |
| Acquisition Method | Custom Content Image |
| Source Directory | `C:\Sample_Evidence` |
| Destination Directory | `C:\Forensics_Output\Disk_Image` |
| Image Format | E01 |

### Sample Evidence Environment

A local sample evidence directory was created containing test documents and data files. This directory served as the source for the acquisition process.

## 4. Step-by-Step Execution Procedure

### Step 1: Creating a Sample Evidence Directory

1. Created a folder named `C:\Sample_Evidence`.
2. Added sample text documents and data files to the directory.
3. Confirmed that the sample files were available before starting acquisition.

**Explanation:** A controlled sample directory provides a suitable environment for practising logical evidence acquisition without imaging the entire system drive.

### Step 2: Configuring the Destination Directory

Created a separate directory to store the acquired forensic image.

```cmd
mkdir C:\Forensics_Output\Disk_Image
```

**Explanation:** Maintaining a separate destination directory helps organize acquired evidence and prevents confusion between original source data and generated forensic image files.

### Step 3: Performing Custom Content Imaging Using FTK Imager

1. Launched FTK Imager with administrator privileges.
2. Navigated to **File → Create Disk Image**.
3. Selected **Contents of a Folder** (Custom Content Image, depending on the tool version) as the acquisition source.
4. Clicked **Add** and browsed to `C:\Sample_Evidence`.
5. Selected the source folder and confirmed the selection.
6. Added an image destination.
7. Selected **E01 (Expert Witness Format)** as the output image format.
8. Specified the destination path:

   `C:\Forensics_Output\Disk_Image\`

9. Configured the available case information and acquisition settings.
10. Started the acquisition process and waited for completion.

**Explanation:** Custom content imaging allows investigators to acquire selected files and directory structures into a forensic image container. This is useful when the investigation requires specific files rather than an entire storage device.

### Step 4: Integrity Verification

1. Allowed FTK Imager to complete the acquisition and verification process.
2. Examined the generated image information and hash values.
3. Checked the verification status reported by the tool.
4. Confirmed that the acquired image passed the available integrity verification.

**Explanation:** Hash values help establish whether acquired data remains unchanged between acquisition and subsequent verification. Recording these values supports evidence integrity documentation.

## 5. Observations and Results

- Successfully created a forensic image container from the sample evidence directory.
- Used the E01 image format for storing the acquired content.
- Stored the generated image in the designated output directory.
- Observed the cryptographic hash values generated during acquisition.
- Verified the integrity of the acquired image using the verification functionality provided by FTK Imager.

### Output Location

```text
C:\Forensics_Output\Disk_Image\
```

### Result

The custom content acquisition was completed successfully, and the generated forensic image passed the available integrity verification.

## 6. Conclusion

Forensic image acquisition was successfully performed using FTK Imager through the Custom Content Imaging method.

The practical provided hands-on experience in selecting source evidence, configuring an acquisition destination, creating an E01 forensic image container, and verifying data integrity using cryptographic hashes.

This exercise demonstrates the importance of controlled evidence acquisition and integrity verification in digital forensic investigations.

## 7. Learning Outcomes

- Understood the difference between logical and physical imaging.
- Gained practical experience with FTK Imager.
- Learned how to create an E01 forensic image container.
- Understood the role of cryptographic hashing in evidence integrity.
- Practised organizing acquired evidence for subsequent forensic examination.

## 8. Screenshots and Evidence

Screenshots documenting the acquisition process and verification results are maintained in the repository's screenshots directory.

These screenshots provide visual documentation of the practical execution and its results.
