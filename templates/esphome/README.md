# Templates ESPHome Sanitizados

Exemplos de configuração ESPHome para módulos **ESP8266EX (NodeMCU v2)** controlando abajures com relé (Active-LOW) e botão touch capacitivo.

> [!IMPORTANT]
> Nenhuma chave de API, senha OTA, credencial Wi-Fi ou IP real está incluído nestes arquivos. Todos os dados sensíveis usam `!secret`.

---

## Arquivos

- [`secrets.yaml.example`](secrets.yaml.example) — Modelo com os placeholders de segredos.
- [`abajur-basico.yaml`](abajur-basico.yaml) — Configuração direta (touch em `D1`, relé em `D2`).
- [`abajur-anti-emi.yaml`](abajur-anti-emi.yaml) — Configuração com proteção anti-EMI (`bloqueio_touch` de `1s` + filtros de debounce; relé em `D1`, touch em `D2`), recomendada quando o chaveamento do relé causa acionamentos fantasmas no sensor touch.

---

## Como Usar

1. Copie `secrets.yaml.example` para `secrets.yaml` (ignorado pelo `.gitignore`).
2. Preencha seu SSID e senha Wi-Fi de 2.4 GHz (`VLAN20_IOT`).
3. Gere novas chaves exclusivas para cada dispositivo:
   - **API Encryption Key:** base64 de 32 bytes (gerada automaticamente pelo ESPHome Device Builder ou via comando `openssl rand -base64 32`).
   - **OTA Password** e **Fallback AP Password:** senhas fortes e distintas.
4. Opcionalmente descomente `use_address: <IP_FIXO_DISPOSITIVO>` para forçar o destino de upload OTA.
5. Para compilar/gerenciar localmente com **ESPHome Device Builder**:

```bash
esphome-device-builder --host localhost --port 6052 .
```

Acesse `http://localhost:6052` no navegador.
