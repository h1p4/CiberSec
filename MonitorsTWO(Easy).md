# MonitorsTWO — HackTheBox (Easy)

**Tags:** `#docker-escape` `#cacti` `#overlayfs`

## Reconnaissance
- Nmap scan identified two open ports: 22 (SSH) and 80 (HTTP).

## Enumeration
- Port 80 hosted Cacti, a web-based monitoring tool, running a vulnerable version susceptible to authentication bypass and RCE.

## Foothold
- Exploited the Cacti authentication bypass/RCE vulnerability to obtain a reverse shell.
- The hostname indicated the shell was inside a Docker container, requiring escape to the host.
- Found a SQL database containing hashed credentials and used them to authenticate over SSH.
- Upon login, noticed an unread mail notification and reviewed it in `/var/mail`.
- The message described three vulnerabilities affecting the environment; the first two were already patched, but the third — an overlay2 (OverlayFS) Docker vulnerability — remained exploitable.

## Privilege Escalation
- Inspected the container's mounts and set the SUID bit on `bash` inside the container.
- Accessed the directory where the overlay filesystem was mounted on the host.
- From the host, located the container's `bash` binary — now SUID as root inside the container — and executed it directly from the host, inheriting root privileges on the host machine.
- Obtained a root shell and retrieved `root.txt`.

## Flags
- `root.txt` obtained via the OverlayFS/Docker escape.
