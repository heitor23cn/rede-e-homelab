# Blueprint de Rede Residencial e Homelab

Documentação completa da arquitetura, serviços, automações, templates ESPHome e lições aprendidas de um homelab residencial focado em **segurança por segmentação (VLANs)**, **controle local de IoT**, **assistente de voz com IA**, **NVR com aceleração por hardware** e **suíte de mídia automatizada**.

> [!IMPORTANT]
> **Aviso de privacidade e sanitização:** todos os endereços IP, endereços MAC, UUIDs, seriais de hardware, DUIDs, credenciais, SSIDs, domínios, nomes pessoais, caminhos locais e dimensões da residência foram removidos ou substituídos por placeholders (como `<OPNSENSE_IP>`, `<SUBNET_LAN>`, `<SSID_PRINCIPAL>` e `<dominio-local>`) para que este repositório possa ser compartilhado com segurança.

---

## Topologia Geral

```mermaid
flowchart TD
    ISP["ISP Fibra (PPPoE / IPv4 público dinâmico)"] --> ONU["ONU VSOL V2801SG\n(Modo Rota + DMZ + Full-Cone NAT)"]
    ONU -->|"vmbr1 (WAN)"| PVE["Proxmox VE — Mini PC\n(Intel Celeron J4125)"]

    subgraph PVE_BOX["Virtualização no Proxmox VE"]
        PVE --- OPN["VM OPNsense\n(Firewall, VLANs, DHCP, Unbound, WireGuard)"]
        PVE --- CT1["LXC go2rtc\n(Intel VA-API iHD)"]
        PVE --- CT2["LXC AdGuard Home\n(DNS + Bloqueio + Rewrites)"]
        PVE --- CT3["LXC Media + Frigate\n(Docker Compose + MergerFS)"]
    end

    OPN -->|"vmbr0 (Trunk VLAN-aware)"| SW["Switch Gerenciável Keeplink\n(VLANs 10/20/30/40)"]
    SW -->|"Porta Trunk"| AP["AP TP-Link EAP650 Wi-Fi 6\n(3 SSIDs isolados por VLAN)"]
    SW -->|"Porta Access (VLAN 30)"| RPI["Raspberry Pi 4\n(Home Assistant OS)"]

    AP -->|"VLAN 10 — Principal"| CLIENTS["PCs, Celulares, Console,\nTablet Dashboard, Echo Show 5, Smart TV"]
    AP -->|"VLAN 20 — IoT (2.4 GHz)"| IOT["Interruptores/Tomadas Tuya Local,\nESP8266 ESPHome, Câmera IP, Impressora 3D"]
    AP -->|"VLAN 40 — Visitantes"| GUEST["Acesso isolado à Internet\n(DNS via AdGuard)"]
```

---

## Inventário de Hardware e Workloads

| Componente | Plataforma / Recursos | Função Principal |
|---|---|---|
| **ONU Fibra** | VSOL V2801SG (Modo Rota) | Terminação PPPoE, DMZ e Full-Cone NAT para o firewall |
| **Host de Virtualização** | Mini PC Intel Celeron J4125 (4 cores, 7.6 GiB RAM) | Proxmox VE 9.x com `vmbr1` (WAN) e `vmbr0` (Trunk `vlan-aware`) |
| **VM Firewall / Router** | OPNsense 24.7 (2 GB RAM, disco 20 GB) | Roteamento inter-VLAN, firewall, DHCP, Unbound DoT e WireGuard |
| **Switch Core** | Keeplink gerenciável (9 portas) | Distribuição Trunk (`VLANs 20/30/40` Tagged) e Access (`VLAN 30`) |
| **Access Point** | TP-Link EAP650 AX3000 (Wi-Fi 6) | 3 SSIDs dedicados mapeados às VLANs 10, 20 e 40 |
| **Home Assistant** | Raspberry Pi 4 (microSD 32 GB endurance) | HAOS 18.5 / Core 2026.12.x, Tuya Local, ESPHome, Assist e integração NVR |
| **LXC `go2rtc`** | Debian 12 unprivileged (2 vCPU, 512 MB RAM, 4 GB) | Repasse e transcodificação RTSP/WebRTC com Intel VA-API (`iHD`) |
| **LXC `adguard`** | Debian 12 unprivileged (1 vCPU, 384 MB RAM, 4 GB) | AdGuard Home para `VLAN10_LAN`, `VLAN40_GUEST` e peers WireGuard |
| **LXC `media`** | Debian 12 unprivileged (4 vCPU, 3.3 GB RAM, 24 GB) | Docker Compose (Jellyfin, Seerr, `*arr`, qBittorrent, Bazarr, Caddy, Frigate, Mosquitto) |
| **Storage de Mídia / NVR** | 2× HDD USB 1 TB (CMR + SMR) em `MergerFS` | Pool unificado de `1,8 TB` úteis com hardlinks atômicos e retenção NVR |
| **Tablet Dashboard** | Samsung Galaxy Tab S4 | Interface dedicada do Home Assistant com card 3D interativo |
| **Satélite de Voz / Kiosk** | Echo Show 5 (1ª geração, LineageOS 18.1) | Dashboard compartilhado + satélite de voz local via ESPHome |
| **Smart TV** | Samsung Tizen 9.x | Clientes nativos Jellyfin e atalho web dedicado para o Seerr |

---

## Índice da Documentação

1. [Rede, VLANs, Firewall e Acesso Remoto](docs/01-rede-e-seguranca.md) — Topologia, segmentação de VLANs, switch, Wi-Fi EAP650, otimização para console e WireGuard + DuckDNS.
2. [Arquitetura DNS e AdGuard Home](docs/02-dns-e-adguard.md) — Fluxo AdGuard → Unbound → DoT, isolamento sem loop, listas de bloqueio e rewrites locais.
3. [Home Assistant, IoT Local e Planta 3D](docs/03-home-assistant-e-iot.md) — HAOS no Pi 4, Tuya Local, impressora 3D em LAN Mode, ESPHome e card Lovelace em Three.js.
4. [Echo Show 5 Kiosk e Assistente de Voz](docs/04-echo-show-kiosk-e-voz.md) — Desbloqueio do Echo Show 5 (1ª gen), LineageOS Kiosk Satellite e pipeline de voz `Assistente IA`.
5. [Câmeras IP, go2rtc e Frigate NVR](docs/05-cameras-e-nvr.md) — Transcodificação Intel VA-API, configuração XMeye, gravação contínua e detecção OpenVINO via MQTT.
6. [Suíte de Mídia Automatizada e TV](docs/06-suite-de-midia.md) — Pool MergerFS, stack Docker Compose, Custom Formats PT-BR, automações Python e proxy para Smart TV Tizen.
7. [Lições Aprendidas e Roadmap](docs/07-licoes-aprendidas.md) — Armadilhas reais encontradas (pitfalls), soluções adotadas e próximos passos planejados.
8. [Templates ESPHome Sanitizados](templates/esphome/README.md) — Exemplos prontos de firmware para ESP8266EX com controle por relé e botão touch anti-EMI.

---

## Como Adaptar Este Blueprint

1. **Defina seu plano de endereçamento:** substitua os placeholders `<SUBNET_*>` e `<*_IP>` pela sua própria tabela de sub-redes e reservas DHCP estáticas.
2. **Defina seu domínio local:** troque `<dominio-local>` pelo sufixo interno escolhido (evitando `.local`, reservado para mDNS) e `<meu-dominio>.duckdns.org` pelo seu domínio dinâmico.
3. **Copie os templates de segredos:** para ESPHome, use `templates/esphome/secrets.yaml.example` como base para o seu `secrets.yaml` local (já ignorado pelo `.gitignore`).
4. **Checklist antes de publicar um fork:**
   - Confirme que não há arquivos `.env`, `secrets.yaml`, certificados `.p12`/`.key` ou backups pessoais no repositório.
   - Revise qualquer YAML ou script adicionado para remover IPs públicos, chaves de API, tokens e senhas.
   - Valide se não existem URLs privadas ou identificadores de hardware (MAC, serial, UUID) nos arquivos versionados.

---

## Licença

Distribuído sob a licença [MIT](LICENSE).
