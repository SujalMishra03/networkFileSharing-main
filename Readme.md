# Network File Sharing System with TLS Encryption (C++)

A secure, multi-client file sharing system built in C++, utilizing TCP sockets and OpenSSL (TLS) for encrypted communication.
It supports secure authentication, file uploads and downloads, directory management, and detailed audit logging — essentially functioning as a lightweight, encrypted FTP-style server.

---

## Features

- TLS-encrypted communication using OpenSSL
- User authentication via users.txt
- File operations: LIST, GET, PUT, MKDIR, RM
- Comprehensive audit logs (logs/server.log)
- Multi-threaded server for concurrent clients
- Lightweight text command protocol over TLS
- Cross-platform: Linux and Windows (MinGW/MSYS2)
- Built with modern C++17 (std::filesystem, std::thread)

---

## Project Structure

project/
- server.cpp      — TLS secured server
- client.cpp      — TLS secured client
- server.crt          — Server certificate (example)
- server.key          — Server private key (example)
- users.txt           — Credentials file (username:password:role)
- server_files/       — Server storage directory
- downloads/          — Client downloads folder
- logs/               — Server logs (logs/server.log)

---

## Prerequisites

Linux (Debian/Ubuntu/WSL)
- build-essential, pkg-config, libssl-dev

Fedora / RHEL / CentOS
- openssl-devel, gcc-c++

Windows (MSYS2 / MinGW64)
- mingw-w64 toolchain, mingw-w64-openssl

---

## Install / Setup

Ubuntu / Debian / WSL:
```bash
sudo apt update
sudo apt install -y build-essential pkg-config libssl-dev
```

Fedora / RHEL:
```bash
sudo dnf install -y openssl-devel gcc-c++ pkgconf
```

MSYS2 / MinGW64 (Windows):
```bash
pacman -S mingw-w64-x86_64-toolchain mingw-w64-x86_64-openssl
```

Generate a self-signed TLS certificate (for testing):
```bash
openssl req -x509 -nodes -newkey rsa:2048 \
  -keyout server.key -out server.crt -days 365 \
  -subj "/CN=localhost"
```
Copy `server.crt` to the client folder so the client can validate the server certificate (or disable validation only for testing).

---

## Build

Linux / WSL:
```bash
g++ -std=c++17 server.cpp -o server -lssl -lcrypto -lpthread
g++ -std=c++17 client.cpp -o client -lssl -lcrypto
```

Windows (MSYS2 / MinGW64):
```bash
g++ -std=c++17 server.cpp -o server.exe -lssl -lcrypto -lws2_32 -lpthread
g++ -std=c++17 client.cpp -o client.exe -lssl -lcrypto -lws2_32
```

Run:
```bash
# Start server
./server

# Start client (in separate terminal)
./client
```

---

## Usage (Client Commands)

After connecting and authenticating, the client supports:

- LIST — List files and directories in the server storage root
- GET <remote_path> — Download file from server to client `downloads/`
- PUT <local_path> [remote_path] — Upload local file to server
- MKDIR <remote_dir> — Create directory on server
- RM <remote_path> — Delete file or directory on server
- EXIT — Close connection

Example session:
```
LIST
GET server_files/example.txt
PUT downloads/newfile.txt server_files/newfile.txt
MKDIR server_files/new_folder
RM server_files/oldfile.txt
EXIT
```

---

## Authentication

Credentials are stored in `users.txt` in the format:
```
username:password:role
```
Example:
```
admin:1234:admin
user:pass:user
```

Modify or extend `users.txt` to add users.

---

## Logging & Auditing

All client actions are logged to `logs/server.log` with timestamps and client identifiers. Inspect this file for activity auditing and debugging.

---

## Security Notes

- The TLS handshake guarantees the confidentiality and integrity of all communication.
- For production deployments, it’s strongly recommended to:
  - Use certificates issued by a trusted Certificate Authority (CA).
  - Secure private keys and enforce strict file permissions.
  - Store user credentials in a secure database (e.g., SQLite) with hashed passwords using algorithms like bcrypt or Argon2.
  - Validate all user input and implement protection against path traversal and other injection-based attacks.

---

## Testing Checklist

- [x] Connect multiple clients
- [x] Login authentication
- [x] Upload / download files
- [x] View server logs
- [x] TLS encrypted channel

---

## Future Enhancements

- GUI client (Qt / Python)
- Resume broken downloads
- SQLite or other DB for users
- Per-file encryption (AES-256)
- JWT authentication
- Cloud deployment (AWS/GCP)

---

## Author

Sujal Mishra — Capstone Project: Network & System Programming

---

## Tech Stack

C++ • Linux • OpenSSL • Socket Programming