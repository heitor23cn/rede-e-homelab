# 06 — Suíte de Mídia Automatizada e Interface de TV

Este documento detalha o armazenamento unificado com **hardlinks atômicos**, a stack **Docker Compose** (`Jellyfin`, `Seerr`, `*arr`, `qBittorrent`, `Bazarr`, `Caddy`), os **scripts de automação em Python** com `systemd timers` e a interface dedicada para **Smart TV Samsung (Tizen)**.

---

## 1. Storage USB + Pool `MergerFS` (Padrão TRaSH Guides)

Para maximizar o espaço sem duplicar arquivos entre downloads e biblioteca final, dois HDDs externos USB de 1 TB (um CMR e um SMR) foram unificados com **MergerFS** no host Proxmox e repassados via *bind mount* ao LXC de mídia (`<MEDIA_IP>`).

- **Montagem individual:** ambos formatados em `ext4` e montados por UUID no `/etc/fstab` do Proxmox com a flag `nofail`:
  - `/mnt/disks/media1` (`UUID=<UUID_DISCO_1>`)
  - `/mnt/disks/media2` (`UUID=<UUID_DISCO_2>`)
- **Proteção contra desconexão USB:** regra `udev` (`/etc/udev/rules.d/99-usb-hdd-no-autosuspend.rules`) desabilitando o *autosuspend* dos controladores USB dos HDs.
- **Pool `MergerFS` (`/mnt/media` → `/data` no LXC):**
  - Opções principais: `category.create=mfs`, `cache.files=off`, `use_ino`, `ignorepponrename=true`, `minfreespace=20G`.
  - Espaço útil combinado: **`~1,8 TB`**.
- **Estrutura de diretórios (hardlinks atômicos):**
  - `/data/torrents/{movies,tv,incomplete}`
  - `/data/media/{movies,tv}`
- **Mapeamento de permissões (LXC unprivileged):** diretório configurado com UID/GID compatível com o usuário interno `1000:1000` (`101000:101000` no host Proxmox), garantindo que Radarr, Sonarr e qBittorrent criem **hardlinks** instantâneos sem cópia dupla.

---

## 2. Arquitetura da Stack Docker Compose

```mermaid
flowchart TD
    TV["Smart TV Samsung\n(User-Agent: Tizen)"] -->|"seerr.<dominio-local>"| CAD["Caddy (:80)\nReverse Proxy Local"]
    PC["PC / Celular"] -->|"*.<dominio-local>"| CAD

    CAD -->|"Roteamento TV"| TVP["seerr-tv-proxy\n(Python stdlib, :5056)"]
    CAD -->|"Demais clientes"| SE["Seerr (:5055)"]
    TVP --> SE

    SE --> JF["Jellyfin (:8096)\nIntel VA-API iHD"]
    SE --> RA["Radarr (:7878)"]
    SE --> SO["Sonarr (:8989)"]

    RA & SO --> PR["Prowlarr (:9696)\nfullSync + YAML custom"]
    RA & SO --> QB["qBittorrent (:8080)\nNAT-safe + Sequencial"]
    RA & SO --> BZ["Bazarr (:6767)\nLegendas PT-BR"]
    RA & SO -->|"Connect: MediaBrowser"| JF

    QB -->|"hardlink"| DATA["Pool MergerFS (/data)"]
    RA & SO -->|"hardlink"| DATA
    JF --> DATA
```

### Serviços Principais (`/opt/media/docker-compose.yml`)

| Serviço | Porta / URL Interna | Destaques de Configuração |
|---|---|---|
| **Jellyfin** | `:8096` / `jellyfin.<dominio-local>` | Interface e preferências em `pt-BR`; **`SubtitleMode: Smart`** (ativa legenda PT-BR apenas quando o áudio não é português); transcoding **Intel VA-API (`iHD`)** compartilhado com o `go2rtc`; tema **`ElegantFin`**; plugin **`Intro Skipper`**. Biblioteca extra **`Baixando Agora`** apontando em somente leitura (`:ro`) para `/data/torrents/incomplete` com monitoramento em tempo real para assistir durante download sequencial. |
| **Seerr** | `:5055` / `seerr.<dominio-local>` | Login integrado à conta do Jellyfin; região `BR` / idioma `pt-BR`; perfil padrão **`HD-1080p (PT-BR Dublado)`** (com opção `Ultra-HD 4K (PT-BR Dublado)` no modal); jobs de reconciliação **horários** (`jellyfin-full-scan`, `radarr-scan`, `sonarr-scan`, `availability-sync`) para limpar automaticamente pedidos de mídias removidas. |
| **Radarr & Sonarr** | `:7878` / `:8989` | Hardlinks ativos; nomenclatura padrão TRaSH/Jellyfin; **`Connect → Jellyfin (MediaBrowser)`** para atualização imediata em importações, upgrades, renomeações e exclusões; **Custom Formats PT-BR** (seção abaixo). |
| **Prowlarr** | `:9696` | `fullSync` com Radarr e Sonarr; combina indexadores públicos com definições YAML customizadas que inspecionam o parâmetro `dn=` do magnet link (seção abaixo). `FlareSolverr` omitido para economizar RAM. |
| **qBittorrent** | `:8080` (torrent `TCP/UDP 51413`) | `AutoTMM` ativo; categorias `movies` e `tv`; pasta temporária `/data/torrents/incomplete` com movimentação atômica ao concluir; **`sequentialOrder` + `firstAndLast`** habilitados via Radarr/Sonarr; limites conservadores para proteger a ONU (seção abaixo). |
| **Bazarr** | `:6767` | Perfil padrão **`Português (Brasil)`** (`pb` → `pt`) com provedores gratuitos sem exigência de conta (incluindo suporte opcional a legendas embutidas e tradução automática). |
| **Caddy** | `:80` | Reverse proxy HTTP local para `*.<dominio-local>`. Em `seerr.<dominio-local>`, inspeciona o `User-Agent` (`Tizen` / `SMART-TV`) para encaminhar a TV ao `seerr-tv-proxy`, mantendo o acesso web padrão para PCs e celulares. |

---

## 3. Priorização de Áudio PT-BR e Inspeção de Magnet

Para evitar baixar versões apenas em inglês ou releases rotulados erroneamente como dual áudio, foi montado um filtro em duas camadas:

1. **Prowlarr (definições YAML customizadas):** ao processar resultados de busca, inspeciona o nome real no parâmetro **`dn=`** do magnet link:
   - Quando confirma áudio português/dual, adiciona a tag **`[DUAL-PTBR]`**.
   - Quando indica lançamento apenas legendado, remove marcações ambíguas e adiciona **`[LEGENDADO]`**.
2. **Radarr & Sonarr (Custom Formats):**
   - `Audio PT-BR`: **`+2000`**
   - `PT-BR Dublado / Dual`: **`+1500`**
   - `PT-BR Verificado no Magnet` (exige `[DUAL-PTBR]`): **`+1000`**
   - `Legendado (Bloquear)` (exige `[LEGENDADO]`): **`-10000`**
   - Perfis **`HD-1080p (PT-BR Dublado)`** e **`Ultra-HD 4K (PT-BR Dublado)`** exigem **`minFormatScore = 1500`** (bloqueando releases fora do padrão), com upgrade automático até score `2000`. Perfis padrão sem sufixo PT-BR permanecem com `minFormatScore = 0` para uso manual.

---

## 4. Tuning de Rede do qBittorrent (Proteção da ONU)

Como a ONU em modo rota possui pouca RAM e limite baixo de entradas NAT (`nf_conntrack_max = 1332`), o qBittorrent foi ajustado de forma conservadora:

| Parâmetro | Valor | Motivo |
|---|---|---|
| `max_connec` | `60` | Evita esgotar a tabela de rastreamento de conexões |
| `max_connec_per_torrent` | `45` | Evita que um único torrent sature a sessão |
| `bittorrent_protocol` | `1` (somente TCP) | Reduz overhead de conexões UDP/uTP na ONU |
| `max_uploads` / `max_active_uploads` | `8` / `2` | Controla fila de envio |
| `max_active_downloads` / `max_active_torrents` | `1` / `3` | Prioriza conclusão rápida e sequencial |
| `connection_speed` | `10` | Limita rajadas de abertura de novas conexões |
| `lsd` / `dht` / `pex` | `false` / `true` / `true` | Desliga descoberta local desnecessária |
| `up_limit` | `2 MiB/s` | Evita saturação de upload e queda de latência |
| `max_ratio` / `max_seeding_time` | `1.5` ou `7 dias` | Encerra seeding automaticamente junto a `removeCompletedDownloads` |

---

## 5. Automações Python via `systemd timers` (0 MB RAM em repouso)

Em vez de manter serviços residentes extras, duas tarefas periódicas em **Python stdlib** são executadas sob demanda por `systemd timers`:

### `media-janitor.timer` (a cada 6 horas)
- Monitora o espaço ocupado em `/data`.
- Quando ultrapassa **`1,5 TB` (`1500 GB`)**, remove mídias até retornar para **`1,4 TB`**.
- **Ordem de limpeza:** primeiro os itens **assistidos há mais tempo** no Jellyfin; depois, se ainda necessário, os **baixados há mais tempo**.
- **Limpeza completa:** remove torrent por *inode* no qBittorrent, registro no Radarr/Sonarr e pedido correspondente no Seerr.
- **Proteções:** ignora **Favoritos do Jellyfin**, reproduções ativas, arquivos dentro da janela de carência de **24 horas** e itens marcados com a tag **`manter`** no Radarr/Sonarr.

### `arr-auto-import.timer` (a cada 2 minutos)
- Lê as chaves de API dinamicamente de `/opt/media/config/{radarr,sonarr}/config.xml` (sem segredos em código).
- Destrava downloads concluídos presos em `importBlocked` ou `importPending` via `POST /api/v3/command` (`ManualImport`, `importMode: "auto"` preservando hardlinks no MergerFS).
- **Travas de segurança:** exige vínculo prévio a `movieId`/`seriesId`, extensão de vídeo real (`.mkv`, `.mp4`, `.avi`, `.m4v`, `.ts`), tamanho mínimo (`≥ 150 MB` filmes / `≥ 30 MB` episódios), lista `rejections == []` (ignora samples e propagandas), lista de episódios preenchida no Sonarr e limite de **3 tentativas** por `downloadId`.

---

## 6. Integração com Smart TV Samsung (Tizen 9.x)

Os aplicativos nativos foram empacotados e enviados à TV via SDB (`TCP 26101`, com certificados de desenvolvedor armazenados fora de versionamento):

- **Jellyfin (`<APP_ID_TIZEN_JELLYFIN>`):** cliente nativo para Tizen.
- **Seerr (`<APP_ID_TIZEN_SEERR>`):** atalho web nativo apontando para `http://seerr.<dominio-local>`.

### `seerr-tv-proxy.service` (`:5056`, ~10 MB RAM)
- Intercepta acessos com `User-Agent` contendo `Tizen` ou `SMART-TV` roteados pelo Caddy.
- Realiza **login automático** e renovação de sessão em qualquer chamada `/api/v1/*` usando credenciais armazenadas em arquivo `.env` (`chmod 600`).
- Entrega uma interface dedicada estilo Netflix otimizada para controle remoto (D-pad): menu lateral, banner *hero*, carrosséis horizontais, teclado virtual na tela sem perda de foco, busca em tempo real com debounce, seleção de temporadas por chips e botões diretos **`Solicitar 1080p (PT-BR)`**, **`Solicitar 4K (PT-BR)`** e **`Cancelar Pedido`**.
- Mantém fallback para a interface web padrão via parâmetro `?classic=1`.
