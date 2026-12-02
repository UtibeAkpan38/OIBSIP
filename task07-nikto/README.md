# Task 7: Vulnerability Scanning with Nikto

## 1. Objective

Use Nikto to perform an automated vulnerability scan on a web server, analyse the results, and document identified security issues with recommended remediation steps.

## 2. What is Nikto?

Nikto is an open-source web server scanner that checks a target against a large database of known issues: outdated software versions, dangerous files, missing security headers, misconfigurations, and other common web server weaknesses. It automates a process that would otherwise take a long time to check manually, by sending thousands of requests and comparing the responses against its signature database.

### Nikto's limitations

Nikto is a noisy scanner. It sends a very large number of requests in a short time, which makes it easy to detect by any intrusion detection system or web application firewall, and it flags anything that could possibly be an issue, including low-risk or purely informational findings. Every result needs a human to judge its real severity and relevance; Nikto does not distinguish a critical misconfiguration from a harmless default setting on its own.

### Nikto vs. Nmap

Nmap and Nikto work at different layers. Nmap scans a network to find which hosts are up, which ports are open, and which services listen on them. Nikto takes over from there: once a web server is found open on a port, Nikto examines that specific web application in depth, checking its files, headers, and configuration for known weaknesses. Nmap answers "what is running," and Nikto answers "is what's running configured safely."

## 3. Lab Environment

| Item | Detail |
|---|---|
| Scanning machine | Ubuntu virtual machine (VirtualBox) |
| Target | DVWA on Apache, same Ubuntu VM, IP 192.168.1.103 |
| Nikto version | 2.1.5 |
| Date | 2026-12-02 |

I reused my DVWA installation from Task 3 as the scan target, since it already runs a live Apache web server.

## 4. Installation

Nikto was already installed on this machine. I confirmed the version with:

```bash
nikto -Version
```

This printed version 2.1.5, along with its full list of plugins and signature databases.

## 5. Lab Steps

### 5.1 Confirm the target is running

Since the target is a web application hosted on this same machine, I confirmed Apache and MariaDB were both active before scanning:

```bash
sudo systemctl status apache2 mariadb --no-pager
```

![Image showing Apache running and active after a system restart](screenshots/01_apache_status.png)
![Image showing MariaDB running and active after a system restart](screenshots/01b_mariadb_status.png)

### 5.2 Basic scan

```bash
nikto -h 192.168.1.103
```

The scan checked 6,544 items in 17 seconds and reported 5 findings.

![Image showing the basic Nikto scan output with all 5 findings listed](screenshots/02_basic_scan_results.png)

### 5.3 Save results to file

```bash
nikto -h 192.168.1.103 -o nikto_scan_results.txt
```

`-o` writes the same output to a file. I displayed the saved file to confirm it captured everything:

```bash
cat nikto_scan_results.txt
```

![Image showing the saved results file opened with cat, confirming all findings were written correctly](screenshots/03_cat_results_file.png)

### 5.4 SSL scan

```bash
nikto -h 192.168.1.103 -ssl
```

`-ssl` forces Nikto to connect over SSL/TLS instead of plain HTTP. The result was "No web server found on 192.168.1.103:443," because this Apache instance only serves traffic on port 80 and has no HTTPS configured. SSL is the encryption layer HTTPS relies on, so with nothing listening on port 443, there was nothing for Nikto to scan there. This is a valid and expected result, not an error.

![Image showing the SSL scan returning no web server found on port 443](screenshots/04_ssl_scan_no_server.png)

## 6. Findings

| Finding | What It Is | Why It's a Risk | Severity | Fix |
|---|---|---|---|---|
| Server leaks inodes via ETags | Apache's ETag header exposes internal file metadata (inode, size, timestamp) | Minor information disclosure that helps an attacker fingerprint the server | Low | Disable ETags or configure Apache to exclude inode data from them |
| X-Frame-Options header missing | No header preventing the page from being loaded in another site's frame | Enables clickjacking, where an attacker overlays hidden elements to trick users into clicking unintended actions | Medium | Add `Header always set X-Frame-Options "SAMEORIGIN"` to the Apache config |
| Allowed HTTP Methods: POST, OPTIONS, HEAD, GET | The server accepts these standard HTTP methods | Informational; standard methods, but worth confirming none expose more than intended | Informational | Disable any method the application does not require (e.g. PUT, DELETE) |
| /server-status exposed | Apache's built-in status page is publicly reachable | Reveals live server internals: active requests, client IPs, internal paths, useful intelligence for an attacker | High | Restrict access to localhost only, or disable the `mod_status` module |
| /login.html found | Nikto identified DVWA's login page | Confirms a login form exists, which becomes a direct target for brute-force or injection attacks | Informational | No fix needed on its own; ensure the login form itself is hardened (rate limiting, strong passwords) |

## 7. Security Analysis

The most significant finding is the exposed `/server-status` page, since it hands an attacker a live view of server activity with no authentication required. The missing `X-Frame-Options` header is a smaller but still real gap, since it leaves users exposed to clickjacking. The remaining findings are lower risk individually, but together they show a server running with mostly default settings, which is itself a pattern worth correcting before deployment.

## 8. Ethical Use

This scan was run only against a web server on my own local machine, which I own and control. Nikto sends a large volume of requests and should never be pointed at a system without explicit permission, since it can be mistaken for an attack by the target's own defenses.

## 9. Demo Video

[Watch the Task 7 demo video](https://drive.google.com/file/d/14q-19fuVWKqqcdbSuO-4INvWybwTJxXJ/view?usp=drivesdk)

## 10. Files in this Folder

| File | Description |
|---|---|
| [README.md](README.md) | This documentation |
| [evidence/nikto_scan_results.txt](evidence/nikto_scan_results.txt) | Raw Nikto scan output |
| [screenshots/](screenshots/) | Screenshots of each step |

## 11. References

1. Nikto GitHub repository: https://github.com/sullo/nikto
2. OWASP Top 10: https://owasp.org

## 12. Conclusion

Nikto scanned a live Apache web server and found 5 issues ranging from low-risk information leaks to a high-risk exposed status page. Unlike Nmap, which maps what is open on a network, Nikto examines what is actually running on a web server in depth. Every finding Nikto reports still needs human judgment to separate real risk from noise, which is why it is described as a noisy scanner.
