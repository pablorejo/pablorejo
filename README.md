<h1 align="center">Pablo Pío Rejo Iglesias</h1>

<p align="center">
  <b>Telecommunications Engineer</b> · Quantum-safe networking &amp; security<br>
  Researcher at <a href="https://iclab.uvigo.gal/">IClab</a> — <a href="https://atlanttic.uvigo.es/">AtlanTTic</a>, University of Vigo
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/pablorejo"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:pablopiorejoiglesias@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"></a>
  <a href="https://iclab.uvigo.gal/"><img alt="IClab" src="https://img.shields.io/badge/IClab-0F4C81?style=for-the-badge&logo=googlescholar&logoColor=white"></a>
</p>

---

## About

I design and build key-distribution infrastructure for quantum networks. My main line of work is [**DKMS**](https://github.com/pablorejo/dkms), a distributed key management system that delivers keys to applications over QKD and post-quantum (PQC) links, with onion routing for path privacy.

- **Standards-driven**: ETSI GS QKD 004 / 014 / 020 interfaces, mutually authenticated TLS between key managers, quantum-safe IPsec through strongSwan plugins.
- **Systems work**: Rust services with gRPC control planes, binary wire protocols, containerised multi-node deployments, and test harnesses that scale to 100-node meshes.
- **Background** in mobile core networks (Open5GS and UERANSIM on AWS) and in applied machine learning.
- Based in Vigo, Spain.

---

## Featured project

### [DKMS — Distributed Key Management System](https://github.com/pablorejo/dkms)

Rust · Apache-2.0

A DKMS for QKD and PQC key distribution. Each institution runs one node made of independently deployable modules; the network topology is discovered from what the nodes announce rather than configured centrally, and every plane between modules is authenticated and, where it carries key material, sealed end to end.

| Module | Role |
| --- | --- |
| `qkc` | Per-link key transport: QKD via ETSI 014 KMEs or PQC ML-KEM, per-frame authentication, multipath forwarding, in-situ QKD rate estimation. |
| `orr` | Onion routing relay for key material, with optional path privacy on top of the end-to-end seal. |
| `sdn` | Network controller: inferred topology, routing tables, proportional-fair rate allocation. |
| `dkms` | Key management service facing the applications: ETSI GS QKD 014/020 endpoints, RAM-only key buffers. |
| `quditto` | Simulated QKD link (ETSI 014 KME with a configurable rate model) for tests and demos. |

Hybrid X25519 + ML-KEM TLS and ML-DSA certificates throughout, one container image per module, and demos on both simulated links and real ID Quantique KMEs.

---

## Other work

| Project | Description |
| --- | --- |
| [**proxy-etsi004-etsi014**](https://github.com/pablorejo/proxy-etsi004-etsi014) | ETSI GS QKD 004 proxy over TCP. Serves ETSI 004 and binary HQS clients and fetches key material from an ETSI 014 KME over mTLS. |
| [**qkd-plugins-strongswan**](https://github.com/pablorejo/qkd-plugins-strongswan) | strongSwan plugins that use quantum key distribution for IKE key establishment. |
| [**squidasm**](https://github.com/pablorejo/squidasm) | Fork of SquidASM adding an E91 entanglement-based QKD protocol implementation. |
| [**OPEN5gsAndUerasimAWS**](https://github.com/pablorejo/OPEN5gsAndUerasimAWS) | Deployment of an Open5GS core with UERANSIM on AWS. |
| [**value-investing**](https://github.com/pablorejo/value-investing) · [docs](https://pablorejo.github.io/value-investing/en/) | Financial analysis platform applying machine learning and big data to value investing. |

---

## Tech stack

<table>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <img alt="Rust" src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white">
      <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
      <img alt="C" src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black">
      <img alt="Java" src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white">
      <img alt="Bash" src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white">
    </td>
  </tr>
  <tr>
    <td><b>Networking &amp; security</b></td>
    <td>
      <img alt="QKD" src="https://img.shields.io/badge/QKD-6E4AFF?style=flat-square">
      <img alt="PQC" src="https://img.shields.io/badge/PQC%20%28ML--KEM%20%2F%20ML--DSA%29-1F2937?style=flat-square">
      <img alt="gRPC" src="https://img.shields.io/badge/gRPC-244C5A?style=flat-square">
      <img alt="strongSwan" src="https://img.shields.io/badge/strongSwan%20%2F%20IPsec-E00000?style=flat-square">
      <img alt="Open5GS" src="https://img.shields.io/badge/Open5GS-00A5A5?style=flat-square">
      <img alt="Cisco" src="https://img.shields.io/badge/Cisco-1BA0D7?style=flat-square&logo=cisco&logoColor=white">
    </td>
  </tr>
  <tr>
    <td><b>Infra &amp; tooling</b></td>
    <td>
      <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
      <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
      <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">
      <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square">
    </td>
  </tr>
  <tr>
    <td><b>Data &amp; ML</b></td>
    <td>
      <img alt="pandas" src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white">
      <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
      <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white">
      <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white">
    </td>
  </tr>
</table>

---

<p align="center">
  Open to collaboration on quantum-safe networking, key management and QKD integration.
</p>
