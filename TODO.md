---
created: 2026-12-27
last_updated: 2026-12-27
---

# BatCenter - Issues & TODO

Source: Reader feedback (`ponmudi`, `fbponmudi@gmail.com`, 2025-06-10) + audit of `https://batch-man.com/batc.bat` (2026-12-27).

- [ ] **Fix URLs missing `https://`:** `batc.bat` runs `Curl -L "www.batch-man.com/bat/7za.exe.hex"` and `bat.7z`, which hit `HTTP 301` redirects. Update both to `https://batch-man.com/bat/...`.
- [ ] **Fix install/update order:** `batc.bat` runs `Call Bat update` *before* copying files into `%LocalAppData%\BatCenter\Files` and *before* adding `%LocalAppData%\BatCenter` to `PATH`. Create the directory and copy files first.
- [ ] **Debug `bat` runtime error:** Reader hit `The filename, directory name, or volume label syntax is incorrect. Invalid parameter. Type 'bat /?' for help.` Check `Bat.bat` and `bat.7z` on Windows for unquoted paths or empty variables.
- [ ] **Verify downloaded file sizes** before calling `expand` / `7za`.
- [ ] **Follow-up promise:** Email `ponmudi` once fixed and tested (initial reply sent 2026-12-27).
- **Do NOT:** remove `https://batch-man.com/batc.bat` or break the `curl -L` one-liner shown in YouTube videos.
