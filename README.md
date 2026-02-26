# java-dpi-packet-analyzer
A Java-based Deep Packet Inspection (DPI) engine that captures, analyzes, and filters network traffic using Pcap4J. Supports HTTP host extraction, TLS SNI parsing, rule-based filtering, and multithreaded processing.



# Java DPI Packet Analyzer

## 🚀 Overview
This project is a Java-based Deep Packet Inspection (DPI) system that captures and analyzes network packets using Pcap4J.

It inspects packet headers and payload data to identify:
- Source & Destination IP
- TCP/UDP Ports
- HTTP Host
- TLS SNI (Server Name Indication)
- Application-level traffic

---

## 🎯 Features (Planned)

- [ ] PCAP file reader
- [ ] Live packet capture
- [ ] HTTP host extraction
- [ ] TLS SNI parsing
- [ ] Flow tracking
- [ ] Rule-based filtering
- [ ] Multithreaded packet processing
- [ ] Traffic statistics dashboard

---

## 🛠 Tech Stack

- Java 17+
- Pcap4J
- ExecutorService (Multithreading)
- Maven

---

## 📂 Project Structure

```
src/main/java/com/dpi/
 ├── capture/
 ├── parser/
 ├── engine/
 ├── model/
 └── stats/
```

---

## 📌 Status

Project initialized. Development starting soon.

---

## 👨‍💻 Author

Chinmaya Bhusan
