# HMI "Estoque por período" (TF2000) — design

Data: 2026-11-19 · Projeto: `Banco-de-Dados/CX9240_DataFlowInventory/` · Branch: `feat/cx9240-hmi-estoque-periodo`

> Toda a conversa desta feature será exportada para outro agente atualizar a
> documentação oficial do projeto (repositório `DataFlowInventory`). A
> implementação será executada por subagentes (Sonnet 5.5 ou Haiku conforme a
> tarefa), com revisão final por Opus 5.5.

## 1. Intenção e porquê

**Quem usa:** operadores e professores do protótipo Data Flow Inventory (SENAI).
**Para quê:** acompanhar o estoque das peças A/B/C **por período**, e entender
o que aconteceu nele (pedidos, entregas, erros), sem escrever SQL e sem sair do
ecossistema TwinCAT.

O historiador do CX9240 já grava tudo em SQLite (`/var/lib/dfi/historian.db`,
tabelas `estoque_hist` e `eventos_hist`, ver `docs/schema_sqlite.sql`) e o
pipeline foi validado de ponta a ponta com o sistema real em 19/09
(`docs/2026-09-19-hivemq-cx9240-integration-notes.md`). Falta uma forma de
**ler** esse histórico. Esta feature adiciona uma tela TwinCAT HMI (TF2000) que
consulta o banco através do PLC e mostra o resultado.

## 2. Objetivos, não-objetivos, anti-objetivos

**Objetivos**
- Escolher um período: atalhos **Última hora**, **Hoje**, **Últimos 7 dias**,
  ou **De/Até** personalizado, e um botão **Consultar**.
- **Gráfico de tendência** do estoque A, B e C no período (3 linhas).
- **Resumo**: estoque atual (ao vivo) e mínimo/máximo de cada peça no período.
- **Contagem de eventos** no período por peça e tipo (ex.: entregas de C, erros de A).
- **Tabela dos eventos** do período (mais recentes primeiro): horário, evento, peça, detalhe.
- Indicação clara de estado: consultando / concluído / erro (com o texto do erro)
  e aviso quando a lista de eventos foi truncada.

**Não-objetivos (fora desta entrega)**
- Login/perfis de usuário, edição ou exclusão de dados, exportar CSV,
  multilíngue, layout mobile, alarmes.
- Consulta SQL livre digitada pelo usuário.
- Reaproveitar a historização interna da TF2000 (`TcHmiSqliteHistorize` /
  `TcHmiTrendLineChart`).

**Anti-objetivos (falharia mesmo "funcionando")**
- A consulta **atrapalhar a gravação** do historiador (`FB_DfiDbWriter`):
  atrasar, bloquear, derrubar a conexão dele ou encher o buffer.
- Qualquer texto vindo da tela chegar ao SQL sem validação estrita.
- Duplicar os dados num segundo banco.
- Quebrar as suítes TcUnit existentes ou o fluxo de comissionamento atual.

## 3. Restrições

- **Alvo:** CX9240, Beckhoff RT Linux ARM64, TwinCAT 3.1.4026.x, PLC na porta 851.
- **Banco:** TF6420 (SQL Expert Mode) + SQLite, conexão `DfiDb` (`hDBID =
  gCfg.nDbId`). Já funcionando para escrita. SQLite em modo WAL, o que permite
  leitura concorrente com a escrita.
- **Leitura TF6420:** `FB_SQLCommandEvt.ExecuteDataReturn(pSQLCmd, cbSQLCmd,
  pSQLDBResult := ADR(fbResult))` seguido de `FB_SQLResultEvt.Read(nStartIndex,
  nRecordCount, pData, cbData, bWithVerifying, bDataRelease)`, ambos cíclicos,
  retornando TRUE ao terminar (inclusive com erro: checar `bError`). **A
  documentação não descreve as regras de mapeamento coluna→campo da struct**
  (tipo SQLite→tipo ST, tamanho de STRING, pack mode). Isso é risco aberto e
  vira a primeira tarefa do plano (ver §8).
- **HMI:** TF2000 HMI Server roda oficialmente no Beckhoff RT Linux ARM
  (`sudo apt install tf2000-hmi-server`). A engenharia (TE2000) fica no PC; a
  versão do framework do projeto HMI precisa ser compatível com a do servidor
  instalado no CX. A TF2000 precisa de licença própria no CX (trial de 7 dias
  serve para desenvolvimento e bancada).
- **Gráfico:** `TcHmiLineChart`, atributo *Line Graph Data*: array **2D**
  `ARRAY[1..nLinhas, 1..nPontos] OF <struct com membros x e y>`; os nomes dos
  membros `x`/`y` precisam bater exatamente (case-sensitive).
- **Limites conhecidos do PLC neste projeto:** `STRING` de funções padrão
  (`CONCAT`, `FB_FormatString`) até 255; arrays de tamanho fixo; arrays grandes
  **nunca** como variável local de método (já causou stack overflow, ver
  `508cf79`): ficam em GVL ou VAR de FB instanciado em GVL.
- **Relógio:** `ts_plc` é texto `'YYYY-MM-DD HH:MM:SS.mmm'` em hora local do
  PLC (`GVL_Dfi.fbNow`, `FB_LocalSystemTime`). Os limites do período têm que ser
  calculados no mesmo relógio (o do PLC), não no do navegador nem no
  `'now','localtime'` do SQLite, que podem divergir.
- **Execução:** plano consumido por subagentes Sonnet 5.5/Haiku; cada tarefa
  precisa ser autocontida. Revisão final por Opus 5.5.

## 4. Abordagens consideradas

| | Abordagem | Trade-off | Decisão |
|---|---|---|---|
| **A** | **O PLC faz a consulta, a HMI só mostra.** Novo FB no PLC recebe o período, monta e executa os `SELECT` pela TF6420 numa sessão própria, entrega arrays; a HMI liga gráfico/tabelas a eles via ADS. | + uma fonte de dados (o `historian.db`), reaproveita a conexão já validada, tudo em ST (o que o repositório e os alunos mantêm), testável com TcUnit. − mais código no PLC: máquina de estados assíncrona, arrays fixos, limite de 255 chars, mapeamento de struct da TF6420 a confirmar. | **Escolhida pelo usuário.** |
| B | Extensão C# do HMI Server lê o SQLite direto. | + PLC intocado, SQL sem limites. − outra linguagem/SDK para manter; suporte a extensões .NET no HMI Server Linux ARM não confirmado; mais uma peça de deploy. | Descartada. |
| C | Historização interna da TF2000 + `TcHmiTrendLineChart`. | + menos código. − banco separado, não vê o histórico anterior à instalação, não resolve eventos, não ajuda a consultar o `historian.db`. | Descartada antes da escolha. |

## 5. Design (decidido)

### 5.1 Visão geral

```
 Navegador ──HTTP──► TF2000 HMI Server (no CX9240) ──ADS──► PLC (porta 851)
                                                      │
   escreve GVL_Dfi.stQueryReq (período + gatilho)     │   FB_DfiQuery (nova)
   lê     GVL_Dfi.stQueryRes / aGrafico / aContagem / │   ├─ resolve período (relógio do PLC)
          aEventos / gDiag                            │   ├─ valida entrada
                                                      │   ├─ monta 4 SELECT (FB_DfiQuerySql)
                                                      │   └─ executa em sessão TF6420 própria
                                                      ▼
                                         historian.db (SQLite, WAL)  ◄── FB_DfiDbWriter (inalterado)
```

### 5.2 Contrato HMI ↔ PLC (símbolos em `GVL_Dfi`)

Comunicação por **símbolos + handshake**, não por métodos RPC (a consulta é
assíncrona e leva vários ciclos).

**Pedido** (escrito pela HMI):
- `stQueryReq.ePeriodo : E_DfiPeriodo` — `ULTIMA_HORA`, `HOJE`, `SETE_DIAS`, `PERSONALIZADO`.
- `stQueryReq.sDe`, `stQueryReq.sAte : STRING(19)` — `'YYYY-MM-DD HH:MM:SS'`,
  usados só em `PERSONALIZADO`.
- `stQueryReq.bConsultar : BOOL` — a consulta dispara na **borda de subida**.
  O PLC zera o gatilho ao aceitar o pedido (a HMI só precisa escrever TRUE).

**Resposta** (lida pela HMI):
- `stQueryRes.eEstado` (`OCIOSO`, `CONSULTANDO`, `CONCLUIDO`, `ERRO`),
  `bOcupado`, `sErro : STRING(255)`.
- `stQueryRes.sDeEfetivo`, `sAteEfetivo` (período realmente consultado, para exibir).
- `stQueryRes.nPontos`, `nBucketSeg` (largura de cada ponto do gráfico, em segundos).
- `stQueryRes.nMinA/B/C`, `nMaxA/B/C`, `nAmostras`.
- `stQueryRes.nEventos` (linhas na tabela), `nEventosTotal`, `bEventosTruncados`.
- `aGrafico : ARRAY[1..3, 1..241] OF ST_DfiPonto` (ponto inicial + até 240, ver §9.5) (`x : LREAL; y : LREAL`), linha 1 = A, 2 = B, 3 = C.
- `aContagem : ARRAY[1..32] OF ST_DfiContagem` (`sPeca`, `sEvento`, `nQtd`) + `stQueryRes.nContagens`.
- `aEventos : ARRAY[1..100] OF ST_DfiEventoLinha` (`sTs`, `sEvento`, `sPeca`, `sDetalhe`).
- **Estoque atual (ao vivo):** a HMI lê `GVL_Dfi.fbWriter.stUltimoGravado` direto.
  Não precisa de consulta.

Pedido novo enquanto `bOcupado = TRUE` é ignorado (a HMI desabilita o botão).

### 5.3 Resolução e validação do período (no PLC)

- Presets usam o relógio do PLC (`GVL_Dfi.fbNow.systemTime`):
  `ULTIMA_HORA` = agora − 1 h → agora; `HOJE` = hoje 00:00:00 → agora;
  `SETE_DIAS` = agora − 7 dias → agora.
- `PERSONALIZADO`: validação **estrita** antes de qualquer SQL: exatamente 19
  caracteres no formato `NNNN-NN-NN NN:NN:NN` (só dígitos, `-`, espaço, `:`),
  data/hora plausíveis, `De < Até`, intervalo máximo de **31 dias**. Falha →
  `eEstado = ERRO`, `sErro` legível (ex.: `'periodo invalido: De >= Ate'`), nenhum SQL executado.
- A conversão data↔texto e a aritmética de datas ficam em funções puras
  (testáveis com TcUnit, sem banco).

### 5.4 As consultas (4 aqui + o ponto inicial da §9.5)

Sempre com o período `[De, Até)` em texto no mesmo formato do `ts_plc`
(comparação lexicográfica vale porque o formato é fixo e zero-padded).

1. **Série do estoque (gráfico), reduzida a no máximo 240 pontos.**
   `nBucketSeg = max(60, teto(duração_s / 240))`. Para cada bucket, pega a
   **última** amostra (o estoque é um degrau, a média distorceria):
   ```sql
   SELECT CAST((julianday(ts_plc) - julianday('<De>')) * 1440.0 AS REAL),
          estoque_a, estoque_b, estoque_c
   FROM estoque_hist
   WHERE id IN (SELECT MAX(id) FROM estoque_hist
                WHERE ts_plc >= '<De>' AND ts_plc < '<Até>'
                GROUP BY CAST((julianday(ts_plc) - julianday('<De>')) * 86400.0 / <nBucketSeg> AS INTEGER))
   ORDER BY id LIMIT 240;
   ```
   `x` = minutos desde o início do período; `y` = estoque. Os pontos não
   usados do array recebem cópia do último ponto válido (o gráfico não desenha
   uma queda falsa a zero). Período sem dados → `nPontos = 0`, a HMI mostra
   "sem dados no período".
2. **Resumo (mín/máx/amostras).**
   `SELECT MIN(estoque_a), MIN(estoque_b), MIN(estoque_c), MAX(estoque_a), MAX(estoque_b), MAX(estoque_c), COUNT(*) FROM estoque_hist WHERE <período>;`
3. **Contagem de eventos.**
   `SELECT COALESCE(peca,'-'), evento, COUNT(*) FROM eventos_hist WHERE <período> GROUP BY peca, evento ORDER BY peca, evento LIMIT 32;`
   `nEventosTotal` = soma das contagens.
4. **Lista de eventos (100 mais recentes).**
   `SELECT ts_plc, evento, COALESCE(peca,''), COALESCE(detalhe,'') FROM eventos_hist WHERE <período> ORDER BY id DESC LIMIT 100;`
   `bEventosTruncados = nEventosTotal > nEventos`.

O texto exato do SQL pode mudar, desde que a semântica acima se mantenha.
Comandos maiores que 255 caracteres são montados como o `FB_DfiSqlBuilder` já faz
(montagem por bytes num buffer `STRING(511)` + `nCmdLen`).

### 5.5 `FB_DfiQuery` — execução

- Instância em `GVL_Dfi`, chamada no `MAIN` **depois** do `fbWriter`
  (só quando `gCfg.bValid`).
- **Sessão própria**: `FB_SQLDatabaseEvt` + `FB_SQLCommandEvt` + `FB_SQLResultEvt`
  próprios (FB_init `sNetID := ''`, `tTimeout := T#5S`), mesmo `hDBID`.
  Nunca usa as instâncias do `fbWriter`.
- Máquina de estados: `OCIOSO → VALIDAR → CONECTAR → (para cada uma das 4
  consultas: MONTAR → EXECUTAR → LER) → DESCONECTAR → CONCLUIDO`; qualquer
  falha → `ERRO` (texto via `ipTcResult.RequestEventText`, como no writer) →
  desconecta → `OCIOSO` no próximo pedido. Conecta por pedido e desconecta ao
  fim (consulta é rara; não segura sessão aberta).
- Leituras vão para arrays de resultado brutos (structs espelhando as colunas
  com o mapeamento confirmado na tarefa de spike) e depois são convertidas nos
  arrays de exibição (§5.2). Nenhum array grande como local de método.
- Seams de teste no mesmo padrão do writer: `METHOD PROTECTED DoConnect`,
  `DoExecute`, `DoRead`, sobrescritos por um `FB_DfiQuery_Fake` nos testes.
- **Diagnóstico** novo em `ST_DfiDiag`: `nConsultas`, `nConsultaErros`,
  `sUltimoErroConsulta`, `eConsultaEstado`.

### 5.6 Projeto HMI

- Novo projeto TwinCAT HMI dentro de `Banco-de-Dados/CX9240_DataFlowInventory/`
  (ex.: `TwinCAT HMI Project/DfiHmi/`), adicionado à solução `TwinCAT Project.sln`.
  Base de referência: `HMI-Supervisorio/ExemploSupervisório` e
  `Inacabados/HMI-Supervisorio/TwinCAT_BSD_CX5240` (publicação remota para CX).
- Extensão **ADS** apontando para o runtime local do CX (porta 851). Sem
  historização, sem extensão SQLite do HMI.
- **Uma view** ("Estoque por período"), textos em pt-BR:

```
┌ Estoque por período ─────────────────────────────────────────────┐
│ [Última hora] [Hoje] [7 dias]  De [__________] Até [__________]   │
│                                              [Consultar] ● status │
│ Período: 2026-11-19 08:00 → 2026-11-19 12:00 · 1 ponto = 60 s     │
│ ┌ gráfico A/B/C ─────────────────────────────┐ ┌ Resumo ─────────┐ │
│ │ 5 ┤──A──╮      ╭────                       │ │ Atual  A5 B5 C4 │ │
│ │ 4 ┤     ╰──────╯   ──B──                   │ │ Mín    A4 B4 C3 │ │
│ │ 3 ┤ ──C───────╮                            │ │ Máx    A5 B5 C5 │ │
│ │   └──────────────── minutos desde o início │ └─────────────────┘ │
│ └────────────────────────────────────────────┘                     │
│ ┌ Contagem ──────────┐ ┌ Eventos (100 mais recentes) ──────────────┐│
│ │ C entrega   12     │ │ 11:58:03 entrega  C                        ││
│ │ A erro       1     │ │ 11:57:40 pedido   C                        ││
│ └────────────────────┘ └────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────────────┘
```

- Botões de atalho escrevem `ePeriodo` + `bConsultar`. "Consultar" usa
  `PERSONALIZADO` com De/Até. Botões desabilitados enquanto `bOcupado`.
- Status: "Consultando…", "OK (n pontos, m eventos)", ou o `sErro` em vermelho;
  "mostrando 100 de N eventos" quando truncado; "sem dados no período".

### 5.7 Implantação e documentação

- No CX: `sudo apt install tf2000-hmi-server`, inicialização do servidor,
  licença trial TF2000, porta do HMI (1010 por padrão) liberada no firewall do
  CX. Publicação do projeto a partir do XAE no PC (porta de publicação 1020,
  como nos projetos HMI existentes).
- Atualizar `docs/comissionamento-rt-linux.md` (nova seção HMI),
  `docs/roteiro-testes-bancada.md` (cenários da tela) e o `README.md` da pasta.

## 6. Testes

- **TcUnit (sem banco):** resolução de presets, validação de período (casos
  válidos e inválidos, inclusive tentativas de injeção), cálculo de
  `nBucketSeg`, texto de cada um dos 4 SQL, conversão dos resultados brutos
  para os arrays de exibição (preenchimento da cauda, truncamento), e a máquina
  de estados do `FB_DfiQuery` via fake (sucesso, erro em cada etapa, pedido
  durante ocupado). Nenhuma suíte existente pode quebrar.
- **Bancada (CX real):** spike de mapeamento (§8); consulta de cada preset e de
  um período personalizado contra o `historian.db` real; consulta rodando
  **enquanto** o simulador/sistema publica (o `nRowsWritten` do writer continua
  subindo e `nBufferCount` não cresce); período sem dados; período inválido.

## 7. O que fica com o executor

- Layout fino, cores e estilo dos controles; formatação de rótulos do eixo X.
- Se a conversão do valor do `TcHmiDateTimeInput` para `'YYYY-MM-DD HH:MM:SS'`
  precisa de uma função JS/TS do HMI ou cabe numa binding com formatador.
- Texto exato do SQL e das mensagens de erro, respeitando §5.3–5.4.
- Nomes finais de tipos/variáveis, seguindo o prefixo `Dfi` e o estilo do projeto
  (nada de nomes de 1 letra como `r`, `s`, `st`: o usuário já precisou
  renomeá-los antes).

## 8. Riscos abertos (atacar primeiro)

1. **Mapeamento coluna→struct do `FB_SQLResultEvt.Read`** não documentado
   (INTEGER→`LINT`? REAL→`LREAL`? TEXT→`STRING(n)` com que tamanho e
   terminador? pack mode?). Primeira tarefa do plano: um spike na bancada com um
   `SELECT` pequeno, testando tipos e `bWithVerifying`, registrando o resultado
   no próprio plano antes de declarar as structs definitivas.
2. **TF2000 no RT Linux ARM64:** pacote disponível no feed do CX, versão
   compatível com a TE2000 do PC, licença trial. Confirmar antes de construir a tela.
3. Lição do projeto: **toda saída (VAR_OUTPUT) em chamada de método/FB é ligada
   com `=>`**. Apagar o argumento compila e descarta o resultado em silêncio.

## 9. Decisões complementares (após revisão do design)

Marcadas como **[decisão do Claude]**. Quem revisa este documento pode trocar
qualquer uma.

1. **Verificação é humana, em checkpoints.** Subagentes não abrem o XAE, não
   compilam, não rodam TcUnit e não tocam a bancada. Eles editam os arquivos
   `.TcPOU`/`.TcDUT`/`.TcGVL`/`.plcproj` direto no XML (GUID único por objeto,
   UTF-8 com BOM, CRLF, tabs), como foi feito no historiador inteiro. O plano tem
   tarefas **CHECKPOINT HUMANO**, onde o usuário faz Build/TcUnit/bancada no XAE e
   cola o resultado de volta, e a tarefa seguinte só começa depois disso. (Fluxo
   já usado no projeto, não é decisão nova.)
2. **[decisão do Claude] Fallback do mapeamento (§8.1).** As tarefas seguintes ao
   spike são planejadas assumindo `INTEGER→LINT`, `REAL→LREAL`,
   `TEXT→STRING(n)`, com `CAST` explícito em todo `SELECT`. Se o spike mostrar
   que isso não funciona, o fallback é **devolver todas as colunas como texto**
   (`CAST(... AS TEXT)`) e converter em ST. As structs de resultado bruto ficam
   isoladas em DUTs próprios, e só a conversão bruto→exibição as conhece, para
   que trocar o mapeamento mexa em poucos arquivos.
3. **[decisão do Claude] Proteção do writer.** A consulta só sai de `OCIOSO` se
   `fbWriter.eState <> ERROR` e `fbBuffer.nCount <= 16`. Caso contrário, responde
   `ERRO` com `'historiador ocupado, tente de novo'`. Na bancada, `nBufferCount`
   não pode crescer nem `nRowsWritten` parar durante uma consulta. Se isso
   falhar, a consulta passa a ler 1 resultado por vez com pausa entre etapas,
   antes de qualquer outra mudança.
4. **[decisão do Claude] "Atual" mostra o último valor recebido, não o último
   gravado.** O MAIN publica o último estoque recebido via MQTT e a validade
   dele em `GVL_Dfi` (hoje são locais do MAIN: `stUltimoEstoque`,
   `bEstoqueValido`). Sem estoque válido, a HMI mostra `—`.
5. **[decisão do Claude] Ponto inicial no gráfico.** Uma 5ª consulta pega a
   última amostra **antes** de `De` e a coloca em `x = 0`, para a linha começar
   no início do período (importa em "Hoje"). Sem amostra anterior, a linha
   começa no primeiro dado. Buckets vazios (sistema desligado) não são
   preenchidos: a linha liga os pontos existentes. O limite do array passa a 241
   (1 inicial + até 240).
6. **[decisão do Claude] Projeto HMI começa por um esqueleto.** A primeira
   tarefa de HMI confirma a versão da TE2000 no PC e do `tf2000-hmi-server` no
   CX (CHECKPOINT HUMANO) e publica uma view mínima que só lê e escreve um símbolo
   do PLC via ADS. A view real só vem depois disso funcionar. O projeto fica em
   `Banco-de-Dados/CX9240_DataFlowInventory/TwinCAT HMI Project/DfiHmi/` (§5.6).
   Os projetos em `HMI-Supervisorio/` e `Inacabados/` são só referência de estrutura.
7. **[decisão do Claude] Resultado compartilhado entre navegadores.** Pedido e
   resposta são únicos no PLC, então todos os clientes veem a última consulta
   feita (o último que consulta "ganha"). Para o uso previsto, uma sala com uma
   tela, isso é aceitável, e fica documentado como limitação. Ao aceitar um
   pedido, o PLC zera `nPontos`, `nContagens`, `nEventos` e o resumo antes de
   `CONSULTANDO`, para a tela não misturar o resultado antigo com o novo.
