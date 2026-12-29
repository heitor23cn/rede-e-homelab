# 02 — Arquitetura DNS e AdGuard Home

O DNS da rede foi desenhado em camadas para combinar **bloqueio de anúncios/rastreamento**, **privacidade com DNS over TLS (DoT)**, **resolução de nomes locais** e **ausência de dependência circular** para a infraestrutura.

---

## 1. Fluxo de Resolução em Camadas

```mermaid
flowchart LR
    C1["VLAN10_LAN\n(PCs, celulares, TV)"] --> AG["AdGuard Home\n(LXC dedicado)"]
    C2["VLAN40_GUEST\n(apenas porta 53)"] --> AG
    C3["Peers WireGuard\n(peer_dns)"] --> AG

    AG -->|"Upstream + PTR locais"| UB["OPNsense Unbound\n(regdhcpstatic=1)"]
    AG -.->|"Fallback DoT"| DOT

    C4["VLAN20_IOT\n(sem AdGuard)"] --> UB
    C5["VLAN30_SERVERS\n(evita loop)"] --> UB

    UB -->|"DNS over TLS (:853)\n+ prefetch"| DOT["Cloudflare DoT\n& Quad9 DoT"]
```

---

## 2. Separação de Escopo (Por que nem tudo passa pelo AdGuard?)

- **Passam pelo AdGuard Home (`<ADGUARD_IP>`):**
  - `VLAN10_LAN`: entregue via DHCP **sem DNS secundário** (evita que clientes contornem o bloqueio usando um DNS alternativo).
  - `VLAN40_GUEST`: entregue via DHCP **sem DNS secundário**, com regra de firewall permitindo **somente `TCP/UDP 53`** para `<ADGUARD_IP>`.
  - `WireGuard`: configurado via `peer_dns = <ADGUARD_IP>` para novos peers (para peers já importados no cliente, adicionar manualmente `DNS = <ADGUARD_IP>` na edição do túnel).
- **Consultam diretamente o Unbound do OPNsense:**
  - `VLAN30_SERVERS`: mantém os próprios servidores, o Proxmox e o Home Assistant independentes do container AdGuard, **evitando dependência circular/loop de DNS** durante reinicializações.
  - `VLAN20_IOT`: evita que dispositivos IoT falhem ou gerem tráfego excessivo de retry caso um domínio de telemetria/conectividade seja bloqueado por listas agressivas.

---

## 3. Configuração do OPNsense Unbound

- **`regdhcpstatic=1`:** registra automaticamente as reservas DHCP estáticas para resolução direta e reversa (PTR) na rede local.
- **DNS over TLS (DoT) na porta `853`:** encaminhamento criptografado para **Cloudflare DoT** e **Quad9 DoT** (primário e secundário).
- **`prefetch` habilitado:** renova entradas populares antes do TTL expirar, reduzindo latência.

---

## 4. Configuração do AdGuard Home (LXC Proxmox)

Container Debian 12 unprivileged (`1 vCPU`, `384 MB RAM`, `4 GB` disco, `onboot=1`) rodando o serviço `systemd` (`AdGuardHome.service`).

| Parâmetro | Valor Adotado | Motivo |
|---|---|---|
| **Upstream DNS** | `<OPNSENSE_SERVERS_GW>:53` | Delega resolução e consultas PTR locais ao Unbound |
| **Fallback DNS** | `Cloudflare DoT` e `Quad9 DoT` | Contingência direta caso o Unbound esteja indisponível |
| **`dnssec_enabled`** | `false` | Evita validação dupla/falhas com o Unbound |
| **`ratelimit`** | `0` | Sem estrangulamento artificial para clientes na LAN |
| **Cache** | `4 MB` | Equilíbrio adequado para uso residencial |
| **`cache_optimistic`** | `false` | Impede que respostas `SERVFAIL` expiradas continuem sendo servidas do cache |
| **Retenção do Query Log** | `7 dias` | Mantém o histórico enxuto para diagnóstico sem inflar disco |

### Listas de Bloqueio Ativas

- **AdGuard DNS filter**
- **HaGeZi Multi NORMAL**

Essa combinação oferece boa cobertura contra anúncios, trackers e telemetria sem quebrar aplicativos legítimos com frequência.

---

## 5. DNS Rewrites Locais (`*.<dominio-local>`)

Todos os serviços da suíte de mídia respondem por nomes amigáveis na rede local, apontando via rewrite para o reverse proxy Caddy no LXC de mídia (`<MEDIA_IP>`):

| Hostname Interno | Serviço |
|---|---|
| `jellyfin.<dominio-local>` | Jellyfin (streaming de mídia) |
| `seerr.<dominio-local>` | Seerr (pedidos de mídia / interface TV) |
| `radarr.<dominio-local>` | Radarr (filmes) |
| `sonarr.<dominio-local>` | Sonarr (séries) |
| `prowlarr.<dominio-local>` | Prowlarr (indexadores) |
| `qbit.<dominio-local>` | qBittorrent (downloads) |
| `bazarr.<dominio-local>` | Bazarr (legendas) |
