# Layered Exfiltration

A forensics CTF challenge testing metadata analysis and encoded-credential recovery.

## Challenge Overview

A two-stage forensics challenge testing metadata analysis and encoded-credential recovery. Participants must extract a hidden clue from image metadata, decode it, and use the result to unlock a protected archive containing the flag.

## Setup Instructions

1. Download both `evidence.jpeg` and `flag.zip`.
2. No special software is required — any EXIF viewer (online tool, exiftool, or Windows-compatible alternative) and any Base64 decoder (e.g. CyberChef) will work.
3. Any standard archive tool capable of opening password-protected ZIPs (WinRAR, 7-Zip, unzip) is sufficient for the final step.

## Challenge Story / Scenario

During a routine security audit, an employee's workstation was flagged for unusual activity shortly before their abrupt resignation. The machine was imaged, and investigators recovered a single photo and an encrypted archive from the desktop. The photo looks ordinary — but appearances can be deceiving. Can you recover what the employee was trying to protect?

## Flag Location / Logic

- The flag itself lives inside `flag.zip`, in plain text.
- `flag.zip` is password-protected; the password is not given directly.
- The password is hidden, Base64-encoded, inside the EXIF `UserComment` metadata field of `evidence.jpeg`.
- Participants must extract that metadata field, decode it from Base64, and use the result as the archive password.

## Expected Solution Path

1. Inspect `evidence.jpeg`'s metadata (via an EXIF viewer or equivalent tool) and locate the `UserComment` field.
2. Decode the Base64 string found there (e.g., using CyberChef's "From Base64" operation).
3. The decoded text reveals the password in the format `zip_password=<password>`.
4. Use this password to open `flag.zip`.
5. Read the flag from the extracted text file.
Demo: https://drive.google.com/file/d/1TPmyTHJrm_9I2_b6GwDmquap7R-P9G20/view?usp=sharing

## Learning Outcomes

Participants will leave this challenge understanding that:

- Image files often carry hidden metadata worth inspecting during forensic investigations.
- Base64 is a common, easily reversible encoding scheme used to obscure (not securely encrypt) data.
- Real-world incident response frequently involves chaining several simple techniques together rather than relying on one single "trick."
