# Centralized-log-forwarding-using-rsyslog

**Objective:** Configured centralized log collection between two Kali Linux systems over a local network using `rsyslog` and UDP port `514`, then verified end-to-end delivery from client to centralized host.


## Lab Environment & Architecture

* **Centralized Log Host (Server):** Kali Linux configured to listen on UDP port `514` and store incoming syslog events in `/var/log/syslog`.
* **Log Client (Sender):** Kali Linux configured to forward all local logs (`*.*`) to the centralized host over UDP.
* **Transport Protocol:** Syslog over UDP (`514`).



## Implementation Summary

### 1. Centralized Log Host Configuration

* Opened `/etc/rsyslog.conf` (`sudo nano /etc/rsyslog.conf`) and enabled UDP reception on port `514` by uncommenting the `imudp` module and input directives:
```text
module(load="imudp")
input(type="imudp" port="514")

```


* Restarted the `rsyslog` service (`sudo systemctl restart rsyslog`).
* Verified that the daemon bound to port `514` using `netstat`:
```bash
sudo netstat -tunlpy | grep rsyslog

```



### 2. Log Client Configuration

* Opened `/etc/rsyslog.conf` (`sudo nano /etc/rsyslog.conf`) on the client system.
* Added a forwarding rule at the end of the file pointing to the centralized host's IP address on UDP port `514`:
```text
*.* @<HOST_IP>:514

```


* Restarted `rsyslog` (`sudo systemctl restart rsyslog`) to apply the forwarding rule.

---

## Verification & Results

1. **Generated a test log event on the client:**
```bash
logger "prajwal is trying to log forward"

```


2. **Verified local logging on the client:** Checked `/var/log/syslog` on the client machine and confirmed the test entry was written locally.
3. **Verified centralized reception on the host:** Inspected `/var/log/syslog` on the centralized host using `tail /var/log/syslog` and confirmed the identical `"prajwal is trying to log forward"` log entry was received from the client.

---

## Key Outcomes

* Successfully established real-time log forwarding from a Kali Linux endpoint to a centralized Kali Linux log server using `rsyslog`.
* Validated socket binding (`netstat`) and end-to-end syslog ingestion (`logger` + `/var/log/syslog`).
* **Security Observation:** UDP forwarding (`@`) transmits logs in cleartext without delivery guarantees; in production environments, switching to TCP (`@@`) with TLS encryption (`gtls`) is recommended to ensure reliability and confidentiality.
