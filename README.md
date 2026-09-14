# FOG Deployment Server — IT Portfolio Project

**Author:** Ahmad Faizi
**Program:** Computeroperator, CVO Encora (2025–2026)
**Supervisor:** Paul Vanwelden

A complete, self-built imaging and deployment infrastructure for managing Windows and Linux endpoints at scale, built from bare metal up as a formal portfolio deliverable for the Computeroperator program.

This project documents the full build of a **FOG Project** deployment server running on **Proxmox VE**, including network setup, server hardening, golden image creation for Windows 11 and Ubuntu 24.04, and automated software deployment via custom snap-ins.

---

## What this project covers

- **Network & virtualization foundation** — Ubiquiti EdgeRouter configuration, Proxmox VE setup, and a segmented LAN for the imaging infrastructure
- **Central FOG server** — Ubuntu Server 22.04 LTS install, FOG Project installation, and securing the server with a Let's Encrypt certificate issued via the OVH DNS API (ACME DNS-01 challenge)
- **Automated golden images** — Sysprep'd Windows 11 master image and a cleaned Ubuntu 24.04 desktop master image, both captured and tested through FOG
- **Multicast deployment** — Imaging multiple endpoints simultaneously over the network
- **Software automation** — Custom FOG snap-ins for unattended software installs, including a PowerShell-based Windows Update automation script and a packaged GIMP deployment for Ubuntu

## Tech stack

`Proxmox VE` · `FOG Project` · `Ubuntu Server 22.04 / 24.04` · `Windows 11` · `Ubiquiti EdgeRouter (EdgeOS)` · `Let's Encrypt / Certbot` · `OVH DNS API` · `PowerShell`

## Documentation

The full build is documented page by page — every configuration screen, decision point, and troubleshooting step — in:

📄 **[FOG-Deployment-Server-Project.pdf](docs/FOG-Deployment-Server-Project.pdf)** (189 pages, Dutch)

### A note on the documentation

This was originally written as an internal lab report and included real hostnames, IP addresses, and access credentials for the infrastructure it documents. Before publishing, every screenshot and text reference was reviewed and sanitized — domains, IPs, port-forwarding rules, and a credential screenshot were redacted or replaced with placeholders. The underlying configuration steps, architecture, and reasoning are unchanged.

## A few highlights

**Network & deployment architecture:**

![Network diagram](docs/images/network-diagram.png)

**FOG server dashboard, post-deployment:**

![FOG dashboard](docs/images/fog-dashboard.png)

## Background

This project builds on an earlier FOG Deployment Server lab (Proxmox + FOG + master imaging for Windows 11 and Ubuntu, documented separately as a program deliverable), extending it into a fuller, hardened, internet-facing deployment with HTTPS, automated software provisioning, and a documented troubleshooting process.

---

*Part of an ongoing IT portfolio built during the PC-Technicus program. See also: [Windows Server / Active Directory lab](#) (Project 2, in progress).*
