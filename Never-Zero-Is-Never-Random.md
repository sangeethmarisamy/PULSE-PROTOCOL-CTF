# Shaastra CTF 2027 – Never Zero Is Never Random

**Team:** PULSE PROTOCOL  
**Participant:** Sangeeth Marisamy  
**Category:** Cryptography  
**Difficulty:** Advanced  
**Status:** Solved  
**Flag Format:** `Shaastra{...}`

## 1. Challenge Overview

The challenge involved recovering an encrypted vault key from two sets of Shamir-like secret shares.

The provided files were:

- `shares_meera.csv`
- `shares_kabir.csv`
- `vault.enc`

Each CSV contained two shares per hour, collected across 1,080 different hours.

The key observation was that the same 32-byte secret key was reused across all hours, while the polynomial coefficients changed every hour.

The objective was to recover the original key and decrypt the encrypted vault.

## 2. Understanding the Share Structure

Each CSV row contained:

```text
hour, x, share_hex
```

The participants had fixed evaluation points:

| Participant | Evaluation point |
|---|---:|
| Meera | 2 |
| Kabir | 5 |

Each share was 32 bytes long, representing 32 independent byte-level polynomial evaluations.

The polynomial was:

\[
f(x)=s\oplus(a_1x)\oplus(a_2x^2)
\]

Where:

- \(s\) is the secret key byte.
- \(a_1\) and \(a_2\) are random coefficients.
- Both coefficients are selected from 1 to 255.
- Arithmetic takes place in \(GF(2^8)\).

The coefficients change every hour, but the secret byte remains constant.

## 3. Understanding GF(2⁸) Arithmetic

The challenge uses the AES finite field with irreducible polynomial:

\[
x^8+x^4+x^3+x+1
\]

represented by `0x11B`.

Important operations:

- Addition and subtraction use XOR.
- Multiplication uses finite-field multiplication.
- Division uses multiplication by the field inverse.

One important detail is:

\[
5^2=17
\]

in \(GF(2^8)\), rather than decimal 25.

## 4. Deriving the Equations

For one byte position, the two shares are:

\[
y_2=f(2)
\]

\[
y_5=f(5)
\]

Expanding:

\[
y_2=s\oplus(2a_1)\oplus(4a_2)
\]

\[
y_5=s\oplus(5a_1)\oplus(17a_2)
\]

For a candidate secret byte \(s\), the equations determine the corresponding coefficients \(a_1\) and \(a_2\).

The important weakness is that the coefficients are never allowed to be zero.

## 5. Recovering the Secret Byte

The equations can be rearranged using finite-field arithmetic.

For every candidate secret byte:

1. Calculate the corresponding coefficients for each hour.
2. Reject candidates that produce a zero coefficient.
3. Retain candidates that satisfy the nonzero-coefficient constraint across all 1,080 hours.
4. Repeat for all 32 byte positions.

This process reconstructs the complete secret key.

The important insight was that the same secret was reused while the coefficients changed across hours.

## 6. Recovered Encryption Key

The recovered 32-byte key was:

```text
26974403911edd1dd5a2bbbe529716838a31412a8ecc058df622e15d4d327a23
```

This is a 256-bit AES key.

## 7. Decrypting vault.enc

After recovering the key, I analyzed the encrypted file format.

The challenge stored the encrypted data as:

```text
nonce (12 bytes) || authentication tag (16 bytes) || ciphertext
```

The encryption algorithm was AES-256-GCM.

The data was separated as follows:

```python
nonce = blob[:12]
tag = blob[12:28]
ciphertext = blob[28:]
```

The Python `cryptography` library's AESGCM implementation expects the ciphertext followed by the authentication tag.

The decryption operation was:

```python
AESGCM(key).decrypt(nonce, ciphertext + tag, None)
```

## 8. Recovered Plaintext

The decrypted vault revealed:

```text
PRIZE VAULT // release code

code: Shaastra{never.zero.is.never.random.c58e}

Change the code after the ceremony.
```

## 9. Final Flag

```text
Shaastra{never.zero.is.never.random.c58e}
```

## 10. Root Cause and Cryptographic Weakness

The central weakness was the restriction that both polynomial coefficients must always be nonzero.

Although each hour used fresh random coefficients, the same secret key was reused across all 1,080 hours.

Each hour's two shares imposed constraints on the possible secret byte values.

Intersecting these constraints across all hours allowed the original secret to be recovered.

The weakness came from the combination of:

- Reusing the same secret across multiple sharing rounds.
- Restricting random polynomial coefficients to nonzero values.
- Revealing two evaluations at fixed points in every round.

## 11. Conclusion

This challenge demonstrated how seemingly minor restrictions in a cryptographic implementation can weaken an otherwise valid secret-sharing construction.

By analyzing the polynomial structure, understanding AES finite-field arithmetic, deriving coefficient equations, and filtering candidate secret bytes across 1,080 hours, I reconstructed the 256-bit AES key.

Finally, I used AES-256-GCM to decrypt the vault and recover the flag.

**Challenge Status: SOLVED**

## 12. AI Usage Disclosure

AI assistance was used for challenge analysis, cryptographic concept explanations, debugging, mathematical reasoning, and writeup preparation.

**AI Tool:** ChatGPT  
**Conversation Reference:** ADD THIS CHALLENGE'S CHATGPT SHARE LINK

Only chat-based AI assistance was used. No agentic AI tools were used.
