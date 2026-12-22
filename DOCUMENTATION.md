# Especificação Técnica & Manual Oficial — Terminal Captor

**Organização:** AKASO IA  
**Produto:** Terminal Captor Desktop Suite  
**Versão:** `1.0.0-beta`  
**Arquitetura:** Modular Python 3.12 + CustomTkinter + FFmpeg + Ed25519  

---

## 1. Sumário Executivo

O **Terminal Captor** foi projetado para eliminar gargalos operacionais no fluxo de pós-produção e distribuição digital. Em vez de fragmentar o trabalho entre extensões de navegador instáveis, decupadores pesados e transcodificadores genéricos, o software consolida toda a cadeia em um único binário portátil de baixa latência.

---

## 2. Arquitetura de Software

O sistema segue uma arquitetura desacoplada em **13 módulos especializados**, garantindo isolamento entre camada visual, motor de mídia, criptografia e sistema operacional:

| Módulo | Camada | Responsabilidade Técnica |
| :--- | :--- | :--- |
| `main.py` | Entry Point | Inicialização do ciclo de vida, roteamento de subprocessos isolados e verificação inicial de licença. |
| `config.py` | Configuração | Definição de versão (`VERSAO_APP`), endpoint de atualização (`REPO_GITHUB`) e tokens de design Linear (`4px/8px` grid). |
| `engine.py` | Core Engine | Pipeline de extração resiliente em 5 camadas, cópia direta de fluxo (`stream copy`), captura contínua de transmissões ao vivo (`MPEG-TS/MP4`) e gerenciamento de binários `FFmpeg`. |
| `controller.py` | Orquestração | Fila de processamento paralelo (`ThreadPool`), controle de estado em tempo real, hooks de progresso e encerramento seguro de processos. |
| `ui_components.py` | Interface (UI) | Construção da interface baseada em rigor geométrico Linear, switches com supersampling anti-aliasing (`8x LANCZOS`) e tooltips contextuais. |
| `studio_trimmer.py` | Edição & Decupagem | Estúdio de corte não-destrutivo com preview de frames, reprodução de áudio sincronizada, visualização de forma de onda (`waveform` PCM), busca na transcrição com tradução multi-idioma e fatiamento automático. |
| `media_optimizer.py` | Transcodificação | Motor de compressão calibrado por plataforma utilizando `libx264 High Profile`, espaço de cor `Rec.709` e quantização adaptativa (`AQ-Mode 3`). |
| `media_scraper.py` | Extração Web | Varredura paralela de ativos estáticos e animados em páginas web com conversão otimizada para `.gif` via paleta adaptativa. |
| `clipboard_dock.py` | Automação | Monitoramento não-intrusivo da área de transferência com validação estrita de URL pura e dock flutuante de ação imediata (`Modo Turbo`). |
| `licensing.py` | Segurança | Validação assimétrica de licenças via curva elíptica **Ed25519 (`RFC 8032`)** e vinculação por impressão digital de hardware (`HWID SHA-256`). |
| `updater.py` | Ciclo de Vida (OTA) | Verificação assíncrona via API do GitHub Releases, download seguro e substituição atômica do binário com reinicialização automática. |
| `i18n.py` | Localização | Internacionalização nativa em tempo real cobrindo os 10 idiomas mais falados globalmente (`PT, EN, ES, ZH, HI, AR, FR, RU, JA, DE`). |
| `platform_utils.py` | Abstração de OS | Camada de compatibilidade nativa entre **Windows (`win32`)** e **macOS (`darwin`)** para sistema de arquivos, áudio e processos. |

---

## 3. Especificações de Engenharia de Mídia

### 3.1. Pipeline de Captura (`engine.py`)
* **Extração Sem Perda (`Stream Copy`):** Prioriza a remuxagem direta dos fluxos de vídeo (`4K / 1080p / 720p`) e áudio (`AAC / Opus / MP3 320kbps`) sem re-encodificação desnecessária.
* **Gravação de Transmissões ao Vivo (`Live Stream`):** Utiliza transporte `HLS/MPEG-TS` resiliente a quedas de pacote, garantindo que a interrupção manual pelo operador finalize o cabeçalho MP4 sem corromper o arquivo gravado.

### 3.2. Calibração de Transcodificação (`media_optimizer.py`)
Para evitar a degradação causada pelos algoritmos de recompressão das redes sociais, cada perfil aplica parâmetros estritos de codificação:

* **Padrão Cromático:** `-color_primaries bt709 -color_trc bt709 -colorspace bt709` com matriz `yuv420p` (previne alteração de contraste e saturação entre desktop e dispositivos móveis).
* **Psico-Visual & Nitidez:** `-profile:v high -level:v 4.2 -preset slow -x264-params "aq-mode=3:deblock=-1:-1:rc-lookahead=50"` (preserva detalhes em áreas escuras e evita suavização excessiva de texturas).
* **Streaming Instantâneo:** `-movflags +faststart` (posiciona o átomo `moov` no início do contêiner MP4).

| Perfil de Saída | Resolução Máxima | Controle de Taxa | Áudio |
| :--- | :--- | :--- | :--- |
| **TikTok Anti-Compressão** | `1080p` (Lanczos) | `CRF 19` • `VBV Max 6.5 Mbps` | `AAC 192 kbps / 48 kHz` |
| **Instagram Reels / Feed** | `1080p` (Lanczos) | `CRF 20` • `VBV Max 5.5 Mbps` | `AAC 192 kbps / 48 kHz` |
| **X (Twitter) & Discord** | `1080p` (Lanczos) | `CRF 21` • `VBV Max 5.0 Mbps` | `AAC 160 kbps / 48 kHz` |
| **YouTube Master** | Nativa (até `4K`) | `CRF 17` (Transparente) | `AAC 320 kbps / 48 kHz` |
| **WhatsApp Otimizado** | `720p` (Lanczos) | `CRF 24` • `VBV Max 2.2 Mbps` | `AAC 128 kbps / 44.1 kHz` |

---

## 4. Modelo de Segurança e Licenciamento (`licensing.py`)

* **Criptografia Assimétrica (`Ed25519`):** O binário distribuído contém exclusivamente a **Chave Pública** de verificação. A **Chave Privada** permanece isolada fora do repositório público, tornando matematicamente inviável a geração não autorizada de licenças a partir da engenharia reversa do executável.
* **Vinculação de Hardware (`HWID`):** Após a validação da assinatura digital, o token de licença é persistido localmente atrelado ao identificador único da máquina (`SHA-256`).

---

## 5. Atualização Automática Over-The-Air (`updater.py`)

Na inicialização, o cliente consulta de forma não-bloqueante o endpoint oficial de lançamentos da **AKASO IA**. Caso uma versão semântica superior (`SemVer`) seja detectada, o usuário pode autorizar a atualização em um clique — o sistema realiza o download do novo binário, aplica a substituição atômica em segundo plano e reinicia o aplicativo preservando licenças e preferências.

---

*Copyright © AKASO IA. Todos os direitos reservados.*
