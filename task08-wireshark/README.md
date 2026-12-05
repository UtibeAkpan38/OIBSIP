# Task 8: Capture Network Traffic with Wireshark

## 1. Objective

Capture live network traffic using Wireshark, apply filters to isolate specific protocols, analyse packet contents, and document findings with security observations.

## 2. What is Wireshark?

Wireshark is a network protocol analyser. It captures every packet passing through a chosen network interface and displays its full contents, from the outer addressing information down to the raw data inside, letting an analyst see exactly what is being sent and received on a network in real time.

## 3. Lab Environment

| Item | Detail |
|---|---|
| Machine | Ubuntu virtual machine (VirtualBox) |
| Wireshark version | 4.2.2 |
| Capture interface | `any` (all interfaces, including loopback) |
| Target traffic source | DVWA running locally on Apache, plus external DNS/HTTP background traffic |
| Date | 2026-12-03 |

## 4. Installation and Permissions

Wireshark was already installed. I confirmed the version:

```bash
wireshark --version
```

![Wireshark version confirmed](screenshots/01_wireshark_version.png)

By default, only the root user can capture raw network packets, since this requires elevated system access. Running the entire Wireshark application as root is not recommended, since it means a security bug in Wireshark itself would run with full system privileges. The safer approach is to let a dedicated `wireshark` group capture packets through a smaller helper tool, `dumpcap`, while the rest of the application runs as a normal user.

I checked my existing group memberships, and `wireshark` was not among them:

```bash
groups $USER
```

![Groups before the fix](screenshots/02_groups_before.png)

I reconfigured Wireshark to allow non-superuser capture:

```bash
sudo dpkg-reconfigure wireshark-common
```

![Enabling non-superuser capture](screenshots/03_dpkg_reconfigure_yes.png)

Then added my user to the `wireshark` group and logged out and back in for the change to apply:

```bash
sudo usermod -aG wireshark $USER
groups $USER
```

![Groups after the fix](screenshots/04_groups_after.png)

Even after this, capturing still failed. I diagnosed it with:

```bash
dumpcap -D
```

![Diagnosing the permission error](screenshots/05_permission_denied_diagnosis.png)

This showed `dumpcap` lacked the correct file permission to actually run with elevated rights when called by a non-root user in the `wireshark` group. I fixed it by setting the set-group-ID bit:

```bash
sudo chmod 4750 /usr/bin/dumpcap
```

![dumpcap permission fixed](screenshots/06_dumpcap_permission_fixed.png)

After this, `dumpcap -D` listed every available interface without needing `sudo`, confirming Wireshark could now capture packets as a normal user.

## 5. Lab Steps

### 5.1 Select the capture interface

My first attempt used `enp0s8`, my VM's main network interface. However, traffic between my own browser and my own locally hosted DVWA server never left the machine to reach that physical interface, since Linux routes machine-to-itself traffic over the loopback interface instead. I switched to the `any` pseudo-interface, which captures across all interfaces, including loopback, at once.

![Interface list showing "any" selected](screenshots/07_interface_list_any.png)

### 5.2 Capture live traffic

I started the capture and generated traffic for over 2 minutes by browsing DVWA locally (including logging in) and visiting external sites, which produced a mix of HTTP, DNS, ARP, and TCP traffic.

![Live capture in progress](screenshots/08_capture_running.png)

### 5.3 Filter for HTTP traffic

```
http
```

This isolated requests and responses between my browser and DVWA, including the login, index, and logout pages.

![HTTP filter showing DVWA traffic](screenshots/09_http_filter_dvwa.png)

### 5.4 Identify unencrypted data

I narrowed the filter to the login request specifically:

```
http.request.method == "POST"
```

Opening the POST request to `/dvwa/login.php` and expanding **HTML Form URL Encoded** revealed my login credentials in completely plain, readable text:

- `username = "admin"`
- `password = "password"`
- `user_token = "33f23c6b4b193c8988ca00b8305acfcb"`

![Login credentials visible in plain text](screenshots/10_login_credentials_plaintext.png)

Anyone capturing this traffic on the same network, even without any special tools beyond Wireshark itself, could read this username and password directly.

### 5.5 Filter for DNS traffic

```
dns
```

This isolated the DNS queries and responses generated as my browser resolved domain names like `example.org` into IP addresses before connecting to them.

![DNS filter showing query and response](screenshots/11_dns_filter.png)

### 5.6 Filter for TCP traffic and the 3-way handshake

```
tcp
```

Among the TCP packets, I located a complete connection handshake:

1. **SYN** — the client (port 58460) sends a SYN packet to the server (port 3306) to request a new connection.
2. **SYN, ACK** — the server responds with its own SYN flag and acknowledges the client's SYN.
3. **ACK** — the client acknowledges the server's SYN, completing the handshake. Only after this does actual data (the MySQL login request, in this case) begin flowing.

![TCP filter showing the SYN, SYN-ACK, ACK handshake](screenshots/12_tcp_handshake.png)

## 6. Why Unencrypted HTTP Traffic is Dangerous

As shown directly in Section 5.4, plain HTTP sends data, including usernames, passwords, and session tokens, as readable text with no protection at all. Anyone with access to the same network segment, whether through a shared Wi-Fi network, a compromised router, or a position anywhere along the traffic's path, can capture this traffic with a tool as freely available as Wireshark and read it instantly. No special skill or expensive tool is required, only the ability to capture packets on the network.

HTTPS prevents this by wrapping the same HTTP data inside an encrypted TLS/SSL tunnel before it ever leaves the browser. Even if an attacker captures the exact same packets, the content is scrambled into unreadable ciphertext. Only the browser and the legitimate server, who exchanged encryption keys when the connection began, can decrypt and read the actual content. This is why every login form, payment page, or form handling sensitive data should run over HTTPS, never plain HTTP.

## 7. Glossary

- **Packet**: A single unit of data sent across a network, containing both the actual content and addressing information describing where it came from and where it's going.
- **Protocol**: An agreed set of rules that defines how data is formatted and exchanged between devices, such as HTTP for web pages or DNS for domain name lookups.
- **Port**: A numbered endpoint on a device that identifies which specific service or application a piece of network traffic is intended for, such as port 80 for HTTP or port 3306 for MySQL.
- **Payload**: The actual content being carried inside a packet, as opposed to the surrounding headers and addressing information.
- **Handshake**: The initial exchange of messages that establishes a connection between two devices before any real data is sent, such as the TCP 3-way handshake (SYN, SYN-ACK, ACK).

## 8. Ethical Use

This capture was performed only on my own local network and my own virtual machine, which I own and control. Capturing traffic on a network you do not own or do not have explicit permission to monitor, such as public Wi-Fi or a university network, is both unethical and illegal in most jurisdictions.

## 9. Demo Video

[Watch the Task 8 demo video](https://drive.google.com/file/d/1Ht70wmJ49idK-obNlL3TJcu7KMZcUFXX/view?usp=drivesdk)

## 10. Files in this Folder

| File | Description |
|---|---|
| [README.md](README.md) | This documentation |
| [evidence/wireshark_capture.pcap](evidence/wireshark_capture.pcap) | Full packet capture file |
| [screenshots/](screenshots/) | Screenshots of each step |

## 11. References

1. Wireshark User Guide: https://wireshark.org/docs/wsug_html_chunked/
2. Wireshark documentation: https://wireshark.org/docs

## 12. Conclusion

I captured live network traffic, including HTTP, DNS, and TCP, from my own machine and local web server. Filtering the capture revealed login credentials sent in plain text over HTTP, directly demonstrating why unencrypted protocols are a serious security risk, and I identified a complete TCP 3-way handshake underlying one of the captured connections. HTTPS solves the plaintext exposure problem by encrypting the same data before it ever reaches the network.
