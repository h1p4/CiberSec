# LAME — HackTheBox (Easy)

**Tags:** `#samba` `#vsftpd`

## Reconnaissance
- Nmap scan identified open ports:
  - 21: FTP (vsftpd)
  - 22: SSH
  - 139: Samba

## Enumeration
- Identified a known vulnerability affecting the vsftpd version in use.

## Foothold
- Attempted to exploit the vsftpd vulnerability, without success.
- Investigated the Samba service (version 3.2.20) and found a compatible public exploit.
- Exploited the Samba vulnerability, obtaining root access to the system directly.

## Flags
- `user.txt` and `root.txt` retrieved after gaining root access.
