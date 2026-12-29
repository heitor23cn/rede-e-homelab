# 07 — Lições Aprendidas (Pitfalls) e Roadmap

Registro consolidado dos problemas reais encontrados durante a construção do homelab, como foram resolvidos e o que está planejado para evoluções futuras.

---

## 1. Armadilhas Conhecidas e Soluções

| Problema Encontrado | Causa Raiz | Solução Definitiva |
|---|---|---|
| **HAOS 18.5 não responde em `:8123`** | Essa versão do Home Assistant OS passou a escutar diretamente na porta **`80`** | Acessar sempre via `http://<HA_IP>` (porta `80`); configurar URL interna/externa no app móvel sem `:8123`. |
| **Crash (`SIGSEGV`) no `httpd_portal` do TP-Link EAP650** | A API `/data/wireless.ssids.json` derruba o serviço web se qualquer valor dentro de `"new"` não for enviado como **string** | Enviar todos os valores numéricos/booleanos como string (`"0"`, `"1"`, `"3"`) e sempre salvar `/data/wireless.vlan.json` após criar ou editar SSIDs. |
| **Instabilidade/travamento com downloads intensos** | A ONU VSOL V2801SG em modo rota tem apenas **`~21,4 MB` de RAM** e limite de **`1332` entradas NAT** (`nf_conntrack_max`) | Limitar qBittorrent para `max_connec: 60`, `max_connec_per_torrent: 45`, protocolo somente TCP (`bittorrent_protocol: 1`) e upload em `2 MiB/s`. |
| **WireGuard para de conectar após troca de IP da operadora** | O app oficial do WireGuard no Android não reconsulta DNS enquanto o túnel está ativo | Desligar e religar o túnel manualmente, ou utilizar um cliente alternativo (ex.: *WG Tunnel*) com suporte a Auto-Tunnel. |
| **Interface web da câmera iCSee não abre no navegador** | O painel HTTP da câmera depende de plugin **ActiveX** antigo | Realizar configurações de codificação (`Simplify.Encode`, `GOP=1`) via protocolo nativo **XMeye (`TCP 34567`)**. |
| **Raspberry Pi 4 boota no sistema errado ao reiniciar** | A EEPROM do Pi 4 prioriza boot por **USB antes do microSD** | Nunca deixar o pendrive de resgate (Pi OS Lite) espetado ao reiniciar o HAOS; ao usá-lo, executar sempre `umount /mnt/ha` antes de `poweroff`. |
| **Abajur DIY com ESP8266 liga/desliga sozinho após acionar o relé** | Interferência eletromagnética (EMI) gerada pelo relé induz pulso falso no sensor touch capacitivo | Implementar debounce (`delayed_on` / `delayed_off`) + script de cooldown (`bloqueio_touch` de `1s`) no ESPHome. Ver [`abajur-anti-emi.yaml`](../templates/esphome/abajur-anti-emi.yaml). |
| **AdGuard continua devolvendo erro DNS mesmo após upstream voltar** | Opção de cache otimista servindo entradas `SERVFAIL` expiradas | Definir **`cache_optimistic: false`** nas configurações do AdGuard Home. |
| **Echo Show 5 ignora wake word em ambiente silencioso** | O `vs_noise_gate` do `microWakeWord` corta o início da frase quando o piso de ruído é muito baixo | Desligar **`vs_noise_gate`**, usar VAD `aggressive` e sensibilidade `Very sensitive`. |
| **Perfis Tuya Local somem após atualização da integração** | Atualizações podem sobrescrever `/config/custom_components/tuya_local/devices/` | Manter cópia de segurança em `/config/backup_tuya_yamls/` e restaurar após atualizar. |

---

## 2. Roadmap e Melhorias Opcionais

- **Validação de NAT para console:** confirmar **NAT Tipo 2** e áudio em grupo (*Party*) após reconexão completa do console na `VLAN10_LAN`.
- **Posicionamento físico do Access Point:** fixar o EAP650 em posição definitiva elevada (teto ou parede alta) para otimizar o sinal Wi-Fi nos pontos mais distantes (câmera externa e console).
- **Confiabilidade de dispositivos Tuya Local:** revisar eventuais dispositivos que recusem handshake local após queda de energia (recarregar integração ou atualizar *Local Key* se necessário).
- **Automação de campainha sem RTSP:** avaliar notificações ou rotinas via ecossistema nativo/Alexa, dado que o modelo não expõe RTSP/ONVIF.
- **Expansão de cobertura Wi-Fi:** avaliar adição de um segundo AP cabeado (em modo AP para `<SSID_PRINCIPAL>` ou com **OpenWrt** em Trunk para estender todas as VLANs).
- **Ampliação de legendas PT-BR (opcional):** adicionar provedores gratuitos com conta (como OpenSubtitles ou SubDL) no Bazarr para ampliar cobertura em lançamentos antigos.
