# 05 — Câmeras IP, go2rtc e Frigate NVR

Para evitar sobrecarga no Raspberry Pi 4 do Home Assistant, toda a transcodificação de vídeo, gravação contínua e detecção de objetos por IA foram movidas para o Mini PC **Proxmox VE**, aproveitando a GPU integrada **Intel UHD 600** via **VA-API (`iHD`)** e **OpenVINO**.

---

## 1. Arquitetura de Vídeo

```mermaid
flowchart LR
    CAM["Câmera IP (H.265)\n(VLAN20_IOT)"] -->|"RTSP"| G2R["LXC go2rtc\n(Intel VA-API iHD)"]
    G2R -->|"H.264 / Snapshot\n(:8554 / :1984)"| HA["Home Assistant\n(Câmera Genérica)"]
    G2R -->|"Stream main H.264\n(gravação 24/7)"| FR["Frigate NVR\n(VA-API + OpenVINO)"]
    G2R -->|"Substream 800×448\n(detecção 5 fps)"| FR
    FR -->|"Eventos / ocupação"| MQ["Mosquitto MQTT\n(:1883)"]
    MQ --> HA
    FR -.->|"Gravações (3 dias)"| HDD["Pool MergerFS\n(/mnt/media/cameras/frigate)"]
```

---

## 2. `go2rtc` no Proxmox (LXC Dedicado)

- **Container:** Debian 12 unprivileged (`2 vCPU`, `512 MB RAM`, `4 GB` disco, `onboot=1`) em `<GO2RTC_IP>`.
- **Aceleração por hardware:** passthrough de `/dev/dri/renderD128` e `card1` (`Intel UHD 600`) usando `LIBVA_DRIVER_NAME=iHD` (`intel-media-va-driver-non-free`).
- **Serviço:** gerenciado via `systemd` (`go2rtc.service`), substituindo o add-on antigo que rodava no Raspberry Pi 4.

### Perfis de Stream (`/etc/go2rtc/go2rtc.yaml`)

| Stream | Finalidade | Codec / Resolução |
|---|---|---|
| `camera_main` | Visualização em navegadores/tablets e gravação no NVR | Transcodifica H.265 → **H.264 (`h264_vaapi`)** + AAC; fornece snapshot via `:1984/api/frame.jpeg` |
| `camera_raw` | Cópia fiel sem re-encode para testes ou gravação bruta | Passthrough direto **H.265** |
| `camera_sub` | Detecção leve de objetos no Frigate NVR | Substream nativo **`800×448`** |

---

## 3. Configuração da Câmera IP (Protocolo XMeye)

- **Câmera externa (`<CAMERA_IP>`, `VLAN20_IOT`):** modelo compatível com iCSee/XMeye, fluxo principal em H.265.
- **Limitação da interface web:** o painel HTTP exige plugin **ActiveX** (incompatível com navegadores modernos).
- **Solução aplicada:** ajustes de codificação (`Simplify.Encode`) feitos via protocolo nativo **XMeye (`TCP 34567`)**, definindo **`GOP=1` e `VirtualGOP=1`** para reduzir travamentos e latência na abertura do stream.
- **Home Assistant:** integração antiga `onvif` removida em favor da integração **Câmera Genérica** apontando para o `go2rtc` (`<GO2RTC_IP>`).

### Nota sobre Campainha com Vídeo

Uma campainha inteligente baseada em aplicativo fechado (sem suporte a **RTSP** ou **ONVIF**) foi mantida isolada na `VLAN20_IOT`, sem integração direta de vídeo ao NVR. Eventuais automações e alertas sonoros podem ser disparados via ecossistema nativo do fabricante/Alexa.

---

## 4. Frigate NVR e Broker MQTT (Docker Compose)

Executados no mesmo LXC de mídia (`<MEDIA_IP>`) por meio de `/opt/frigate/docker-compose.yml`, compartilhando a GPU integrada com o `go2rtc` e o Jellyfin.

### Frigate NVR

- **Portas:** `:5000` (API/UI interna para integração no HA) e `:8971` (UI/TLS).
- **Gravação contínua 24/7:** consome o stream H.264 transcodificado pelo `go2rtc` usando `preset-record-generic`, gravando **somente vídeo** (faixa AAC defeituosa da câmera descartada para evitar erros de muxing).
- **Armazenamento inteligente:**
  - Gravações de vídeo no pool **MergerFS** (`/mnt/media/cameras/frigate` montado em `/media/frigate`, ajustado para as permissões do container rootless).
  - Banco SQLite (`frigate.db`) mantido no SSD do LXC para baixa latência de leitura/escrita.
- **Política de retenção:** **3 dias** para gravação contínua, eventos de movimento, alertas, detecções e snapshots.
- **Detecção por IA:**
  - Roda a **`5 fps`** no substream `camera_sub` (`800×448`).
  - Decodificação por hardware via **Intel VA-API** (`/dev/dri/renderD128`).
  - Detector **OpenVINO** (`ssdlite_mobilenet_v2`), rastreando `person`, `car`, `dog` e `cat`.

### Mosquitto MQTT

- Broker interno leve escutando na porta **`1883`** dentro da `VLAN30_SERVERS` (sem autenticação externa, inacessível pela WAN/Guest e restrito pelas regras de firewall da `VLAN20_IOT`).
- Integrado ao Home Assistant junto à integração **Frigate** (via Marketplace, apontando para `http://<MEDIA_IP>:5000`), disponibilizando gravações em *Mídia → Frigate* e sensores de ocupação/movimento em tempo real.
