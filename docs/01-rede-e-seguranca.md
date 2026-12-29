# 01 — Rede, VLANs, Firewall e Acesso Remoto

Este documento descreve a segmentação de rede, configuração dos equipamentos físicos, políticas de firewall no OPNsense, otimização de NAT para jogos e acesso remoto seguro via WireGuard.

---

## 1. Fluxo Físico e Lógico

- **Link de entrada:** ISP Fibra usando PPPoE em VLAN dedicada, com IPv4 público dinâmico real (sem CGNAT).
- **ONU (`VSOL V2801SG`):** configurada em modo rota (`Route Mode`) com **DMZ** e **Full-Cone NAT** apontando diretamente para o IP da interface WAN da VM do OPNsense (`<WAN_DMZ_IP>`).
- **Proxmox VE (Mini PC `Intel Celeron J4125`):**
  - `vmbr1` (interface física WAN) → dedicada à WAN da VM OPNsense.
  - `vmbr0` (interface física LAN, `vlan-aware`) → Trunk para o switch gerenciável e tráfego interno das VLANs.
- **VM OPNsense 24.7:** atua como roteador/firewall central (`<OPNSENSE_IP>`), servidor DHCP, resolver DNS (Unbound) e concentrador WireGuard. Interface SSH desativada — administração via HTTPS, API ou console no Proxmox.

> [!NOTE]
> Por questões de limitação de memória e tabela NAT da ONU VSOL em modo rota, conexões simultâneas e banda de upload do cliente torrent são limitadas explicitamente (detalhes em [Suíte de Mídia](06-suite-de-midia.md) e [Lições Aprendidas](07-licoes-aprendidas.md)).

---

## 2. Segmentação de VLANs e Políticas de Firewall

| Interface / VLAN | Tag | Sub-rede | Pool DHCP (exemplo) | Política de Firewall & NAT |
|---|---|---|---|---|
| **WAN** | — | `<SUBNET_WAN>` (`<WAN_DMZ_IP>`, GW `<ONU_IP>`) | — | Libera entrada **`UDP 51820`** (WireGuard); Port Forwards **`UDP 3478–3479`** e **`UDP 3074`** → `<PS5_IP>` (console), e **`TCP/UDP 51413`** → `<MEDIA_IP>` (qBittorrent). Outbound NAT em modo **`hybrid`** + regra **`Static Port`** para `<PS5_IP>`. |
| **VLAN10_LAN** (`lan`) | Untagged | `<SUBNET_LAN>` (GW `<OPNSENSE_IP>`) | Dinâmico separado das reservas | Acesso total às demais VLANs e Internet. DHCP entrega apenas `<ADGUARD_IP>` como DNS. **Hairpin NAT** (`UDP 51820`, destino alias `WG_PUBLIC_IP` → `<OPNSENSE_IP>:51820`) para que o túnel WireGuard funcione mesmo de dentro da rede local. |
| **VLAN20_IOT** (`opt1`) | `20` | `<SUBNET_IOT>` | Dinâmico separado das reservas | Libera DNS (`53`) e Ping ao gateway (fora do AdGuard). Libera acesso à `VLAN30_SERVERS` **apenas** nas portas `8123`, `1883`/`8883`, `5353`, `5683` e `5540`. Bloqueia `(self)`, `lan`, demais portas de `opt2`, `opt3` e `wan`. Libera Internet. |
| **VLAN30_SERVERS** (`opt2`) | `30` | `<SUBNET_SERVERS>` | Dinâmico separado das reservas | Libera DNS (`53` Unbound com `regdhcpstatic=1`), NTP (`123`) e Ping ao gateway (fora do AdGuard para evitar loop). Exceções pontuais para `VLAN10_LAN` (tabela abaixo). Acesso total à `VLAN20_IOT` e Internet. Bloqueia `(self)`, restante de `lan`, `opt3` e `wan`. |
| **VLAN40_GUEST** (`opt3`) | `40` | `<SUBNET_GUEST>` | Dinâmico | Libera DNS (`53`) e Ping ao gateway; libera **somente `TCP/UDP 53`** para `<ADGUARD_IP>` (DNS entregue via DHCP) antes das regras de bloqueio. Bloqueia todas as redes internas e `(self)`. Libera apenas Internet. |
| **WireGuard** (`wg0`) | — | `<SUBNET_VPN>` | Peer estático por dispositivo | Libera IPv4 `any → any` para as redes internas autorizadas; `peer_dns = <ADGUARD_IP>` aplicado automaticamente a novos peers. |

### Regras de Exceção Pontuais (`VLAN30_SERVERS` → `VLAN10_LAN`)

| Origem | Destino | Porta / Protocolo | Motivo |
|---|---|---|---|
| `<HA_IP>` (Home Assistant) | `<PROXMOX_IP>` | `TCP 8006` | Monitoramento via API do Proxmox (role `PVEAuditor`) |
| `<HA_IP>` (Home Assistant) | `<ECHO_SHOW_IP>` | `TCP 6053` | API ESPHome do Echo Show 5 (Kiosk Satellite / voz) |
| `<MEDIA_IP>` (LXC de Mídia) | `<TV_IP>` | `TCP 26101` | Instalação/manutenção de apps Tizen via SDB |

---

## 3. Switch Gerenciável (Keeplink)

- **Portas Trunk (demais portas, incluindo ligação ao OPNsense e ao AP EAP650):**
  - `VLAN 1` Untagged (`PVID=1`) para `VLAN10_LAN`.
  - `VLANs 20, 30, 40` Tagged.
- **Porta Access do Home Assistant (Raspberry Pi 4):**
  - Configurada exclusivamente em **`VLAN 30` Untagged (`PVID=30`)**, removida das VLANs `1`, `20` e `40`.
  - Negociação em `1000Full`.
- **Persistência:** sempre salvar as alterações na memória flash do switch após modificar VLANs ou PVIDs (em interfaces web Keeplink, via opção de *Save Config*).

---

## 4. Wi-Fi (TP-Link EAP650 AX3000)

Configurado na porta Trunk do switch com **Band Steering: `Prefer 5G` (`mode=1`)** e potência/região ajustadas para melhor cobertura residencial:

| SSID (placeholder) | Bandas | VLAN | Observações |
|---|---|---|---|
| `<SSID_PRINCIPAL>` | 2.4 GHz + 5 GHz | `VLAN10_LAN` (Untagged, `vlanid=0`) | Dispositivos pessoais, console, tablet, Echo Show 5 e Smart TV |
| `<SSID_VISITANTES>` | 2.4 GHz + 5 GHz | `VLAN40_GUEST` (`vlanid=40`) | Isolado das redes internas; bloqueio de anúncios via AdGuard |
| `<SSID_IOT>` | Somente 2.4 GHz | `VLAN20_IOT` (`vlanid=20`) | Máxima compatibilidade com dispositivos ESP8266/Tuya/câmera/impressora |

> [!WARNING]
> Ao configurar SSIDs diretamente pela API do EAP650, todos os valores dentro do objeto `"new"` precisam ser enviados como **string** (`"0"`, `"1"`, `"3"`), caso contrário o processo `httpd_portal` sofre falha (`SIGSEGV`). Após alterar SSIDs, salve também `/data/wireless.vlan.json`. Veja mais em [Lições Aprendidas](07-licoes-aprendidas.md).

---

## 5. Otimização para Console de Jogos (PS5)

Para obter **NAT Tipo 2** estável e evitar problemas de chat de voz em grupo (*Party*) por trás de duplo NAT controlado (ONU em rota + OPNsense):

1. Reserva DHCP estática para o console em `VLAN10_LAN` (`<PS5_IP>`).
2. **Outbound NAT** no OPNsense alterado para modo **`hybrid`**.
3. Regra manual de Outbound NAT com **`Static Port`** habilitado para a origem `<PS5_IP>`.
4. **Port Forwards** na WAN encaminhando **`UDP 3478–3479`** e **`UDP 3074`** para `<PS5_IP>`.

---

## 6. Acesso Remoto Seguro (WireGuard + DuckDNS)

- **Concentrador:** instância `wg0` no OPNsense escutando em `UDP 51820` na sub-rede `<SUBNET_VPN>`.
- **Split-Tunnel:** os peers configuram `AllowedIPs` apenas para as sub-redes internas desejadas (`<SUBNET_LAN>`, `<SUBNET_IOT>`, `<SUBNET_SERVERS>`, `<SUBNET_VPN>`), mantendo o tráfego de navegação comum fora da VPN (ou adicionando `DNS = <ADGUARD_IP>` para filtragem de anúncios em movimento).
- **Endpoint dinâmico:** `<meu-dominio>.duckdns.org:51820`.
- **Atualização do DDNS (Proxmox):** um `systemd timer` (`duckdns.timer`) executa `/usr/local/bin/duckdns-update.sh` a cada **5 minutos**, lendo o domínio e o token de `/etc/duckdns.env` (protegido com `chmod 600`).
- **Hairpin NAT:** um alias dinâmico no OPNsense (`WG_PUBLIC_IP`) resolve `<meu-dominio>.duckdns.org` para alimentar a regra de Hairpin NAT na `VLAN10_LAN`, permitindo manter a VPN conectada mesmo ao chegar em casa.
- **Gestão de clientes:** cada aparelho recebe um peer individual gerado pelo *Peer generator* do OPNsense (nunca reutilizar o mesmo QR Code/chave privada entre dispositivos).
