# 03 — Home Assistant, IoT Local e Planta 3D

Este documento detalha a instalação do Home Assistant OS, as integrações 100% locais (sem dependência de nuvem), os firmwares ESPHome para dispositivos DIY e o card Lovelace customizado em Three.js.

---

## 1. Home Assistant OS no Raspberry Pi 4

- **Sistema:** **HAOS 18.5 / Home Assistant Core 2026.12.x** gravado em microSD 32 GB de alta durabilidade (classe endurance).
- **Rede:** conectado à porta dedicada em **`VLAN 30` (Access/Untagged)** no switch gerenciável (`<HA_IP>`).
- **Porta de acesso:** escuta na **porta `80` (HTTP)** sem SSL interno (acesso externo sempre encapsulado via WireGuard). Não há SSH exposto.
- **Recuperação:** existe um pendrive com Raspberry Pi OS Lite preparado para resgate offline.

> [!CAUTION]
> A EEPROM do Raspberry Pi 4 tenta dar boot por USB antes do microSD. **Nunca deixe o pendrive de resgate espetado** ao reiniciar o Home Assistant, e ao usá-lo execute sempre `umount /mnt/ha` antes de `poweroff`.

### Monitoramento do Proxmox VE

Para exibir métricas de CPU, RAM e estado das VMs/containers no Home Assistant com privilégio mínimo, foi criado um usuário dedicado no Proxmox com a role somente leitura **`PVEAuditor`** em `/` (autorizado pelo firewall apenas em `TCP 8006` vindo de `<HA_IP>`).

---

## 2. Dispositivos IoT em Controle Local

### Tuya Local (via Marketplace nativo)

- Instalado via **Marketplace** nativo do Home Assistant (substituto do antigo HACS).
- Controla interruptores de parede, tomadas inteligentes, fita LED e dispositivos compatíveis diretamente pela `VLAN20_IOT`.
- **Perfis YAML customizados:** dispositivos com mapeamentos específicos ficam em `/config/custom_components/tuya_local/devices/`, utilizando placeholders de identificação (`<PRODUCT_ID_TUYA>`).
- **Backup contra atualizações:** como atualizações da integração podem sobrescrever a pasta `devices/`, cópias de segurança são mantidas em `/config/backup_tuya_yamls/` para restauração rápida após cada update.

### Impressora 3D Anycubic Kobra 3 Combo (ACE Pro)

- Operando em **LAN Mode (sem nuvem)** na `VLAN20_IOT` (`<PRINTER_IP>`).
- Comunicação local via **HTTP `:18910`** e **MQTT TLS `:9883`**.
- Integrada ao Home Assistant por meio da integração `anycubic_ha_local` (via Marketplace), expondo os dispositivos da impressora e do módulo multifilamento **ACE Pro**.

---

## 3. ESPHome Local e Abajures ESP8266EX

### Ambiente de Build

- Os firmwares são compilados localmente em um PC Windows usando **ESPHome Device Builder** instalado via `uv` (Python 3.13), executando apenas sob demanda em `http://localhost:6052` (sem consumir RAM no servidor 24/7).
- O Home Assistant conversa com os dispositivos na `VLAN20_IOT` pela API nativa criptografada (`:6053`) e atualizações sem fio usam OTA (`:8266`).

### Solução para Disparo Fantasma em Botões Touch (Anti-EMI)

Em abajures DIY com **ESP8266EX (NodeMCU v2)**, módulo relé (Active-LOW) e sensor touch capacitivo, o chaveamento do relé pode gerar interferência eletromagnética (EMI) que aciona novamente o pino touch logo após ligar ou desligar.

A solução adotada combina:
1. Filtros de debounce no sensor binário (`delayed_on: 50ms` e `delayed_off: 200ms`).
2. Um `script` de cooldown (`bloqueio_touch` de `1s` em modo `restart`) disparado tanto no toque quanto nos eventos `on_turn_on` / `on_turn_off` da luz.
3. Condição no `on_press` ignorando qualquer pulso enquanto `bloqueio_touch` estiver ativo.

Os templates completos e sanitizados estão disponíveis em:
- [`templates/esphome/README.md`](../templates/esphome/README.md)
- [`templates/esphome/abajur-basico.yaml`](../templates/esphome/abajur-basico.yaml)
- [`templates/esphome/abajur-anti-emi.yaml`](../templates/esphome/abajur-anti-emi.yaml)
- [`templates/esphome/secrets.yaml.example`](../templates/esphome/secrets.yaml.example)

---

## 4. Card Customizado `Planta 3D Interativa` (`planta-3d-card`)

Custom card Lovelace desenvolvido em **Three.js** e empacotado com **Vite** como Web Component com **Shadow DOM**, otimizado para rodar com fluidez em hardware modesto (como um tablet **Samsung Galaxy Tab S4** e o **Echo Show 5** em modo kiosk).

### Arquitetura Técnica

- **Bundle autocontido:** `vite build` gera um único arquivo `dist/planta-3d-card.js` com o Three.js embutido (zero dependências externas ou CDN).
- **Renderização sob demanda:** laço de renderização ativado apenas durante interações, animações de câmera ou mudanças de estado do Home Assistant, poupando CPU e bateria.
- **Preview de desenvolvimento:** `npm run dev` sobe um simulador local (`http://localhost:5173`) com mock do objeto `hass` para testar luzes, câmera e pavimentos sem precisar publicar no HA a cada ajuste.

### Principais Recursos

- **Filtro por pavimento:** alternância suave entre visão completa (`Casa`), `1º Andar` e `2º Andar`, com elevação animada da laje superior.
- **Presets de câmera:** atalhos `Iso`, `Frontal` e `Topo` usando `OrbitControls`.
- **Tipos de luminária suportados:** `chandelier` (lustre), `led_strip` (fita LED por polilinha), `spots` (dicróicas múltiplas), `plafon` e `pendant` (pendente), com suporte a tom quente/frio e áreas de brilho no piso (`glowArea`).
- **Câmera integrada:** clique rápido abre visualização/mais detalhes da entidade de câmera configurada.
- **Interação via toque:** toque curto alterna o dispositivo; toque longo abre o modal de detalhes do Home Assistant.

### Exemplo de Configuração YAML (Genérico)

```yaml
type: custom:planta-3d-card
title: Minha Casa 3D
height: 640px
show_labels: true
initial_floor: all
devices:
  - entity_id: switch.sala_luz_principal
    name: Luz Sala
    floor: 1
    type: light
    tone: warm
    fixture: chandelier
    position: [4.0, 2.4, 2.0]
    glowArea:
      x: 2.5
      z: 0.5
      w: 3.0
      d: 3.0
  - entity_id: camera.entrada
    name: Câmera Entrada
    floor: 1
    type: camera
    position: [0.5, 2.3, 0.2]
```

> [!TIP]
> Publique o bundle gerado em `/config/www/planta-3d-card.js` e registre o recurso em **Configurações → Dashboards → Recursos** com URL `/local/planta-3d-card.js` e tipo **Módulo JavaScript**.
