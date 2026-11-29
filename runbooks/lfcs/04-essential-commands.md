# Essential Commands (20%)
Scope: git, pipes/redirection/text processing, archives (tar/rsync), service/performance troubleshooting, disk space diagnostics, SSL/TLS certificates.
## Archiving & Compression (`tar`)
- Create: `tar -czf out.tar.gz` (gzip), `-cjf out.tar.bz2` (bzip2), `-cJf out.tar.xz` (xz).
- Clean relative paths: pass `-C /parent/dir target_folder` so absolute parent paths are omitted.
- Inspect without extracting: `tar -tf archive.tar.gz`.
- Extract to specific destination: `tar -xf archive.tar.xz -C /dest/dir` (GNU `tar` auto-detects compression on `-x`/`-t`).
- Extract single member: `tar -xf archive.tar.gz -C /dest/dir path/inside/archive`.
- Reference: `man 1 tar`.

