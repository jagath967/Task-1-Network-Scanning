# Task 1 — Scan Your Local Network for Open Ports

## Objective
Discover devices and open ports on a local network using Nmap, understand the services associated with those ports, and consider potential network exposure.

## Tools
- Nmap 7.993
- Windows Command Prompt
- Wireshark (optional; not included in the scan evidence)

## Target Network
Private local network (IP range redacted for privacy).

## Methodology
A TCP SYN scan was performed across the local `/24` network. Nmap used ARP host discovery on the local Wi-Fi segment and scanned its default 1,000 TCP ports on discovered hosts.

The terminal scan transcript from 15:37 reported 256 IP addresses scanned and 5 hosts up. A separate Zenmap screenshot from an earlier scan (14:32) reported 6 hosts up. These are different scan runs, so their results are documented separately.

## Results

| Host | Open TCP Ports | Notes |
|---|---|---|
| Device-1 | 53, 80, 443, 7443, 8080, 8443 | Router/gateway is a working hypothesis |
| Device-2 | None confirmed; 7/tcp filtered | Device identity unknown |
| Device-3 | 135, 139, 445, 3306; additionally 5800, 5900 in earlier scan | User's laptop |
| Device-4 | 80, 554 | RTSP may indicate a camera/media device; not confirmed |
| Device-5 | 2869, 8008, 8009, 8443, 9080 | Device identity unknown |

See `scan_results.txt` for the terminal scan summary and separately labelled Zenmap screenshot findings.

## Service Overview and Potential Exposure

- **53/tcp (DNS):** DNS service. Restrict access to intended network clients.
- **80/tcp (HTTP):** Unencrypted web service. Avoid exposing sensitive administration pages.
- **443/tcp (HTTPS):** Encrypted web service, assuming correctly configured TLS.
- **135/tcp (MSRPC):** Windows RPC endpoint mapper. Limit access through the host firewall.
- **139/tcp (NetBIOS-SSN):** Legacy Windows networking service. Disable or restrict if unnecessary.
- **445/tcp (SMB):** Windows file-sharing service. Restrict to trusted devices.
- **3306/tcp (MySQL):** Database service. Restrict access to trusted clients.
- **554/tcp (RTSP):** Real-Time Streaming Protocol, often used for media streams.
- **7443, 8080, 8443, 8008, 8009, 9080, 2869:** Alternate or application-specific service ports. Exact purposes cannot be established from port numbers alone.

These are potential exposure considerations, not confirmed vulnerabilities.

## Limitations
- Service product/version details were not confirmed for every open port.
- Device identities are not confirmed solely by MAC vendor or port number.
- UDP service exposure was not assessed.
- No vulnerability testing or exploitation was performed.
- Wireshark analysis was optional and is not represented as completed.

## Conclusion
The Nmap scan discovered five active hosts and reported open TCP ports on four of them. The results provide an initial view of local network service exposure. Unnecessary services should be disabled or restricted after verifying their purpose.

## Evidence
- `scan_results.txt` — redacted Nmap scan summary.
- `screenshots/` — redacted Zenmap screenshot evidence.

## Reproduction

Run only on a network you own or are authorized to assess:

```cmd
nmap -sS <AUTHORIZED_LOCAL_NETWORK_RANGE>
```

To save a fresh scan:

```cmd
nmap -sS <AUTHORIZED_LOCAL_NETWORK_RANGE> -oN scan_results.txt
```

*IP addresses, MAC addresses, and network identifiers have been redacted for privacy.*