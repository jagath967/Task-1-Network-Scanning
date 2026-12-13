# Security Analysis – Local Network Port Scan

## 1. Overview

This document analyses the services discovered during the local network Nmap scan.

The purpose is to understand which services are reachable, their potential security implications, and possible security improvements.

All device IP addresses and network identifiers have been redacted.

## 2. Open Port Analysis

| Device | Open Ports | Service | Potential Security Risk | Recommendation |
|---|---|---|---|---|
| Device-1 | 53 | DNS | DNS service reachable on the LAN | Confirm it is the intended router DNS service |
| Device-1 | 80 | HTTP | Web traffic is not encrypted | Prefer HTTPS for administration |
| Device-1 | 443 | HTTPS | Administrative interface may be reachable | Use strong credentials and keep firmware updated |
| Device-1 | 7443, 8080, 8443 | Web/Application services | Additional web interfaces may be exposed | Identify applications and restrict access |
| Device-3 | 135 | MSRPC | Windows RPC reachable on LAN | Apply Windows Firewall rules |
| Device-3 | 139 | NetBIOS | Legacy file-sharing service reachable | Disable NetBIOS if unnecessary |
| Device-3 | 445 | SMB | File-sharing exposure | Restrict access to trusted networks |
| Device-3 | 3306 | MySQL | Database listener reachable | Identify the owning process and restrict access |
| Device-4 | 80 | HTTP | Web interface may be unencrypted | Identify device and use secure administration |
| Device-4 | 554 | RTSP | Media-streaming service reachable | Verify authentication and access restrictions |
| Device-5 | 2869, 8008, 8009, 8443, 9080 | Various services | Additional device/application services exposed | Identify services and restrict unnecessary access |

## 3. Additional Observations

The earlier Zenmap scan showed ports 5800 and 5900 on Device-3.

These ports are commonly associated with VNC remote desktop services.

Remote desktop services should be restricted to trusted devices and protected with strong authentication.

These ports were not listed as open in the later terminal scan.

## 4. Potential Security Improvements

1. Disable unnecessary services.
2. Restrict administrative interfaces to trusted devices.
3. Apply appropriate Windows Firewall rules.
4. Use secure protocols wherever possible.
5. Review SMB and NetBIOS exposure.
6. Check database listener configurations.
7. Keep device firmware and software updated.
8. Investigate unknown devices and services before making configuration changes.

## 5. Limitations

- Service names are based on Nmap's initial port identification.
- Exact software versions were not confirmed.
- Device identities are tentative.
- UDP services were not assessed.
- No vulnerability exploitation or penetration testing was performed.
- The earlier and later scan results are reported separately.

## 6. Conclusion

The network scan identified several reachable services across multiple devices.

The findings demonstrate why network reconnaissance and service exposure analysis are important for identifying potential security risks.

Further investigation is required to confirm device identities, determine the purpose of exposed services, and evaluate their configurations.