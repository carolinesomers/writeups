# writeups

Personal CTF writeups. Each one follows the same structure: Summary, Context, Vulnerability, Exploitation, Remediation.

Most of the CTFs I complete fall into one of the following 3 categories"
- **Cryptography** — mostly attacking weak randomness and weak implementations of cryptographic protocols.
- **Binary exploitation** — stack-based memory corruption and control-flow hijacking on x86 Linux binaries.
- **Reverse engineering** — Extracting hidden information or finding program vulnerabilities from a compiled binary file. These often go hand in hand with other types of challenges, especially binary exploitation.

Solve scripts (`solve.py` / `solve.sage`) are included alongside each writeup and are runnable against the original challenge artifacts where those are redistributable.

## Index

| Competition | Challenge | Category | Technique |
|---|---|---|---|
| DEF CON Quals 2025 | [`tenspades`](defcon-quals-2025/tenspades) | crypto | Recovered LCG multiplier from a leaked shuffle to predict a Fisher-Yates deck shuffle |
| KalmarCTF 2025 | [`basic-sums`](kalmarctf-2025/crypto/basic-sums) | crypto | Recovered a flag from digit-sum leakage across bases using the Chinese Remainder Theorem |
| LA CTF 2025 | [`quickprime`](lactf-2025/crypto/quickprime) | crypto | Factored an RSA modulus by exploiting LCG-related primes via quadratic congruence |
| picoCTF | [`rsa_oracle`](picoctf/crypto/rsa_oracle) | crypto | Chosen-ciphertext attack on a textbook-RSA oracle to recover an AES key |
| picoCTF | [`local-target`](picoctf/pwn/local-target) | pwn | Classic stack buffer overflow (`gets()`) to overwrite a local control variable |
| RITSEC CTF 2025 | [`bit-burger`](ritsecctf-2025/pwn/bit-burger) | pwn | Uninitialized function pointer turned into an arbitrary-call primitive to bypass an admin check |

## Layout

```
<competition>/<category>/<challenge>/
  README.md   — writeup
  solve.py    — exploit / solve script
  ...         — challenge artifacts (binary, source, provided files)
```
