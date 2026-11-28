# Networkwalks-B084-week3-Password-Cracking

## Cybersecurity Training & Internship Journey with NETWORKWALKS

## Overview

This week focused on *Password Cracking & Hash Analysis*, exploring how password-protected PDF files can be assessed by extracting their hashes and testing them with different password-auditing tools.

**Topics Covered:**
- PDF hash extraction and identification of `$pdf$` signatures
- Local password auditing with John the Ripper (JTR) and Johnny GUI
- Configuring JTR with target files and attack options
- Browser-based password recovery using NetworkWalks tools
- Verifying recovered passwords against the original PDF files

**Disclaimer:** This experiment was performed only for educational and cybersecurity training purposes using authorized laboratory files, in a controlled lab environment.

## Tools & Technologies Used

| Tool | Purpose |
| :--- | :--- |
| John the Ripper (JTR) | Password auditing and recovery tool |
| Johnny GUI | Graphical frontend for John the Ripper |
| PDF Hash Extractor | Used to obtain the PDF password hash |
| NetworkWalks Hash Calculator | Browser-based PDF hash extraction |
| NetworkWalks Password Cracker | Hash-based password recovery tool |
| Windows PC & Web Browser | Lab environment |

## Lab 1: Password Cracking with John the Ripper & Johnny GUI

The first part of the practical involved setting up John the Ripper on Windows and using Johnny GUI to perform password recovery against a protected PDF.

**Methodology:**
1. Installed John the Ripper and Johnny GUI on the Windows system.
2. Configured Johnny to locate the `john.exe` executable from the JTR run directory.
3. Processed the encrypted PDF using a PDF hash extraction tool.
4. Obtained the PDF hash in `$pdf$...` format.
5. Saved the extracted hash into a text file for use with JTR.
6. Loaded the hash file into Johnny using the password-file option.
7. Started the password recovery process.
8. Used the recovered password to open the original protected PDF and verify the result.

**Redacted hash format used:**
<pre><code>$pdf$4*4*128*[REDACTED]</code></pre>

This exercise provided practical experience with preparing hash data and using a local password-auditing tool through a graphical interface.

## 📷 Screenshots

<!-- Apne screenshots repository mein upload karke unke exact filenames neeche likhein -->
<!-- ![Screenshot 1](Screenshot-1.png) -->
<!-- ![Screenshot 2](Screenshot-2.png) -->

## 🔬 Lab 2: Password Cracking with NetworkWalks Tools

The second part of the experiment used NetworkWalks' browser-based tools to understand an alternative password-recovery workflow.

**Methodology:**
1. Prepared the encrypted PDF files supplied for the practical.
2. Uploaded the protected PDF to the NetworkWalks Hash Calculator.
3. Extracted the corresponding `$pdf$...` hash.
4. Copied the generated hash into the NetworkWalks Password Cracker.
5. Started the password-recovery process.
6. Waited for the tool to identify a matching password.
7. Tested the recovered password against the protected PDF.

**Redacted hash format used:**
<pre><code>$pdf$4*4*128*[REDACTED]</code></pre>

## Key Learning

This practical helped build a complete understanding of the relationship between a protected PDF, its extracted hash, and password-auditing tools.

It also provided hands-on exposure to two different approaches:
- A locally configured *JTR + Johnny GUI* environment
- A *browser-based NetworkWalks* workflow

The main takeaway was how password complexity directly affects the practicality of password recovery — and why strong, unique passwords are an important part of file security.

## Conclusion

Week 3 provided valuable hands-on experience with password cracking and hash analysis. Working with both John the Ripper and NetworkWalks tools helped build a practical understanding of hash extraction, password auditing, and result verification.

The experiment was conducted strictly within an authorized cybersecurity training environment.

*Part of the Cybersecurity Training & Internship series with [NETWORKWALKS](https://networkwalks.com)*ing
