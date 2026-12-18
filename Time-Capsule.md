# Shaastra CTF 2027 – Time Capsule

**Team:** PULSE PROTOCOL  
**Participant:** Sangeeth Marisamy  
**Category:** Crypto  
**Difficulty:** Beginner  
**Points:** 50  
**Status:** Solved

## 1. Challenge Description

Arjun created a time-capsule application that encrypts a message without requiring a password.

The challenge description provided an important hint:

> The key is the moment you seal it.

We were given three files:

- `note.txt`
- `capsule.py`
- `capsule.bin`

The objective was to recover the encrypted message and retrieve the flag.

## 2. Initial File Analysis

I extracted the challenge archive:

```bash
mkdir -p ~/CTF/TimeCapsule
cd ~/CTF/TimeCapsule
unzip ~/Downloads/c1_time_capsule.zip -d extracted
cd extracted
```

I listed the files and identified their types:

```bash
ls -lah
file *
```

The archive contained a Python encryption script, an encrypted binary file, and a text note.

## 3. Analyzing the Encryption Algorithm

I inspected the encryption script:

```bash
cat capsule.py
```

The important code was:

```python
moment = time.time_ns() // 1_000_000

key = hashlib.sha256(
    str(moment).encode()
).digest()[:16]

iv = os.urandom(16)

ct = AES.new(
    key,
    AES.MODE_CBC,
    iv
).encrypt(pad(message, 16))
```

From the code, I identified:

| Component | Algorithm / Value |
|---|---|
| Encryption | AES |
| Key size | 128 bits |
| Mode | CBC |
| Key derivation | SHA-256 |
| IV | Random 16 bytes |
| Timestamp precision | Milliseconds |

The key was derived from the Unix timestamp in milliseconds when the message was encrypted.

## 4. Analyzing the Note

I inspected the accompanying note:

```bash
cat note.txt
```

The note provided:

- Date: 28 November 2026
- Time: 11:47 PM
- Location: Chennai

Chennai follows Indian Standard Time (UTC+05:30).

The exact millisecond timestamp was unknown, so I needed to search a small timestamp window around the recorded time.

## 5. Developing the Decryption Script

I created a Python script named `solve.py` to test candidate timestamps.

```python
import hashlib
from datetime import datetime, timezone, timedelta
from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad

data = open("capsule.bin", "rb").read()

iv, ct = data[:16], data[16:]

# Chennai timezone
ist = timezone(timedelta(hours=5, minutes=30))

center = datetime(
    2026, 11, 28, 23, 47, 0,
    tzinfo=ist
)

base = int(center.timestamp() * 1000)

# Search around the recorded time
start = base - 5 * 60 * 1000
end = base + 5 * 60 * 1000

print("[+] Starting timestamp brute force...")

for moment in range(start, end):

    key = hashlib.sha256(
        str(moment).encode()
    ).digest()[:16]

    try:
        cipher = AES.new(
            key,
            AES.MODE_CBC,
            iv
        )

        plaintext = unpad(
            cipher.decrypt(ct),
            16
        )

        if b"Shaastra{" in plaintext:
            print("\n[+] FLAG FOUND!")
            print(plaintext.decode(errors="replace"))
            print("[+] Timestamp:", moment)
            break

    except ValueError:
        continue

else:
    print("[-] Not found in this window.")
```

## 6. Executing the Script

I executed the script:

```bash
python3 solve.py
```

The script:

1. Read the encrypted capsule.
2. Extracted the 16-byte IV and ciphertext.
3. Converted the note's date and time into Unix milliseconds.
4. Generated candidate timestamps.
5. Derived an AES key using SHA-256 for each candidate.
6. Attempted AES-CBC decryption.
7. Checked the decrypted plaintext for the flag format.

## 7. Recovered Result

The script successfully recovered the original message.

**Recovered timestamp:**

```text
1795889870721
```

**Recovered plaintext:**

```text
Dear future me,

if you are reading this, the capsule worked.
the code to claim the prize is

Shaastra{time.is.not.a.secret.key.2b9f}

- A
```

## 8. Final Flag

```text
Shaastra{time.is.not.a.secret.key.2b9f}
```

## 9. Vulnerability and Learning

The challenge demonstrated the weakness of using a predictable timestamp as a cryptographic key source.

SHA-256 is a secure hash function, but hashing a predictable timestamp does not make the original input secret.

An attacker who knows the approximate encryption time can generate candidate timestamps, derive corresponding keys, and attempt decryption.

**Key Takeaway:** Cryptographic keys should be generated using a cryptographically secure random number generator instead of predictable timestamps.

## 10. AI Usage Disclosure

AI assistance was used for challenge analysis, understanding cryptographic concepts, debugging, command explanations, and writeup preparation.

**AI Tool:** ChatGPT  
**Conversation Reference:** https://chatgpt.com/share/6b256104-a284-83e8-a833-fd61f1c61d03

Only chat-based AI assistance was used. No agentic AI tools were used.
