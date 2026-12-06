# PASSWORD CRACKING LAB REPORT — Week 3

**Sujal Rao — B084D — Networkwalks — Week 3**

This repository documents my Week 3 cybersecurity internship project tasks with **Networkwalks**, covering password hash extraction, dictionary/brute-force attacks, and password recovery across two hands-on modules.

---

## Project Modules

### Module 1 — Password Cracking with John the Ripper (JTR) & Johnny GUI
- **Objective:** Recover the password of a protected PDF file (`My Locked PDF1.pdf`) using **John the Ripper** (`john.exe`) and **Johnny** (GUI).
- **Workflow:**
  1. Configured Johnny GUI with `john.exe`.
  2. Extracted the `$pdf$` hash from the encrypted PDF and saved it to `hash1.txt`.
  3. Executed a password cracking attack in Johnny to recover the password and unlock the PDF.

### Module 2 — Password Cracking with Networkwalks Online Tools
- **Objective:** Extract the PDF hash and crack the password using **Networkwalks Hash Calculator** and **Networkwalks Password Cracker** in the browser.
- **Workflow:**
  1. Uploaded the locked PDF to [Networkwalks Hash Calculator](https://networkwalks.com/hash-calculator/) to extract the `$pdf$` hash.
  2. Ran a dictionary attack on [Networkwalks Password Cracker](https://networkwalks.com/password-cracker/) to recover the password and unlock the PDF.

---

## Captured Flags & Evidence

| No. | Flag | Evidence |
| --- | --- | --- |
| 1 | `nw{networkwalks_flag1_jtr_270521_1}` | [Flag-1-JTR.jpg](./Flag-1-JTR.jpg) |
| 2 | `nw{networkwalks_flag_260821_1}` | [Flag-2-Networkwalks.jpg](./Flag-2-Networkwalks.jpg) |
| 3 | `nw{networkwalks_persistence_jtr_270521}` | [Flag-3-Persistence-JTR.jpg](./Flag-3-Persistence-JTR.jpg) |
