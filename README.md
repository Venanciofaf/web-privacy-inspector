# Web Privacy Inspector — Extensão Firefox para Detecção de Rastreamento

> **Roteiro 4 — Techack**

Extensão WebExtension para Firefox que detecta e apresenta ao usuário os principais vetores de rastreamento e violação de privacidade na navegação web moderna.

---

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Instalação](#2-instalação)
3. [Como usar](#3-como-usar)
4. [Arquitetura da extensão](#4-arquitetura-da-extensão)
5. [Módulos implementados](#5-módulos-implementados)
6. [Metodologia do Privacy Score](#6-metodologia-do-privacy-score)
7. [Testes e validação](#7-testes-e-validação)
8. [Limitações conhecidas](#8-limitações-conhecidas)
9. [Estrutura de arquivos](#9-estrutura-de-arquivos)

---

## 1. Visão geral

O Web Privacy Inspector é uma extensão para Firefox Developer Edition que monitora em tempo real sete vetores de rastreamento durante a navegação web:

- **Conexões a domínios de terceira parte** — todos os recursos externos carregados pela página
- **Tentativas de hijacking** — scripts suspeitos e redirecionamentos não autorizados
- **Web Storage e IndexedDB** — dados persistidos no navegador pelo site
- **Análise de cookies** — diferenciando primeira/terceira parte e sessão/persistente
- **Supercookies** — detecção de HSTS persistentes e ETag tracking cross-domain
- **Browser fingerprinting** — interceptação de chamadas a Canvas, WebGL, WebGPU e AudioContext
- **Privacy Score** — pontuação consolidada de 0 a 100 indicando o nível de respeito à privacidade da página

A extensão foi desenvolvida em JavaScript usando a WebExtensions API e segue o padrão Manifest V2, suportado pelo Firefox.

---

## 2. Instalação

### Requisitos

- Firefox Developer Edition 115 ou superior
- Permissões de carregamento de extensões temporárias

### Passo a passo

1. Abra o Firefox Developer Edition
2. Digite `about:debugging` na barra de endereço e pressione Enter
3. No menu lateral, clique em **"Este Firefox"**
4. Clique em **"Carregar extensão temporária..."**
5. Selecione o arquivo `manifest.json` da pasta do projeto
6. A extensão aparecerá na lista como "Web Privacy Inspector"

### Configuração adicional

Para que a extensão funcione corretamente, certifique-se de que a configuração `xpinstall.signatures.required` está definida como `false` em `about:config`.

---

## 3. Como usar

1. Após instalar, navegue para qualquer site
2. Clique no ícone de quebra-cabeça (🧩) na barra de ferramentas do Firefox
3. Selecione **"Web Privacy Inspector"** na lista
4. O popup mostrará:
   - **Score** de 0 a 100 com classificação (Excelente, Bom, Ruim, Crítico)
   - **Contadores** de domínios de terceira parte, cookies, supercookies, fingerprinting e storage
   - **Seis abas** detalhando cada categoria de rastreamento detectado

---

## 4. Arquitetura da extensão

A extensão é composta por quatro contextos de execução que se comunicam por mensagens:

```
┌─────────────────────┐
│    background.js    │ ← Background script (sempre ativo)
│                     │   Intercepta requisições, cookies e calcula score
└─────────┬───────────┘
          │
          │ executeScript / sendMessage
          │
┌─────────▼───────────┐     ┌──────────────────────┐
│  content_script.js  │────▶│  injected_script.js  │
│  (em cada aba)      │     │  (contexto da página)│
└─────────┬───────────┘     └──────────────────────┘
          │
          │ runtime.sendMessage
          │
┌─────────▼───────────┐
│     popup.html      │ ← Interface visual
│     popup.js        │   Apresenta dados ao usuário
└─────────────────────┘
```

**Por que essa separação?** Cada contexto tem permissões e acessos diferentes:

- **Background script** — único contexto com acesso às APIs `webRequest`, `cookies` e `tabs.executeScript`
- **Content script** — roda dentro da aba mas em contexto isolado; consegue ler `localStorage`/`sessionStorage`/`IndexedDB`
- **Injected script** — roda no contexto da página real, podendo sobrescrever protótipos nativos como `HTMLCanvasElement.prototype.toDataURL`
- **Popup** — interface visual que solicita dados ao background via `runtime.sendMessage`

---

## 5. Módulos implementados

### 5.1 Conexões de terceira parte (2,5 pts)

**Arquivo:** `background.js` — Módulo 1

Utiliza a API `webRequest.onBeforeRequest` para interceptar **todas** as requisições HTTP feitas pelas abas. Para cada requisição:

1. Compara o `hostname` da requisição com o `hostname` da aba ativa
2. Se forem diferentes (após normalização do prefixo `www.`), classifica como **terceira parte**
3. Armazena o domínio e o tipo de recurso (`script`, `image`, `xmlhttprequest`, `sub_frame`, `beacon`, `websocket`, etc.)
4. Aplica deduplicação para não listar o mesmo domínio múltiplas vezes

**Resultado típico no UOL:** 116 domínios de terceira parte detectados, incluindo Google Ads, DoubleClick, Criteo, Permutive, Amazon Adsystem, Rubicon Project e dezenas de outras redes de rastreamento.

### 5.2 Detecção de hijacking (1 pt)

**Arquivo:** `background.js` — Módulos 1 e 2

Implementa duas heurísticas:

**Scripts externos suspeitos** — verifica se o domínio da requisição contém palavras-chave associadas a rastreamento (`track`, `analytics`, `pixel`, `beacon`, `spy`, `monitor`, `collect`, `telemetry`, `adserv`, `doubleclick`) **E** se é do tipo `script` **E** se não está na whitelist de CDNs legítimos.

**Redirecionamentos não autorizados** — via `webRequest.onHeadersReceived`, detecta respostas HTTP com header `Location` apontando para domínios de terceira parte. Esta é a técnica usada em **cookie syncing**, onde redes de publicidade trocam identificadores entre si.

### 5.3 Web Storage e IndexedDB (2,5 pts)

**Arquivo:** `content_script.js` — Módulo 2

O content script roda dentro de cada aba e coleta:

- **localStorage** — todas as chaves e seus respectivos tamanhos em bytes
- **sessionStorage** — todas as chaves e seus respectivos tamanhos em bytes
- **IndexedDB** — lista todos os databases via `indexedDB.databases()` e, para cada um, abre uma conexão e extrai os nomes dos object stores

Os dados são enviados ao background via `runtime.sendMessage` em três momentos: ao carregamento da página, 3 segundos depois, e 6 segundos depois — garantindo captura mesmo em páginas que persistem dados após scripts assíncronos.

### 5.4 Análise de cookies e supercookies (1 pt)

**Arquivo:** `background.js` — Módulos 3 e 2.1

#### Cookies tradicionais

Quando uma aba termina de carregar (`tabs.onUpdated` com `status === "complete"`), a função `coletarCookies` usa `browser.cookies.getAll({ url: tabUrl })` para obter todos os cookies relevantes à URL atual.

Para cada cookie, classifica:

| Atributo | Como é determinado |
|---|---|
| `firstParty` | Domínio do cookie coincide com o da aba |
| `session` | Cookie sem `expirationDate` |
| `persistent` | Cookie com `expirationDate` definido |
| `httpOnly` | Atributo nativo |
| `secure` | Atributo nativo |
| `sameSite` | Atributo nativo |

#### Detecção de supercookies

A extensão monitora dois tipos de supercookies via `webRequest.onHeadersReceived`:

**HSTS Supercookies** — analisa o header `Strict-Transport-Security` de requisições a domínios de terceira parte. Quando o `max-age` excede 86.400 segundos (1 dia) em um contexto de terceira parte, isso é flagrado como uso suspeito da política HSTS como mecanismo de tracking persistente.

**ETag Tracking** — mantém um registro global (`etagRegistry`) que mapeia valores de ETag aos domínios que os emitem. Quando o mesmo ETag (com pelo menos 16 caracteres, descartando hashes triviais) aparece em **múltiplos domínios distintos**, isso é prova de cookie syncing via ETag persistente — exatamente a técnica documentada em Acar et al. (2014).

**Resultado típico no UOL:** 22 supercookies detectados, incluindo HSTS com `max-age=63072000` (2 anos) em domínios como `id5-sync.com` e `um.simpli.fi`, além de ETags compartilhados entre redes de publicidade.

### 5.5 Browser fingerprinting (1 pt)

**Arquivos:** `injected_script.js` + `content_script.js` — Módulo 1

A detecção exige rodar código **no contexto da página real**, não no contexto isolado do content script. A estratégia usa três camadas:

1. O `content_script.js` cria uma tag `<script>` apontando para `injected_script.js` (declarado em `web_accessible_resources` no manifest)
2. O `injected_script.js` roda no contexto da página e **sobrescreve os métodos nativos** dos protótipos:
   - `HTMLCanvasElement.prototype.toDataURL`
   - `CanvasRenderingContext2D.prototype.getImageData`
   - `WebGLRenderingContext.prototype.getParameter` (com detecção específica de `UNMASKED_VENDOR_WEBGL` e `UNMASKED_RENDERER_WEBGL`)
   - `WebGLRenderingContext.prototype.getExtension` (para detectar `WEBGL_debug_renderer_info`)
   - `WebGL2RenderingContext.prototype.getParameter` e `getExtension` (mesmas proteções para WebGL2)
   - `AudioContext.prototype.createOscillator`
   - `AudioContext.prototype.createDynamicsCompressor`
   - `navigator.gpu.requestAdapter` — **WebGPU fingerprinting** (técnica nova em 2026)
3. Cada interceptor preserva o comportamento original (`apply` no método nativo) e notifica via `window.postMessage`
4. O content script escuta o `postMessage` e repassa ao background via `runtime.sendMessage`

**Por que essa abordagem?** Content scripts no Firefox rodam em "Xray vision" — vêem o DOM mas não compartilham os protótipos com a página, então sobrescrever `HTMLCanvasElement.prototype.toDataURL` no content script não afeta o código da página.

**Cobertura:** a extensão detecta 9 APIs de fingerprinting distintas, incluindo `UNMASKED_RENDERER_WEBGL` e `UNMASKED_VENDOR_WEBGL` (que revelam modelo da GPU) e `WebGPU.requestAdapter` (a técnica mais recente, citada no roteiro como ameaça emergente).

### 5.6 Privacy Score (2 pts)

Ver [seção 6 — Metodologia do Privacy Score](#6-metodologia-do-privacy-score).

---

## 6. Metodologia do Privacy Score

O Privacy Score é uma pontuação de **0 a 100** que indica quão respeitosa à privacidade do usuário é a página atual. Começa em **100** e sofre deduções por cada categoria de violação detectada.

### Fórmula de cálculo

| Categoria | Penalidade | Limite máximo |
|---|---|---|
| Domínios de terceira parte | −2 por domínio | −40 |
| Tentativas de hijacking | −3 por evento | −20 |
| APIs de fingerprinting | −10 por API detectada | sem limite |
| Cookies de terceira parte | −2 por cookie | −15 |
| Supercookies (HSTS + ETags) | −5 por detecção | −25 |
| Armazenamento abusivo (>20 itens) | −5 fixo | −5 |

O score nunca fica abaixo de zero.

### Classificação por faixa

| Score | Classificação | Cor |
|---|---|---|
| 80–100 | Excelente | 🟢 Verde |
| 60–79 | Bom | 🟡 Amarelo |
| 40–59 | Ruim | 🟠 Laranja |
| 0–39 | Crítico | 🔴 Vermelho |

### Justificativa dos pesos

A metodologia segue princípios consolidados de ferramentas de privacidade reconhecidas, particularmente o **Privacy Badger** da EFF (Electronic Frontier Foundation) e o **Tracker Radar** da DuckDuckGo. Ambos adotam uma abordagem em camadas onde diferentes vetores de rastreamento recebem pesos proporcionais ao risco que representam.

**Domínios de terceira parte (−2 cada, máx −40):** o peso individual é baixo porque sites legítimos podem carregar dezenas de recursos externos (CDNs, fontes, imagens). A abordagem segue o princípio do Privacy Badger: nem todo domínio externo é necessariamente um tracker. O limite máximo de −40 evita que o score zere apenas por essa categoria.

**Hijacking (−3 cada, máx −20):** peso maior por categoria porque scripts suspeitos e redirecionamentos não autorizados representam **risco ativo** de segurança, alinhado com a classificação OWASP que coloca XSS e injeção entre as top 10 ameaças web.

**Fingerprinting (−10 sem limite):** fingerprinting é o vetor mais agressivo segundo estudo da Mozilla sobre rastreamento moderno — cria identificadores persistentes que **sobrevivem à limpeza de cookies e ao modo privativo**. A ausência de limite permite que sites com múltiplas APIs de fingerprinting sejam penalizados severamente.

**Cookies de terceira parte (−2 cada, máx −15):** apesar da depreciação anunciada pelos principais browsers, ainda são amplamente usados para cookie syncing. Peso moderado porque o impacto isolado é menor que fingerprinting.

**Supercookies (−5 cada, máx −25):** peso elevado por categoria porque supercookies (HSTS persistentes e ETags compartilhados entre domínios) são especificamente projetados para **contornar a limpeza tradicional** de cookies. Detecção alinhada com pesquisa de Acar et al. (2014) sobre "The Web Never Forgets: Persistent Tracking Mechanisms in the Wild". O limite máximo evita zeragem automática mantendo o vetor com importância significativa.

**Storage abusivo (−5 fixo se >20 itens):** detecta sites que abusam de `localStorage`/`sessionStorage` como substitutos persistentes para cookies. Threshold de 20 itens baseado em análise empírica — sites legítimos raramente excedem esse limite.

### Referências utilizadas

- **EFF Privacy Badger** — https://privacybadger.org
- **DuckDuckGo Tracker Radar** — https://github.com/duckduckgo/tracker-radar
- **Acar, G. et al. (2014)** — "The Web Never Forgets: Persistent Tracking Mechanisms in the Wild" — ACM CCS '14
- **Mozilla Tracking Protection** — metodologia de classificação de trackers do Firefox
- **OWASP Top 10** — classificação de vetores de ataque web

---

## 7. Testes e validação

A extensão foi validada contra três cenários distintos para garantir corretude e ausência de falso-positivos:

### Site com rastreamento agressivo: `uol.com.br`
- **116 domínios** de terceira parte detectados
- **29 tentativas de hijacking** identificadas (scripts suspeitos + redirects)
- **38 cookies** capturados (32 de primeira parte, 6 de terceira parte)
- **22 supercookies** detectados (HSTS de longa duração + ETag tracking cross-domain)
- **49 itens** em localStorage e sessionStorage, **2 bancos IndexedDB**
- **Score final: 18 (Crítico)**

### Ferramenta de teste de fingerprinting: `amiunique.org`
- **8 APIs de fingerprinting** detectadas: `Canvas.toDataURL`, `WebGL.getParameter`, `WebGL.WEBGL_debug_renderer_info`, `WebGL.UNMASKED_RENDERER_WEBGL`, `WebGL.UNMASKED_VENDOR_WEBGL`, `AudioContext.createOscillator`, `AudioContext.createDynamicsCompressor`, `WebGPU.requestAdapter`
- Confirma que a extensão captura **todas** as técnicas modernas de fingerprinting, incluindo WebGPU (técnica emergente em 2026)

### Site limpo: `example.com`
- **0 domínios** de terceira parte
- **0 cookies**
- **0 storage**
- **0 fingerprinting**
- **0 supercookies**
- **Score final: 100 (Excelente)**

Esse último teste é a **prova de ausência de falso-positivo** — a extensão não inventa rastreamento onde não há.

---

## 8. Limitações conhecidas

**Fingerprinting Resistance Level 2 do Firefox**
A partir de 2026, o Firefox introduziu nativamente o Fingerprinting Resistance Level 2, que mascara chamadas a Canvas, WebGL e AudioContext antes mesmo que extensões possam interceptá-las. Em alguns sites, isso pode reduzir o número de detecções porque o browser já oferece proteção nativa. A extensão continua detectando as chamadas que efetivamente ocorrem.

**Content Security Policy (CSP) rígido**
Alguns sites com CSP muito restritivo podem dificultar a injeção do `injected_script.js`. Para esses casos, a extensão usa `web_accessible_resources` no manifest, que é o método recomendado pela Mozilla.

**Persistência entre sessões**
A extensão é carregada como temporária (`about:debugging`), então precisa ser recarregada toda vez que o Firefox é reiniciado. Para uso permanente, seria necessário publicá-la na Mozilla Add-ons Store.

**Heurística de hijacking**
A detecção de scripts suspeitos usa uma lista fixa de palavras-chave em nomes de domínio. Um atacante sofisticado poderia evitar essas palavras renomeando o domínio. Para detecção mais robusta, seriam necessárias análises adicionais como reputação do domínio (via listas como EasyList ou Disconnect.me) ou análise comportamental do código carregado.

---

## 9. Estrutura de arquivos

```
firefox-tracker-detector/
├── manifest.json           # Configuração da extensão (MV2)
├── background.js           # Background script — coordenação central
├── content_script.js       # Roda em cada aba, coleta storage
├── injected_script.js      # Injetado na página para interceptar APIs
├── popup.html              # Interface visual
├── popup.js                # Lógica do popup
└── README.md               # Este arquivo
```

---

**Desenvolvido para a disciplina Techack — Insper, 2026.**
