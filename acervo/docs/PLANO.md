# Acervo: plano do produto, arquitetura e sprints

> App Android para catalogar a coleção física de **DVD, Blu-ray, 4K UHD e jogos**, com identificação por foto (IA), dados do TMDB e do IGDB, estante visual, lista de desejos e onde comprar.
>
> Status: **planejamento** · Versão do plano: 1.0 · Data: 01/12/2026

---

## 1. O problema

Na loja (física ou online), não dá para saber com certeza se um filme ou jogo já está na coleção. Resultado: compras repetidas.

**O trabalho principal do app:** responder em **menos de 5 segundos**, com a câmera, à pergunta **"eu já tenho isso?"**, mesmo **sem internet** dentro da loja.

Objetivos secundários:
- cadastrar a coleção rápido, com a foto de uma capa ou de várias lombadas de uma vez;
- mostrar a coleção como uma estante bonita;
- saber quantos itens existem, quantos foram assistidos e quais estão repetidos;
- sugerir o filme do dia;
- explorar sagas e montar a lista de desejos com links de compra.

---

## 2. Escopo funcional

### 2.1 Funcionalidades

| # | Funcionalidade | Detalhe | Sprint |
|---|---|---|---|
| F1 | **"Já tenho?" pela câmera** | Foto da capa, IA identifica, compara com o acervo local, mostra o veredito: *Você já tem* (com formato e edição) / *Tem em outro formato* / *Não tem* | S2 |
| F2 | **Código de barras** | Leitura do EAN/UPC na hora, sem IA e sem internet, se o item já foi cadastrado com código | S2 |
| F3 | **Cadastro por foto da capa** | IA identifica, busca TMDB/IGDB, preenche os dados, você confirma com 1 toque | S2 |
| F4 | **Cadastro em lote por lombada** | Foto de uma prateleira, a IA lista todas as lombadas, você revisa e confirma em lote | S4 |
| F5 | **Busca e filtros** | Por nome (inclusive título original e alternativo, tolerante a erro de digitação), tipo (filme, série, jogo), formato (DVD, Blu-ray, 4K, Steelbook, jogo por plataforma), gênero, ano, assistido | S3 |
| F6 | **Edições especiais e box** | Steelbook, edição de colecionador, box com vários discos/títulos, versão estendida, edição de aniversário, mídia de outra região | S4 |
| F7 | **Repetidos** | Detecção automática (mesmo título e formato) e tela "Repetidos" para decidir o que fazer (trocar, vender) | S4 |
| F8 | **Estante** | Lombadas com a cor da capa, tocar para puxar da estante; alternar entre estante e grade de capas | S3 |
| F9 | **Assistido / jogado** | Marcar com data; contadores e percentuais | S5 |
| F10 | **Sugestão do dia** | Um filme não assistido da coleção, escolhido por dia, com notificação opcional | S5 |
| F11 | **Estatísticas** | Total, por formato, por gênero, assistidos x não assistidos, valor investido (opcional) | S5 |
| F12 | **Sagas** | Coleções do TMDB / franquias do IGDB: o que você tem, o que falta, e mandar o que falta para a lista de desejos | S6 |
| F13 | **Lista de desejos** | Com formato desejado, prioridade e preço-alvo | S6 |
| F14 | **Onde comprar** | Links para Amazon, Mercado Livre, Magalu, Shopee, Americanas etc.; preço quando a loja oferecer API; "onde assistir" no streaming | S7 |
| F15 | **Backup e exportação** | Backup na nuvem, exportar CSV/JSON | S8 |

### 2.2 Fora do MVP (backlog futuro)
- Alerta de queda de preço da lista de desejos.
- Empréstimos ("emprestei para o João").
- Compartilhar a estante com amigos.
- Versão iOS.

---

## 3. Decisões de tecnologia

### 3.1 App Android
| Camada | Escolha | Por quê |
|---|---|---|
| Linguagem / UI | **Kotlin + Jetpack Compose** (Material 3 com tema próprio) | Nativo Android, melhor desempenho de animação (estante, transições de elementos compartilhados) e acesso direto à câmera |
| Arquitetura | MVVM + Clean (camadas `ui` / `domain` / `data`), módulos por funcionalidade | Testável, cresce sem virar bagunça |
| Banco local | **Room (SQLite) + FTS4** | **Offline-first**: a pergunta "já tenho?" precisa funcionar sem sinal dentro da loja |
| Câmera | **CameraX** | Captura estável, foco automático e controle de flash |
| Visão no aparelho | **ML Kit**: leitura de código de barras e de texto (OCR) | Grátis, sem internet, instantâneo; usado antes de chamar a IA |
| Rede | Retrofit + OkHttp + kotlinx.serialization | Padrão de mercado |
| Imagens | Coil 3 + Palette API | Cache de capas e cor dominante para pintar as lombadas |
| Injeção de dependência | Hilt | Padrão do Android |
| Tarefas em segundo plano | WorkManager | Sincronização, backup, sugestão do dia |
| Testes | JUnit5, Turbine, Robolectric, Compose UI Test, Paparazzi (screenshot) | Ver seção 9 |

### 3.2 Backend leve (proxy de APIs)
As chaves do Claude, do TMDB e do IGDB **não podem ficar dentro do APK**: qualquer pessoa extrai. Por isso há um proxy pequeno:

- **Cloudflare Workers (TypeScript)** com o SDK oficial `@anthropic-ai/sdk`.
- Endpoints: `POST /identify` (IA), `GET /tmdb/*`, `POST /igdb/*`, `GET /offers` (preços).
- Cache de respostas do TMDB/IGDB (KV), limite de chamadas por aparelho e autenticação simples por token do app.
- Custo esperado: **plano gratuito** do Workers cobre uso pessoal.

### 3.3 Sincronização / backup
- Fase 1 (S8): backup em arquivo JSON no **Google Drive** (pasta do app) + exportação CSV.
- Fase 2 (futuro, se quiser vários aparelhos): Supabase (Postgres + login).

---

## 4. APIs externas

### 4.1 Filmes e séries: **TMDB**
- Busca (`/search/multi`), detalhes, imagens (pôster em alta), gêneros, idioma `pt-BR`.
- **Sagas:** `belongs_to_collection` + `/collection/{id}` dá todos os filmes da saga.
- **Onde assistir:** `/movie/{id}/watch/providers` (Brasil).
- Exigência: mostrar a atribuição do TMDB na tela "Sobre".

### 4.2 Jogos: **IGDB** (principal) + **TheGamesDB** (complemento)
O RAWG não tem capa de caixa. As alternativas avaliadas:

| API | Capa de caixa? | Pontos fortes | Pontos fracos |
|---|---|---|---|
| **IGDB** (da Twitch) ✅ escolhida | **Sim**: endpoint `covers`, imagem montada pelo `image_id` em vários tamanhos | Maior base de jogos, plataformas, **franquias e coleções** (sagas de jogos), nomes alternativos/regionais, gratuita | Exige conta de desenvolvedor Twitch (Client ID + token OAuth); uso comercial precisa de acordo |
| **TheGamesDB** ✅ complemento | **Sim, frente e verso da caixa, por plataforma** | Imagens de caixa física, ótimo para a estante | Base comunitária, cobertura irregular; exige chave |
| SteamGridDB | Artes de grade (não é a caixa física) | Artes bonitas | Mais focado em PC/Steam |
| RAWG | Não (só imagem de fundo) | – | Descartada para capas |

**Decisão:** IGDB para dados, capa e franquias; TheGamesDB como fonte da **capa física por plataforma** (ex.: a capa do PS4 é diferente da do Switch), quando existir.

### 4.3 IA de identificação: **Claude (Anthropic) com visão**
- Modelo: `claude-opus-5-5`, esforço `low` (tarefa de extração rápida), **saída estruturada em JSON** (`output_config.format`) e fallback do servidor habilitado (`fallbacks: "default"`) para recusas.
- Chamado **somente pelo proxy**, nunca direto do app.
- Estimativa de custo: **~US$ 0,02–0,04 por foto** (imagem + prompt + resposta). Será medido de verdade na S2.
  - Se ficar caro no cadastro em lote, uma opção é o Claude Haiku 5.5 (bem mais barato). **Essa troca é decisão sua**, depois de compararmos a precisão nas fotos reais.

Exemplo do JSON que a IA devolve:
```json
{
  "items": [
    {
      "kind": "movie",
      "title": "O Senhor dos Anéis: A Sociedade do Anel",
      "original_title": "The Lord of the Rings: The Fellowship of the Ring",
      "year": 2001,
      "media_format": "bluray",
      "edition": "Versão Estendida",
      "is_box": false,
      "box_contents": [],
      "platform": null,
      "barcode": null,
      "confidence": 0.93
    }
  ]
}
```

### 4.4 Lojas (onde comprar)
| Loja | Como |
|---|---|
| Mercado Livre | API de busca para preço e link (validar regras atuais de autenticação na S7) |
| Amazon.com.br | Link de busca; preço via Product Advertising API só se você tiver conta de afiliado |
| Magalu, Americanas, Shopee, Submarino, Saraiva-similares | Links de busca prontos (deep link abre o app da loja, se instalado) |
| Streaming | TMDB watch providers (Netflix, Prime, Max etc.) |

---

## 5. Arquitetura

```
┌─────────────────────────── APP ANDROID (offline-first) ───────────────────────────┐
│                                                                                   │
│  Compose UI ── ViewModels ── Casos de uso ── Repositórios                         │
│       │                                        │            │                     │
│   CameraX ── ML Kit (código de barras, OCR)    │      Room + FTS (acervo local)   │
│                                                │                                  │
└────────────────────────────────────────────────┼──────────────────────────────────┘
                                                 │ HTTPS (token do app)
                                    ┌────────────▼────────────┐
                                    │  Proxy Cloudflare Worker │  cache KV, limite de uso
                                    └──┬──────┬──────┬──────┬──┘
                                       │      │      │      │
                                   Claude   TMDB   IGDB   Lojas
                                  (visão)          TheGamesDB
```

### 5.1 Fluxo "Já tenho?" (o mais importante)

```
Foto / câmera aberta
   │
   ├─ 1. ML Kit lê código de barras? ── sim ──► busca no Room ── achou ──► VEREDITO (≈0,3 s, sem internet)
   │                                                     └─ não achou ─┐
   ├─ 2. OCR no aparelho → busca textual FTS no Room ─ alta confiança ─► VEREDITO (sem internet)
   │                                                     └─ dúvida ────┤
   └─ 3. Online: /identify (Claude) → título, formato, edição ─────────┘
                │
                ▼
        Match no acervo: TMDB/IGDB id → título normalizado → similaridade
                │
                ▼
  ✅ Você já tem (Blu-ray, Steelbook)   ⚠️ Tem em outro formato (DVD)   ❌ Não tem → [Adicionar] [Lista de desejos]
```

Sem internet e sem código de barras conhecido, o app usa só o OCR. Se mesmo assim houver dúvida, mostra os candidatos mais parecidos.

### 5.2 Modelo de dados (Room)

```
Title            (obra: filme, série ou jogo)
  id, kind, tmdbId?, igdbId?, title, originalTitle, altTitles[], year,
  genres[], overview, posterUrl, backdropUrl, collectionId?, runtime, rating

Item             (cópia física que você tem; um Title pode ter vários Items)
  id, titleId, format (DVD|BLURAY|UHD4K|BLURAY3D|GAME), platform?,
  edition (STANDARD|STEELBOOK|COLLECTOR|EXTENDED|ANNIVERSARY|OTHER), editionNote,
  boxId?, region?, barcode?, discCount, condition, purchasePrice?, purchaseDate?,
  coverPhotoPath?, createdAt

Box              (box/coleção física que contém vários títulos)
  id, name, format, barcode?, coverPhotoPath?

WatchLog         (assistido/jogado)
  id, titleId, date, rating?, note?

WishItem         (lista de desejos)
  id, titleId, desiredFormat, priority, targetPrice?, addedAt

Collection       (saga do TMDB / franquia do IGDB, em cache)
  id, source, name, partsJson
```

**Regra de repetidos:** dois `Item` com o mesmo `titleId` e o mesmo `format` = repetido. Mesmo título em formatos diferentes (DVD e Blu-ray) aparece como "upgrade", não como erro. Um título dentro de um box e também avulso aparece como "repetido via box".

---

## 6. Direção visual (premium)

**Conceito: "A sala de projeção."** A coleção é uma estante de madeira escura, iluminada pela luz quente de um projetor. A estética vem do próprio mundo das mídias físicas: lombadas, estojos e selos de locadora.

| Token | Cor | Uso |
|---|---|---|
| Nogueira | `#1F1511` | Fundo (madeira da estante, não preto puro) |
| Veludo | `#4A1621` | Superfícies, cartões, cortina |
| Luz de projetor | `#F4B942` | Destaque, foco, botões principais |
| Papel de ingresso | `#EFE6D6` | Texto principal |
| Azul Blu-ray | `#1C64D1` | Marca de formato Blu-ray |
| Prata UHD | `#B8BCC4` | Marca de 4K e Steelbook |

**Tipografia**
- Títulos e lombadas: **Big Shoulders Display**, condensada, no espírito do letreiro de cinema; cabe na vertical das lombadas.
- Texto: **Instrument Sans**.
- Dados (código de barras, ano, contadores): **IBM Plex Mono**.

**Assinatura (o que vai ser lembrado):** a **estante viva**.
- Cada lombada é desenhada com a cor dominante da capa e com a faixa real do formato: topo azul no Blu-ray, preto com faixa prata no 4K, vermelho no Switch, azul no PlayStation. Dá para identificar o formato só de olhar, como numa estante de verdade.
- Ao tocar numa lombada, o estojo **desliza para fora e gira em 3D** mostrando a capa, e então abre os detalhes (transição de elemento compartilhado).

**O veredito da câmera:** tela cheia com um **selo carimbado**, como etiqueta de locadora: "VOCÊ JÁ TEM", "OUTRO FORMATO" ou "NÃO TEM". Vem com uma vibração diferente para cada caso, para dar para entender sem nem olhar direito.

**Qualidade mínima:** contraste AA, alvos de toque ≥ 48dp, suporte a "reduzir animações" do sistema e leitores de tela (TalkBack) nas lombadas.

---

## 7. Sprints e entregas

Sprints de **2 semanas** (a S0 tem 1 semana). Total estimado: **~17 semanas**. Cada sprint termina com um **APK instalável** e uma demonstração.

### Sprint 0: Fundação (1 semana)
- Projeto Android (Kotlin, Compose, Hilt, Room), estrutura de módulos.
- CI no GitHub Actions: build, lint, testes e APK de debug como artefato.
- Tema e tokens de design (cores, tipografia, espaçamentos).
- Contas e chaves: TMDB, Twitch/IGDB, TheGamesDB, Anthropic.
- Proxy (Cloudflare Worker) com rota de saúde e TMDB funcionando.

**Entrega:** app abre com o tema próprio; CI verde; proxy no ar.

### Sprint 1: Núcleo do acervo
- Banco Room: `Title`, `Item`, `Box`.
- Busca manual por nome no TMDB (filmes e séries) e no IGDB (jogos), via proxy.
- Cadastro: escolher formato, edição, plataforma.
- Tela de detalhes (capa, sinopse, gêneros, suas cópias).
- Lista simples da coleção + contador total.

**Entrega:** dá para cadastrar filmes e jogos pelo nome e ver a coleção.

### Sprint 2: IA e "Já tenho?" ⭐ MVP
- CameraX + ML Kit (código de barras + OCR).
- Proxy `/identify` com Claude visão e saída JSON estruturada.
- Motor de match (barcode → id externo → nome normalizado → similaridade).
- Tela de veredito com selo carimbado e vibração.
- Cadastro rápido pela foto da capa (1 toque para confirmar).
- Medir precisão e custo real em 50 capas da sua coleção.

**Entrega (MVP usável):** na loja, aponta a câmera e o app diz se você já tem. Cadastrar pela foto da capa.

### Sprint 3: A estante
- Estante com lombadas (cor dominante + faixa do formato), rolagem por prateleiras.
- Animação de puxar e girar o estojo + transição para detalhes.
- Alternância entre estante e grade de capas.
- Busca por nome offline (FTS, com título original/alternativo e tolerância a erro).
- Filtros: tipo, formato, plataforma, gênero, ano. Ordenação.

**Entrega:** a coleção como estante premium, com busca e filtros.

### Sprint 4: Lote, edições, box e repetidos
- Foto da prateleira com várias lombadas → lista de itens identificados → revisão e confirmação em lote.
- Edições especiais (Steelbook, colecionador, estendida etc.) e box com vários títulos.
- Detecção de repetidos + tela "Repetidos" + aviso na hora do cadastro.

**Entrega:** cadastrar uma prateleira inteira numa foto; boxes e edições certos; repetidos encontrados.

### Sprint 5: Assistidos, sugestão do dia e estatísticas
- Marcar assistido/jogado (com data e nota).
- Sugestão do dia (não assistido, uma escolha fixa por dia, variando gênero), cartão na home + notificação opcional.
- Painel de estatísticas: totais, por formato, por gênero, assistidos x não.

**Entrega:** home com a sugestão do dia e números da coleção.

### Sprint 6: Sagas e lista de desejos
- Tela de saga (TMDB collections / IGDB franchises): o que tem, o que falta.
- Seleção múltipla do que falta para a lista de desejos.
- Lista de desejos: formato desejado, prioridade, preço-alvo.
- Na câmera, itens da lista de desejos aparecem com destaque ("Está na sua lista!").

**Entrega:** completar sagas e montar a lista de desejos.

### Sprint 7: Onde comprar
- Na lista de desejos: botões das lojas (deep links) + preço do Mercado Livre quando disponível.
- "Onde assistir" (streaming) nos detalhes.
- Compartilhar a lista de desejos (texto/imagem).

**Entrega:** da lista de desejos direto para a loja.

### Sprint 8: Backup, polimento e lançamento
- Backup automático no Google Drive + exportar/importar CSV e JSON.
- Revisão de acessibilidade, desempenho (estante com mais de 2.000 itens), modo sem internet.
- Ícone, tela de abertura, tela "Sobre" com atribuições (TMDB, IGDB).
- Publicação no **teste interno da Play Store**.

**Entrega:** versão 1.0 instalada pela Play Store, com backup.

### Resumo do cronograma

| Sprint | Semanas | Entrega |
|---|---|---|
| S0 | 1 | Fundação, CI e proxy |
| S1 | 2–3 | Cadastro manual e coleção |
| **S2** | **4–5** | **"Já tenho?" com IA (MVP)** |
| S3 | 6–7 | Estante, busca e filtros |
| S4 | 8–9 | Lote por lombada, edições, box e repetidos |
| S5 | 10–11 | Assistidos, sugestão do dia e estatísticas |
| S6 | 12–13 | Sagas e lista de desejos |
| S7 | 14–15 | Onde comprar |
| S8 | 16–17 | Backup, polimento e Play Store |

---

## 8. Riscos e mitigação

| Risco | Impacto | Mitigação |
|---|---|---|
| IA erra em lombada fina ou em foto escura | Cadastro errado | Revisão antes de salvar; mostrar alternativas; flash automático; medir precisão na S2 |
| Sem internet na loja | "Já tenho?" falha | Código de barras + OCR + busca local funcionam offline |
| Custo da IA no cadastro em lote | Conta maior | Cache por foto; OCR no aparelho primeiro; avaliar modelo mais barato (decisão sua) |
| Edições brasileiras pouco cobertas no TMDB/IGDB | Dados incompletos | Campo livre de edição + foto real da sua capa |
| Termos do IGDB/TMDB para uso comercial | Bloqueio se o app for vendido | Uso pessoal está ok; revisar termos antes de qualquer publicação aberta |
| Lojas sem API de preço | Sem preço na tela | Deep links de busca sempre funcionam |

---

## 9. Qualidade e testes
- **Unitários:** motor de match, regra de repetidos, sugestão do dia, normalização de títulos.
- **Integração:** Room (migrações), proxy com respostas gravadas do TMDB/IGDB/Claude.
- **UI:** Compose UI Test nos fluxos principais; Paparazzi para capturas de tela da estante e do veredito.
- **Conjunto de avaliação da IA:** ~100 fotos reais (capas e lombadas, boas e ruins), com a resposta certa, para medir a precisão a cada mudança de prompt ou de modelo.
- Revisão de código a cada sprint.

---

## 10. O que preciso de você para começar a S0
1. **Repositório:** criar um repositório vazio no GitHub (sugestão: `acervo-app`), porque esta sessão não tem permissão para criar repositórios. Assim que existir, eu conecto e subo tudo.
2. **Chaves de API** (eu explico o passo a passo de cada uma): TMDB, Twitch Developer (IGDB), TheGamesDB, Anthropic.
3. **Conta Cloudflare** (gratuita) para o proxy.
4. Fotos de ~50 capas e algumas prateleiras da sua coleção, para calibrar a IA na S2.
