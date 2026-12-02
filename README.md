# Caesar Cipher in C

A Caesar cipher written in C, with separate programs for encryption and decryption. Text is read from **stdin** and the result is written to **stdout**, so the programs work with files and pipes.

Unlike the classic version, the shift runs over a **61-character alphabet**: lowercase letters, common symbols and digits.

```
a–z  ( < = + ) [ * / ] { > ! - } ? \ & | % _ ; " # . '  0–9
```

Spaces, tabs and newlines are kept as they are. Characters outside the alphabet, such as uppercase letters, are dropped.

## Build

```bash
gcc encryption.c -o encrypt
gcc decryption.c -o decrypt
```

## Usage

The shift is set by `#define key 4` at the top of both files. Use the same value in both.

```bash
# Linux / macOS
./encrypt < input.txt > encrypted.txt
./decrypt < encrypted.txt > decrypted.txt
```

```powershell
# Windows PowerShell
Get-Content input.txt | .\encrypt.exe > encrypted.txt
Get-Content encrypted.txt | .\decrypt.exe > decrypted.txt
```
