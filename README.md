# SciForesight Releases

Repositório público oficial de distribuição dos instaladores desktop (`.msi`) e arquivos de verificação de integridade (`SHA-256`) do **SciForesight** — plataforma de inteligência científica e tecnológica, bibliometria avançada, mapeamento da ciência (*science mapping*), redes bimodais, taxonomias assistidas por IA, busca semântica e redação científica em Quarto (`.qmd`).

> **English summary:** Official public distribution repository for **SciForesight** Windows desktop installers (`.msi`) and SHA-256 checksums. SciForesight is a local-first, AI-assisted platform for **bibliometrics, scientometrics, technology foresight, Scopus & Web of Science ingestion, deduplication, author/entity disambiguation, citation/co-citation/bibliographic coupling networks, bimodal (two-mode) graphs, BYOK LLM taxonomies, local semantic search, and Quarto (`.qmd`) manuscript governance**, powered by **DuckDB** and **Julia**.

- **Portal e documentação:** [sciforesight.com](https://sciforesight.com)
- **Guia de uso (PT/EN):** [sciforesight.com/guide](https://sciforesight.com/guide)
- **Solicitar licença de avaliação:** [sciforesight.com/dashboard](https://sciforesight.com/dashboard)

---

## Última versão

| Campo | Valor |
| :--- | :--- |
| **Versão** | [`v0.1.8`](https://github.com/jefferds/sciforesight-releases/releases/tag/v0.1.8) *(25/11/2026)* |
| **Instalador (Windows x64)** | [`SciForesight-Setup-0.1.8.msi`](https://github.com/jefferds/sciforesight-releases/releases/download/v0.1.8/SciForesight-Setup-0.1.8.msi) *(288,9 MB)* |
| **Arquivo de checksum** | [`SciForesight-Setup-0.1.8.msi.sha256`](https://github.com/jefferds/sciforesight-releases/releases/download/v0.1.8/SciForesight-Setup-0.1.8.msi.sha256) |
| **SHA-256** | `ada6978623f8903276b3ce5bf3fa39d2498343ef46f1efc67d7483a2f4072bb7` |

### Destaques da `v0.1.8`
- **Módulo Escrever (Ciclo Write):** 7 fases editoriais sequenciais (incluindo *Fase 7 · Carga cognitiva*), convergência aprimorada, validação estrita de citações contra `.bib` e destaques do snapshot, pausa/cancelamento limpo e exibição do modelo de IA congelado por execução.
- **Análise de Redes e Bimodal:** refinamento determinístico de clusters com preservação do mapa mental (6 modos + compactação periférica adaptativa + heatmap de deslocamento P95) e persistência de layouts no DuckDB (`project_graph_settings`).
- **Desempenho e Síntese:** cache persistente de visões analíticas (`project_view_cache`), boot mais rápido no Julia com carregamento sob demanda e controle automático de memória/threads no DuckDB.
- **Serviços de IA (BYOK):** categorização incremental por padrão, preservação de nomes livres de dimensões e catálogo de modelos atualizado (Google Gemini, Anthropic Claude, OpenAI, DeepSeek e Voyage AI).

---

## Principais recursos / Key Capabilities

- **Ingestão e Saneamento:** importação de exportações do **Scopus** e **Web of Science (WoS)**, deduplicação por DOI/título e desambiguação de autores e afiliações em banco **DuckDB** local.
- **Análise Bibliométrica & Mapeamento da Ciência:** métricas GCS, LCS, L-CNCI e CAGR; redes de coautoria, cocitação, acoplamento bibliográfico, coocorrência de termos, mapeamento historiográfico e rede de similaridade semântica entre artigos.
- **Análise Bimodal (Two-Mode):** matrizes e grafos bipartidos (*Autor × Palavra-chave*, *Instituição × Dimensão IA*) com escores HITS (hubs e autoridades), partição espectral e legendas editáveis.
- **Serviços de IA (BYOK) e Busca Semântica:** extração de evidências, taxonomias hierárquicas (semântica, lexical ou LLM estruturado), classificação multirrótulo *human-in-the-loop*, busca semântica offline (Transformer local) e análise contextual de polissemia/deriva conceitual.
- **Módulo Escrever (Ciclo Write):** redação e revisão de manuscritos **Quarto (`.qmd`)** em 7 fases editoriais com motor local **Laya** + LLM BYOK, diffs atômicos e aprovação editorial humana obrigatória.
- **Exportação Aberta:** figuras em alta resolução (`SVG`, `PDF`, `PNG` 300 DPI), tabelas em `CSV` e `Markdown` e corpus em `BibTeX` (`.bib`).

---

## Requisitos de sistema

| Item | Mínimo | Recomendado |
| :--- | :--- | :--- |
| **Sistema operacional** | Windows 10 (64 bits) | Windows 11 (64 bits) |
| **Julia** | **1.12.x** *(exigida)* | Instalado pelo Juliaup no canal `1.12` |
| **Memória RAM** | 8 GB | 16 GB+ para corpora acima de 50 mil registros |
| **Espaço em disco** | 5 GB livres | 10 GB livres |
| **Processador** | x86-64 de 4 núcleos | 8 núcleos |

> [!IMPORTANT]
> **Versão do Julia:** o SciForesight exige exclusivamente **Julia `1.12.x`** no Windows. Versões `1.11` ou anteriores e `1.13+` são recusadas pelo aplicativo (a linha `1.13` apresenta travamentos de escalonamento no `libuv` no Windows).

### 1. Instalar e fixar o Julia `1.12.x`

No PowerShell:

```powershell
winget install julia -s msstore
juliaup add 1.12
juliaup default 1.12
```

### 2. Verificar a integridade do instalador

Antes de executar o `.msi`, confira o hash SHA-256 no PowerShell:

```powershell
Get-FileHash .\SciForesight-Setup-0.1.8.msi -Algorithm SHA256
```

O valor retornado deve coincidir exatamente com `ada6978623f8903276b3ce5bf3fa39d2498343ef46f1efc67d7483a2f4072bb7`.

### 3. Aviso do Microsoft Defender SmartScreen

O instalador ainda não possui assinatura digital de editor. Por isso, o Windows pode exibir *"O Windows protegeu o computador"* na primeira execução. Após confirmar o SHA-256 acima, você pode clicar em **Mais informações → Executar assim mesmo**, ou remover a marca de download antes de abrir:

```powershell
Unblock-File .\SciForesight-Setup-0.1.8.msi
```

---

## Componentes opcionais

Estes componentes não são obrigatórios para o uso padrão, mas habilitam recursos adicionais do **Módulo Escrever**:

| Componente | Finalidade | Instalação (PowerShell) |
| :--- | :--- | :--- |
| **Python 3.10–3.14** | Motor local **Laya (Sistema 1)** para triagem rápida e offline de completude de texto | `winget install -e --id Python.Python.3.12` |
| **Quarto CLI** | Compilação de manuscritos `.qmd` para PDF, HTML e Word (`.docx`) | `winget install -e --id Posit.Quarto` |

---

## Avaliação e licenciamento

- Sem licença instalada, o SciForesight inicia em **avaliação local de 30 dias** com todos os módulos ativos (`bibliometrics`, `bimodal`, `ai-service` e `write`).
- Para licenças assinadas (`.scifore-license` com assinatura criptográfica Ed25519 validada offline), solicite pelo portal em [sciforesight.com/dashboard](https://sciforesight.com/dashboard).

---

## Histórico de releases

| Versão | Data | Release |
| :--- | :--- | :--- |
| `v0.1.8` | 2026-11-25 | [Notas e downloads](https://github.com/jefferds/sciforesight-releases/releases/tag/v0.1.8) |
| `v0.1.7` | 2026-11-13 | [Notas e downloads](https://github.com/jefferds/sciforesight-releases/releases/tag/v0.1.7) |
| `v0.1.6` | 2026-10-06 | [Notas e downloads](https://github.com/jefferds/sciforesight-releases/releases/tag/v0.1.6) |
| `v0.1.5` | 2026-09-24 | [Notas e downloads](https://github.com/jefferds/sciforesight-releases/releases/tag/v0.1.5) |
| `v0.1.4` | 2026-09-17 | [Notas e downloads](https://github.com/jefferds/sciforesight-releases/releases/tag/v0.1.4) |
| `v0.1.3` | 2026-09-13 | [Notas e downloads](https://github.com/jefferds/sciforesight-releases/releases/tag/v0.1.3) |
| `v0.1.2` | 2026-09-11 | [Notas e downloads](https://github.com/jefferds/sciforesight-releases/releases/tag/v0.1.2) |
| `v0.1.1` | 2026-09-07 | [Notas e downloads](https://github.com/jefferds/sciforesight-releases/releases/tag/v0.1.1) |
| `v0.1.0` | 2026-08-30 | [Notas e downloads](https://github.com/jefferds/sciforesight-releases/releases/tag/v0.1.0) |

---

## Suporte

Consulte primeiro o guia de [Solução de problemas](https://sciforesight.com/guide/troubleshooting). Se o problema persistir, envie o trecho relevante dos logs locais (`%LOCALAPPDATA%\com.sciforesight.desktop\logs\`) pelo atendimento do portal.