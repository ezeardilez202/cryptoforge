# 🔐 CryptoForge v2.0

Multi-algorithm cryptography toolkit built in Python.

## Supports
- AES-256-CBC / AES-256-GCM
- ChaCha20-Poly1305
- RSA-2048 / RSA-4096
- Fernet
- Vigenère / Caesar / ROT13 / XOR / One-Time Pad
- HMAC-SHA256 / HMAC-SHA512
- Base64 / Base85 / Base32
- Password strength analysis
- Key & password generation

## Usage
```bash
python crypto_tool.py --interactive
python crypto_tool.py hash --text "hello" --algo sha256
python crypto_tool.py aes enc --text "secret"
```

## Requirements
```bash
pip install cryptography argon2-cffi
```
