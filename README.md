# Homelab Network · Multi-WAN + VLANs on MikroTik RouterOS v7

<p align="center">
  <img src="https://img.shields.io/badge/MikroTik-RouterOS_v7-293239?style=for-the-badge&logo=mikrotik&logoColor=white" />
  <img src="https://img.shields.io/badge/Load_Balancing-PCC_4--way-0E83CD?style=for-the-badge" />
  <img src="https://img.shields.io/badge/VLANs-4-6E40C9?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
</p>

**A single, importable RouterOS script that turns one MikroTik router into the core of a segmented, multi-link home lab: 4-way PCC load balancing across four WAN links, gateway health checks and four isolated VLANs.**

Built and tested as a **virtual lab prototype** on RouterOS v7.13.3 (all WAN gateways point to a lab gateway, `192.168.122.1`). Adapt the WAN gateways before using it on real links.

---

## The problem it solves

A home lab that runs AI workloads, IoT devices and the family network on the same flat LAN is slow and unsafe: one link carries everything, and any device can reach any other. This config shows how to fix both on a single router:

- **Use every internet link at once** instead of keeping backups idle.
- **Keep lab, management, IoT and family traffic in separate broadcast domains.**
- **Stop the family network from reaching the AI cluster.**

## Highlights

- **4-way PCC load balancing:** connections are classified with `per-connection-classifier=both-addresses-and-ports:4/0..4/3`, marked per WAN and routed through four dedicated routing tables (`to_WAN1`..`to_WAN4`). Each connection sticks to one link, so sessions do not break.
- **Four WAN links:** `ether1`..`ether4` get their addresses by DHCP client and are labelled for four providers (JT, HE, Oi, Starlink).
- **Gateway health checks:** every default route uses `check-gateway=ping`, plus a main-table default route as fallback.
- **Router-on-a-stick VLANs on `ether5`:**

  | VLAN | Name | Subnet | DHCP |
  |---|---|---|---|
  | 10 | IA (AI cluster) | 10.10.10.0/24 | yes |
  | 20 | MGMT | 10.20.20.0/24 | static |
  | 30 | IOT | 10.30.30.0/24 | static |
  | 40 | FAM (family) | 192.168.100.0/24 | yes |

- **L3 isolation:** a forward-chain drop rule blocks Family → AI cluster traffic.
- **Per-WAN NAT:** one masquerade rule per WAN interface.

## Architecture

```mermaid
flowchart TB
    subgraph WAN["Internet links"]
        W1[WAN1 · JT · ether1]
        W2[WAN2 · HE · ether2]
        W3[WAN3 · Oi · ether3]
        W4[WAN4 · Starlink · ether4]
    end
    R{{MikroTik RouterOS v7<br/>PCC 4-way · check-gateway=ping · NAT per WAN}}
    W1 --- R
    W2 --- R
    W3 --- R
    W4 --- R
    R ---|trunk ether5| SW[Switch]
    SW --- V10[VLAN 10 · AI cluster<br/>10.10.10.0/24]
    SW --- V20[VLAN 20 · MGMT<br/>10.20.20.0/24]
    SW --- V30[VLAN 30 · IoT<br/>10.30.30.0/24]
    SW --- V40[VLAN 40 · Family<br/>192.168.100.0/24]
    V40 -. blocked by firewall .-x V10
```

## Run it in one command

Upload `main_config.rsc` to the router (Winbox → Files, or `scp`) and run in the RouterOS terminal:

```routeros
/import file-name=main_config.rsc
```

> ⚠️ Import it on a lab router or a fresh configuration. Before using real links, replace `192.168.122.1` in `/ip route` with each provider's gateway.

## Screenshots

> 📌 **Screenshot placeholder:** Winbox → IP → Firewall → Mangle with the PCC rules.
>
> 📌 **Screenshot placeholder:** traffic split across the four WAN interfaces.
>
> 📌 **Diagram placeholder:** lab topology (GNS3 / EVE-NG / CHR).

## Tech stack

MikroTik RouterOS v7 · PCC (Per Connection Classifier) · policy routing · 802.1Q VLANs · DHCP · NAT · firewall filter

## Roadmap

- DHCP servers for MGMT and IoT, and stricter inter-VLAN rules (IoT isolation, MGMT-only access to the router).
- Per-link recursive health checks to real public targets.

## License

[MIT](LICENSE) © Samuel Miranda

---

## 🇧🇷 Resumo em português

Script único de **MikroTik RouterOS v7** para o núcleo de rede de um home lab: balanceamento de carga **PCC em 4 links** (JT, HE, Oi e Starlink), verificação de gateway por ping, **4 VLANs** isoladas (IA, Gerência, IoT e Família) e bloqueio da rede da Família ao cluster de IA. Foi feito e testado em laboratório virtual; para links reais, troque o gateway `192.168.122.1` pelo de cada provedor. Instale com `/import file-name=main_config.rsc`.