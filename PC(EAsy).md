# PC — HackTheBox (Easy)

**Tags:** `#grpc` `#sqli` `#port-forwarding` `#pyload`

## Reconnaissance
- Nmap scan identified two open ports: 22 (SSH) and 50051.

## Enumeration
- Port 50051 corresponded to a gRPC service; used `grpcurl` to describe and enumerate the available services.
- Registered and logged into the application, finding a `getInfo` service requiring an `id` and a `token`.
- Retrieved the `id` from the login response and found the `token` by re-running the login with verbose output (`-vv`).
- The `getInfo` service returned only a placeholder message ("Will update soon").

## Foothold
- Tested every field that touched the database for SQL injection and found the `id` field vulnerable.
- Exploited it as a blind SQL injection (though the responses were informative enough to work non-blind in practice), extracting table names, columns, and ultimately user credentials.
- Used the recovered credentials to authenticate over SSH.

## Privilege Escalation
- Ran `ss -tln` and found two additional ports listening only on the loopback interface, one of which belonged to a process running as root.
- Forwarded both ports to the local machine via SSH local port forwarding:
  ```bash
  ssh -f -N -L 8000:127.0.0.1:8000 -L 9666:127.0.0.1:9666 sau@10.10.11.214
  ```
- Accessed the HTTP server on the forwarded port 8000, identified as pyLoad.
- Checked the pyLoad version over SSH and found a matching public CVE.
- Exploited the CVE, obtaining a root shell.

## Flags
- Root shell obtained via the pyLoad CVE.
