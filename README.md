# Simple Console Hasher

A Java console tool that hashes text or files with MD5, SHA-1 or SHA-256. Each new hash is saved to `hashes.txt`, so you can check later whether a file or string has changed.

## Features

- Hash a typed string with MD5, SHA-1 or SHA-256
- Hash any file (picked with a file dialog) with any of the three algorithms
- Save each new hash to `hashes.txt` and report duplicates
- List all saved hashes

## Running it

```bash
javac -d bin src/FileHashing.java
java -cp bin FileHashing
```

Requires a JDK (8 or later) and a desktop session for the file picker.

## Which algorithm to use

| Algorithm | Status | Fine for | Not for |
|---|---|---|---|
| MD5 | Broken (practical collisions) | Spotting accidental corruption | Anything an attacker could tamper with |
| SHA-1 | Broken (practical collisions since 2017) | Legacy checksums | Signatures, integrity against attackers |
| SHA-256 | Secure | File integrity, evidence verification | Password storage (too fast, use bcrypt, scrypt or Argon2) |

The menu labels MD5 and SHA-1 as insecure and marks SHA-256 as recommended.

## Ideas for improvement

- Verify mode: compare a file against a known hash and report match or mismatch
- Save the algorithm and file name with each hash, not just the digest
- Use one shared `Scanner`, so piped input works for scripting

## Author

Tazzzzzzzzzz
