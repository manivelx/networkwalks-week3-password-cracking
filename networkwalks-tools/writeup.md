# Networkwalks Tools — Password Cracking

**Task:** Crack the passwords of `targets/My Locked PDF1.pdf`, `PDF2.pdf`, and
`PDF3.pdf` using the Networkwalks Hash Calculator and Password Cracker
(browser-based, no install needed).

## Tools
- [Hash Calculator](https://networkwalks.com/hash-calculator/) — extracts a
  crackable `$pdf$...` hash from a password-protected PDF (runs locally in
  the browser; nothing is uploaded)
- [Password Cracker](https://networkwalks.com/password-cracker/) — dictionary
  attack against the extracted hash

## Steps (repeated for each target PDF)

1. Open the **Hash Calculator** → `PDF` tab → upload the locked PDF.

   ![Hash Calculator opened](01-hash-calculator-opened.png)

2. The tool parses it locally and outputs a hash starting with `$pdf$4*4*128*...`
   (Revision R4, Version V4, Key length 128 bit).
3. Copy the full hash value.
4. Open the **Password Cracker** → paste the hash into the `PDF HASH` field.

   ![Password Cracker opened](03-password-cracker-opened.png)

5. Leave the built-in wordlist active (100 passwords) or upload a custom
   `.txt` wordlist.
6. Click **Start Cracking** — the tool tries each word in the list and
   reports match/no-match live.
7. Open the locked PDF and enter the recovered password to confirm it unlocks
   and reveals the lab's flag page.

## Results

**PDF1** — hash extracted, cracked, then verified:

![PDF1 hash extracted](02-pdf1-hash-extracted.png)
![PDF1 cracked — password1](04-pdf1-cracked-password1.png)
![PDF1 unlocked](05-pdf1-unlocked-flag-captured.png)

**PDF2** — hash extracted, cracked, then verified:

![PDF2 hash extracted](06-pdf2-hash-extracted.png)
![PDF2 cracked — password1](07-pdf2-cracked-password1.png)
![PDF2 unlocked, flag captured](08-pdf2-unlocked-flag-captured.png)

**PDF3** — hash extracted, cracked, then verified:

![PDF3 hash extracted](09-pdf3-hash-extracted.png)
![PDF3 cracked — 1qaz2wsx](10-pdf3-cracked-1qaz2wsx.png)
![PDF3 unlocked, flag captured](11-pdf3-unlocked-flag-captured.png)

| Target | Cracked password | Outcome |
|---|---|---|
| `My Locked PDF1.pdf` | `password1` | unlocked |
| `My Locked PDF2.pdf` | `password1` | unlocked, flag captured |
| `My Locked PDF3.pdf` | `1qaz2wsx` | unlocked, flag captured |

## Notes
- Both tools run entirely client-side in the browser — no file or hash is
  uploaded to a server.
- Time to crack depends on wordlist size and password position within it.
- Screenshots (01–11) are in this folder, in order — hash extraction, crack,
  and unlocked-flag confirmation for each of the three targets in turn.
