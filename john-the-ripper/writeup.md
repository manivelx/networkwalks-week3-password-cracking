# John the Ripper — Password Cracking

**Task:** Crack the passwords of `targets/My Locked PDF1.pdf`, `PDF2.pdf`, and
`PDF3.pdf` using JTR John and Johnny (GUI) on a Kali Linux VM, where JTR is
pre-installed.

## Tools
- [John the Ripper](https://www.openwall.com/john/) — CLI password cracker
- [Johnny](https://openwall.info/wiki/john/johnny) — GUI front-end for JTR

## Steps

1. **Install tools** — on Windows: download John the Ripper (jumbo build) and
   Johnny GUI, install Johnny, then in *Settings → John the Ripper executable*
   browse to `john.exe` inside the extracted `run` folder. On Kali Linux, JTR
   is pre-installed at `/usr/sbin/john` — no install step needed.

2. **Extract the hash** — for each locked PDF, either upload it to a PDF hash
   extractor (a `pdf2john`-based tool, e.g. onlinehashcrack.com) or run
   `pdf2john.pl` locally on Kali. Copy the full hash string starting with
   `$pdf$...`.
   > Note: strip any stray `b'` prefix/quotes some online tools add before saving.

3. **Save the hash** — paste into Notepad/a text file and save (e.g. `hash1.txt`).

4. **Load into Johnny** — `Open password file` → select the saved hash file.

5. **Run the attack** — click `Start new attack`. Johnny/John tries candidate
   passwords against the PDF hash until a match is found.

6. **Results:**

   **PDF1** — cracked in Johnny, then verified by unlocking the file:

   ![PDF1 hash cracked in Johnny](01-pdf1-hash-loaded-in-johnny-cracked-password1.png)
   ![PDF1 unlocked, flag captured](02-pdf1-unlocked-flag-captured.png)

   **PDF2** — cracked in Johnny, then verified by unlocking the file:

   ![PDF2 hash cracked in Johnny](03-pdf2-hash-loaded-in-johnny-cracked-password1.png)
   ![PDF2 unlocked, flag captured](04-pdf2-unlocked-flag-captured.png)

   **PDF3** — cracked in Johnny, then verified by unlocking the file:

   ![PDF3 hash cracked in Johnny](05-pdf3-hash-loaded-in-johnny-cracked-1qaz2wsx.png)
   ![PDF3 unlocked, flag captured](06-pdf3-unlocked-flag-captured.png)

   | Target | Cracked password |
   |---|---|
   | `My Locked PDF1.pdf` | `password1` |
   | `My Locked PDF2.pdf` | `password1` |
   | `My Locked PDF3.pdf` | `1qaz2wsx` |

7. **Verify** — open each PDF in Adobe Acrobat Reader, enter the recovered
   password at the prompt. All three unlock and reveal a "flag captured"
   confirmation page from the lab (shown above).

## Notes
- On Kali Linux, `pdf2john.pl` extracts the hash locally instead of using an
  online tool — no upload of the target file needed.
- Cracking time depends on password complexity and wordlist size: `password1`
  and `1qaz2wsx` are both common enough to be found almost instantly against
  a small built-in wordlist.
- Screenshots (01–06) are in this folder, in order — a Johnny crack followed
  by the unlocked-PDF flag page for each of the three targets.
