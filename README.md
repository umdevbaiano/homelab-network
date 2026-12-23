# Homelab Network · Multi-WAN + VLANs on MikroTik RouterOS v7

<p align="center">
  <img src="https://img.shields.io/badge/MikroTik-RouterOS_v7-293239?style=for-the-badge&logo=mikrotik&logoColor=white" />
  <img src="https://img.shields.io/badge/Load_Balancing-PCC_4--way-0E83CD?style=for-the-badge" />
  <img src="https://img.shields.io/badge/VLANs-4-6E40C9?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
</p>

One RouterOS script you import into a MikroTik router to make it the core of a segmented home lab. It balances traffic across four WAN links with PCC, checks each gateway with ping and splits the network into four isolated VLANs.

I built and tested it as a virtual lab prototype on RouterOS v7.13.3. All WAN gateways point to a lab gateway (`192.168.122.1`), so change them before you use it on real links.

---

## Why

A home lab that runs AI workloads, IoT devices and the family network on one flat LAN is slow and unsafe. One link carries everything, and any device can reach any other. This config fixes both on a single router. Every internet link is used at the same time instead of sitting idle as a backup. Lab, management, IoT and family traffic live in separate broadcast domains. And the family network can't reach the AI cluster.

## How it works

Load balancing uses PCC (Per Connection Classifier). Connections are classified with `per-connection-classifier=both-addresses-and-ports:4/0..4/3`, marked per WAN and routed through four dedicated routing tables (`to_WAN1` to `to_WAN4`). Each connection sticks to one link, so sessions don't break.

The WAN links are `ether1` to `ether4`. They get their addresses from a DHCP client and are labelled for four providers: JT, HE, Oi and Starlink. Every default route uses `check-gateway=ping`, and a default route in the main table works as a fallback.

The VLANs run router-on-a-stick on `ether5`:

| VLAN | Name | Subnet | DHCP |
|---|---|---|---|
| 10 | IA (AI cluster) | 10.10.10.0/24 | yes |
| 20 | MGMT | 10.20.20.0/24 | static |
| 30 | IOT | 10.30.30.0/24 | static |
| 40 | FAM (family) | 192.168.100.0/24 | yes |

A drop rule in the forward chain blocks traffic from Family to the AI cluster. NAT is one masquerade rule per WAN interface.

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

Upload `main_config.rsc` to the router (Winbox → Files, or `scp`) and run this in the RouterOS terminal:

```routeros
/import file-name=main_config.rsc
```

> Import it on a lab router or on a fresh configuration. Before using real links, replace `192.168.122.1` in `/ip route` with each provider's gateway.

## Screenshots

Not added yet. The plan is to show:

- Winbox → IP → Firewall → Mangle with the PCC rules
- traffic split across the four WAN interfaces
- the lab topology (GNS3, EVE-NG or CHR)

## Tech stack

MikroTik RouterOS v7 · PCC (Per Connection Classifier) · policy routing · 802.1Q VLANs · DHCP · NAT · firewall filter

## Roadmap

- DHCP servers for MGMT and IoT, and stricter inter-VLAN rules (IoT isolation, MGMT-only access to the router).
- Per-link recursive health checks to real public targets.

## License

[MIT](LICENSE) © Samuel Miranda

---

## Resumo em português

É um script único de MikroTik RouterOS v7 para o núcleo de rede de um home lab. Ele faz balanceamento de carga PCC em 4 links (JT, HE, Oi e Starlink), verifica cada gateway por ping, separa a rede em 4 VLANs isoladas (IA, Gerência, IoT e Família) e impede que a rede da Família chegue ao cluster de IA. Fiz e testei em laboratório virtual; para links reais, troque o gateway `192.168.122.1` pelo de cada provedor. Para instalar, rode `/import file-name=main_config.rsc`.