# 04 — Echo Show 5 Kiosk e Assistente de Voz

Este documento descreve como um **Amazon Echo Show 5 (1ª geração)** foi convertido em um painel e satélite de voz local integrado ao **Home Assistant Assist**, sem depender da nuvem Alexa.

---

## 1. Desbloqueio e Sistema Operacional

- **Hardware:** Amazon Echo Show 5 (1ª geração, 2019, codinome `checkers`).
- **Fluxo de instalação:**
  1. Desbloqueio do bootloader utilizando a cadeia **`amonet-checkers`** (`fastbrick`) e instalação do recovery **TWRP**.
  2. Gravação da ROM **LineageOS 18.1 Kiosk Satellite Edition**.
  3. Configuração do aplicativo **Kiosk Satellite** como **`device owner`**, garantindo inicialização automática em modo tela cheia, bloqueio de saída acidental e gerenciamento de tela/áudio.

---

## 2. Integração na Rede e no Home Assistant

- **Rede Wi-Fi:** conectado ao `<SSID_PRINCIPAL>` (5 GHz, `VLAN10_LAN`) com reserva DHCP estática (`<ECHO_SHOW_IP>`).
- **Dashboard compartilhado:** exibe exatamente o mesmo dashboard utilizado no tablet de parede (com o card `planta-3d-card`).
- **Interfaces de gerenciamento:**
  - Painel administrativo web local: `http://<ECHO_SHOW_IP>:2324` (protegido por senha).
  - ADB sobre Wi-Fi: porta `5555` (para manutenção e diagnóstico remoto).
  - Servidor **ESPHome**: porta `6053`, pareado diretamente no Home Assistant como entidade `assist_satellite`.
- **Regra de firewall necessária:** exceção em `VLAN30_SERVERS` liberando `<HA_IP>` → `<ECHO_SHOW_IP>` em **`TCP 6053`**.

---

## 3. Pipeline de Voz (`Assistente IA`)

Para equilibrar **baixa latência em comandos triviais** (acender luzes) e **inteligência conversacional** em perguntas abertas — sem sobrecarregar o Raspberry Pi 4 — foi adotado um pipeline híbrido:

```mermaid
flowchart LR
    MIC["Microfone Echo Show 5\n(microWakeWord: Hey Jarvis)"] -->|"Audio"| STT["Google AI STT\n(pt-BR)"]
    STT -->|"Texto"| INTENT{"Intent local\ncorresponde?"}
    INTENT -->|"Sim (~0,04–0,15 s)"| HA["Executa direto\nno Home Assistant"]
    INTENT -->|"Não"| LLM["Google Gemini\n(flash-lite, thinking minimal)"]
    HA --> TTS["Microsoft Edge TTS\n(pt-BR neural, ~2,3 s)"]
    LLM -->|"Controle + resposta"| TTS
    TTS --> SPK["Alto-falante Echo Show 5"]
```

### Componentes e Ajustes do Pipeline

| Etapa | Solução Escolhida | Configuração / Observação |
|---|---|---|
| **Wake Word** | `microWakeWord` (`Hey Jarvis`) | VAD em `aggressive`, sensibilidade `Very sensitive` e **`vs_noise_gate` desligado** |
| **STT (Fala → Texto)** | Google AI STT (`pt-BR`) | Transcrição rápida e precisa em português brasileiro |
| **Processamento de Linguagem** | Google Gemini (modelo *flash-lite*) | `thinking_level: minimal`, `assist` habilitado e **`prefer_local_intents: true`** |
| **Aliases PT-BR** | Configuração de entidades no HA | Aliases naturais garantem execução local instantânea (`~0,04–0,15 s`) |
| **TTS (Texto → Fala)** | Microsoft Edge TTS (voz neural `pt-BR`) | Qualidade natural em `~2,3 s`, zero carga de CPU no Pi 4 |
| **Fallback Offline** | Add-on local `Piper` (`pt_BR`) | Mantido instalado porém **parado** (`boot: manual`) para economizar RAM |

> [!TIP]
> Manter `vs_noise_gate` desativado foi decisivo: em ambientes muito silenciosos (à noite), o gate de ruído pode suprimir o início da wake word e impedir a ativação.

> [!IMPORTANT]
> Chaves de API do provedor de IA, Long-Lived Access Token e Encryption Key do ESPHome ficam armazenados exclusivamente nas configurações internas do Home Assistant e do Kiosk Satellite — nunca em arquivos YAML versionados.
