# HMI "Estoque por período" — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A TwinCAT HMI (TF2000) screen on the CX9240 where operators and teachers pick a period and see the A/B/C stock trend, min/max, event counts and the event list, read from the historian's SQLite database through the PLC.

**Architecture:** The HMI writes a request struct into `GVL_Dfi` over ADS. A new `FB_DfiQuery` resolves and validates the period on the PLC clock, then runs 5 `SELECT`s in its own TF6420 session (`ExecuteDataReturn` → `FB_SQLResultEvt.Read` → `Release`). It maps the rows into display arrays that the HMI binds to (`TcHmiLineChart`, `TcHmiDatagrid`). `FB_DfiDbWriter` is untouched.

**Tech Stack:** TwinCAT 3.1.4026 Structured Text, `Tc3_Database` (TF6420, SQLite), `Tc2_Utilities`, `Tc3_EventLogger`, TcUnit. On the CX9240 (Beckhoff RT Linux ARM64): TwinCAT HMI (TF2000) server package `tf2000-hmi-server`. On the engineering PC: HMI Engineering 14.3.995, Framework 14.5.1, Controls 14.7.1, HMI Server 23.0.421.

**Spec:** `Banco-de-Dados/CX9240_DataFlowInventory/docs/2026-11-19-hmi-estoque-por-periodo-design.md`. Read it alongside this plan; its §9 decisions are binding.

## Global Constraints

- **Repo / branch:** `TwinCAT` repo, branch `feat/cx9240-hmi-estoque-periodo`. Everything lives under `Banco-de-Dados/CX9240_DataFlowInventory/`. Never touch `Motion-Control/**`, `Banco-de-Dados/Win11_UR_Historian/**` or anything outside this folder.
- **Executors:** Each task header names a model (Haiku or Sonnet 5.5). Opus 5.5 does the final whole-branch review (Task 10).
- **Verification is human.** Subagents cannot run XAE, build, run TcUnit or touch the bench. A step marked **⛳ CHECKPOINT** stops the run: the executor hands the listed checks to the user, waits for the pasted results, and fixes any failure before the next task. TDD order still holds: the test POU is written before the code it tests.
- **XML files.** `.TcPOU`/`.TcDUT`/`.TcGVL` are XML with `<![CDATA[...]]>`. They are UTF-8 **with BOM**, CRLF line endings, and tabs. Copy the skeleton of a sibling file in the same folder. Every new `<POU>`, `<DUT>`, `<GVL>` and `<Method>` gets a fresh UUID v4 in `Id="{...}"`.
- **Registering files.** Every new file is added to `TwinCAT Project/PLC/PLC.plcproj` as `<Compile Include="POUs\fb\X.TcPOU"><SubType>Code</SubType></Compile>`, using the existing block's format and backslash paths. Also add a `<Folder Include="...">` entry when a new folder is created.
- **Output bindings.** Every VAR_OUTPUT argument in a method or FB call is bound with `=>` (`f(a := x, b => y)`). Deleting it compiles fine and silently drops the result. This has bitten the project before.
- **Strings.** `CONCAT`/`LEFT`/`MID`/`LEN`/`FB_FormatString`/TcUnit `AssertEquals_STRING` all top out at 255 chars. SQL longer than that is built only through `FB_DfiSqlText` (Task 4).
- **Large arrays never go on the stack.** They live in `GVL_Dfi`, in the VAR block of an FB instance, or in the VAR block of a TcUnit suite FB, never in a method or function VAR. This avoids a repeat of the stack overflow fixed in `508cf79`.
- **TF6420 idioms** (from the working `Banco-de-Dados/DatabaseServer1/TwinCAT Project1/PLC/POUs/LerDB.TcPOU` and `FB_DfiDbWriter.TcPOU`):
  - `fbDb.Connect(hDBID := stConfig.nDbId)` then `fbDb.CreateCmd(ADR(fbCmd))`.
  - `fbCmd.ExecuteDataReturn(pSQLCmd := ADR(sCmd), cbSQLCmd := UINT_TO_UDINT(nCmdLen), pSQLDBResult := ADR(fbResult))`.
  - `fbResult.Read(nStartIndex := 0, nRecordCount := n, pData := ADR(arr), cbData := SIZEOF(arr), bWithVerifying := TRUE, bDataRelease := FALSE)`, then `fbResult.Release()`.
  - `fbDb.Disconnect()`.
  - Every call returns TRUE when it finishes, error or not, so check `.bError` and capture `.ipTcResult`. Error text comes from `ipTcResult.RequestEventText(1033, s, SIZEOF(s))`, guarded by `ipTcResult <> 0`.
  - FB_init: `(sNetID := '', tTimeout := T#5S)` on db/cmd, and `T#10S` on the result FB.
- **Rows read are counted by sentinel, not by an API.** Before each `Read`, `MEMSET` the target array to 0. A row exists only if its sentinel field is > 0: `nId` for the series and events, `nQtd` for counts, `nAmostras` is always present in the summary.
- **Chart struct.** `ST_DfiPonto` members are exactly `x` and `y`, lowercase. `TcHmiLineChart` requires those names, so they are the one exception to the `Dfi` naming style. Nowhere else may use 1-letter names (`r`, `s`, `st`): the user already had to rename those once.
- **Fixed values:** max points 240 (+1 starting point = 241); max counts 32; max events 100; min bucket 60 s; max custom range 31 days; writer guard `fbBuffer.nCount <= 16` and `fbWriter.eState <> E_DfiWriterState.ERROR`.
- **Error copy (exact, ASCII):** `'periodo invalido: formato De'`, `'periodo invalido: formato Ate'`, `'periodo invalido: De >= Ate'`, `'periodo invalido: maximo 31 dias'`, `'periodo invalido: tipo'`, `'relogio do PLC indisponivel'`, `'historiador ocupado, tente de novo'`.
- **Secrets:** none are added. The HMI uses no credentials.
- **Commits:** one per task, `feat:`/`test:`/`docs:`/`chore:` prefix, explicit pathspec on `git add` and `git commit`, then check that `git show --stat HEAD` lists only files under `Banco-de-Dados/CX9240_DataFlowInventory/`. The trailer names the executing model, e.g. `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`.
- **Conversation export:** the whole conversation about this feature is exported afterwards so another agent can update the official docs in the `DataFlowInventory` repo. Keep commit messages and the spike results self-explanatory.

## Review Focus

1. **Impossible or malformed dates typed into De/Até** (`2026-02-30`, `24:00:00`, a `'` in the text) must be rejected before any SQL runs. Pinned in Task 3: `Test_Parse_RejeitaInvalidos`.
2. **Periods that cross midnight, month or year, and "Hoje" right after 00:00** must resolve to correct bounds and a non-zero duration. Pinned in Task 3: `Test_SeteDias_ViradaDeAno`, `Test_Personalizado_ViradaDeAno`, `Test_Hoje_LogoAposMeiaNoite`.
3. **A period with no data** must show "sem dados" (0 points, min/max −1, empty tables), never stale numbers or a false drop to zero. Pinned in Task 5: `Test_MapSerie_Vazio`. Pinned in Task 6: `Test_NovoPedido_LimpaResultadoAnterior`.
4. **Double clicks, two browsers, or a query while the historian is backed up or in error** must never start a second query or slow the writer. Pinned in Task 6: `Test_PedidoDuranteConsulta_Ignorado`, `Test_WriterOcupado_Recusa`, `Test_WriterEmErro_Recusa`.
5. **Full-length texts** (63-char `detalhe`, 13-char event `inicializacao`) must survive mapping uncut. Pinned in Task 5: `Test_MapEventos_TextosNoLimite`.

---

## File Structure

All paths below are relative to `Banco-de-Dados/CX9240_DataFlowInventory/`.

| Path | Responsibility |
|---|---|
| `TwinCAT Project/PLC/DUTs/ST_DfiQSerieRaw.TcDUT`, `ST_DfiQResumoRaw.TcDUT`, `ST_DfiQContagemRaw.TcDUT`, `ST_DfiQEventoRaw.TcDUT` | Raw result rows, matching the SELECT columns (the only types that know the TF6420 mapping) |
| `TwinCAT Project/PLC/POUs/spike/PRG_DfiSpikeLeitura.TcPOU` | Throwaway bench probe for the mapping (deleted in Task 7) |
| `TwinCAT Project/PLC/DUTs/E_DfiPeriodo.TcDUT`, `E_DfiConsultaEstado.TcDUT`, `ST_DfiQueryReq.TcDUT`, `ST_DfiQueryRes.TcDUT`, `ST_DfiPonto.TcDUT`, `ST_DfiContagem.TcDUT`, `ST_DfiEventoLinha.TcDUT` | HMI ↔ PLC contract |
| `TwinCAT Project/PLC/DUTs/ST_DfiDiag.TcDUT` (modify) | +4 query diagnostics fields |
| `TwinCAT Project/PLC/GVLs/GVL_DfiQueryConst.TcGVL` | Fixed limits (constants) |
| `TwinCAT Project/PLC/GVLs/GVL_Dfi.TcGVL` (modify) | Request/response symbols, display arrays, live stock, `fbQuery` |
| `TwinCAT Project/PLC/POUs/fb/F_DfiTsParse.TcPOU`, `F_DfiDtToTs.TcPOU`, `F_DfiResolvePeriodo.TcPOU`, `F_DfiBucketSeg.TcPOU` | Period handling (pure) |
| `TwinCAT Project/PLC/POUs/fb/FB_DfiSqlText.TcPOU` | Append-only command buffer, up to 1023 chars |
| `TwinCAT Project/PLC/POUs/fb/FB_DfiQuerySql.TcPOU` | The 5 SELECT builders |
| `TwinCAT Project/PLC/POUs/fb/F_DfiMapSerie.TcPOU`, `F_DfiMapContagem.TcPOU`, `F_DfiMapEventos.TcPOU` | Raw rows → display arrays (pure) |
| `TwinCAT Project/PLC/POUs/fb/FB_DfiQuery.TcPOU` | Query state machine + TF6420 session |
| `TwinCAT Project/PLC/POUs/test/F_DfiPeriodo_Tests.TcPOU`, `FB_DfiQuerySql_Tests.TcPOU`, `F_DfiMap_Tests.TcPOU`, `FB_DfiQuery_Fake.TcPOU`, `FB_DfiQuery_Tests.TcPOU` | TcUnit suites + fake |
| `TwinCAT Project/PLC/POUs/test/PRG_DfiTests.TcPOU` (modify) | Register the new suites |
| `TwinCAT Project/PLC/POUs/MAIN.TcPOU` (modify) | Call `fbQuery`, publish live stock and diagnostics |
| `TwinCAT HMI Project/DfiHmi/**` | HMI project (created in XAE by the user in Task 8) |
| `TwinCAT HMI Project/DfiHmi/Desktop.view` | The screen (Task 9) |
| `TwinCAT Project/TwinCAT Project.sln` (modify, by XAE) | Includes the HMI project |
| `docs/comissionamento-rt-linux.md`, `docs/roteiro-testes-bancada.md`, `README.md` (modify) | HMI install/publish, bench scenarios, index |

**References (read, do not modify):** `Banco-de-Dados/DatabaseServer1/TwinCAT Project1/PLC/POUs/LerDB.TcPOU`, `TwinCAT Project/PLC/POUs/fb/FB_DfiDbWriter.TcPOU` and its `test/FB_DfiDbWriter_Fake.TcPOU` (seam pattern), `test/FB_DfiSqlBuilder_Tests.TcPOU` (test style), `HMI-Supervisorio/ExemploSupervisório/Desktop.view` (bindings), `Inacabados/HMI-Supervisorio/TF2000eMotion/TcHmiProject2/Desktop.view` (WriteToSymbol triggers).

---

### Task 1: Raw result DUTs + mapping spike  ·  Sonnet 5.5  ·  ⛳ CHECKPOINT

**Files:**
- Create: the 4 `ST_DfiQ*Raw.TcDUT` files, `POUs/spike/PRG_DfiSpikeLeitura.TcPOU`
- Modify: `PLC.plcproj`; `POUs/MAIN.TcPOU` (one temporary call line at the end)

**Interfaces:**
- Produces (assumed mapping `INTEGER→LINT`, `REAL→LREAL`, `TEXT→STRING(n)`; the checkpoint may change the types, not the names):
  - `ST_DfiQSerieRaw`: `nId : LINT; fMin : LREAL; nA : LINT; nB : LINT; nC : LINT;`
  - `ST_DfiQResumoRaw`: `nMinA, nMinB, nMinC, nMaxA, nMaxB, nMaxC : LINT; nAmostras : LINT;`
  - `ST_DfiQContagemRaw`: `sPeca : STRING(2); sEvento : STRING(24); nQtd : LINT;`
  - `ST_DfiQEventoRaw`: `nId : LINT; sTs : STRING(19); sEvento : STRING(24); sPeca : STRING(2); sDetalhe : STRING(64);`

- [ ] **Step 1: Write the 4 DUTs** exactly as above, field order = SELECT column order.
- [ ] **Step 2: Write `PROGRAM PRG_DfiSpikeLeitura`** as a copy of `LerDB`'s state machine. Its own `fbDb`/`fbCmd`/`fbResult` use `sNetID := ''`, and it uses `hDBID := GVL_Dfi.gCfg.nDbId`. Inputs `bLer : BOOL` and `nCaso : INT`. Outputs, readable in the watch window: `aSerie : ARRAY[1..3] OF ST_DfiQSerieRaw`, `aResumo : ARRAY[1..1] OF ST_DfiQResumoRaw`, `aContagem : ARRAY[1..3] OF ST_DfiQContagemRaw`, `aEventos : ARRAY[1..3] OF ST_DfiQEventoRaw`, `sErro : STRING(255)`. Each case runs one fixed SQL (literal STRING(255), `SIZEOF` length is fine for a spike). Each case MEMSETs its target before reading:
  - `nCaso = 1` → `aSerie`: `SELECT id, CAST(1.5 AS REAL), estoque_a, estoque_b, estoque_c FROM estoque_hist ORDER BY id DESC LIMIT 3;`
  - `nCaso = 2` → `aResumo`: `SELECT COALESCE(MIN(estoque_a),-1), COALESCE(MIN(estoque_b),-1), COALESCE(MIN(estoque_c),-1), COALESCE(MAX(estoque_a),-1), COALESCE(MAX(estoque_b),-1), COALESCE(MAX(estoque_c),-1), COUNT(*) FROM estoque_hist;`
  - `nCaso = 3` → `aResumo`, same query with `WHERE ts_plc >= '2030-01-01 00:00:00'` (empty period; expected `-1`×6 and `0`)
  - `nCaso = 4` → `aContagem`: `SELECT COALESCE(peca,'-'), evento, COUNT(*) FROM eventos_hist GROUP BY peca, evento LIMIT 3;`
  - `nCaso = 5` → `aEventos`: `SELECT id, substr(ts_plc,1,19), evento, COALESCE(peca,''), COALESCE(detalhe,'') FROM eventos_hist ORDER BY id DESC LIMIT 3;`
- [ ] **Step 3: Call it** at the end of `MAIN`, as `PRG_DfiSpikeLeitura();  // SPIKE - remover na Task 7`, inside the `gCfg.bValid` path. Register the files in `PLC.plcproj`.
- [ ] **Step 4: ⛳ CHECKPOINT — user runs on the CX9240 and pastes back:**
  1. XAE Build: 0 errors.
  2. In SQL Query Editor, run "Export Tablestruct to TwinCAT3 DUT" on `estoque_hist` and on `eventos_hist`, and paste both generated structs. These are the types the server itself proposes.
  3. Activate, set `nCaso` 1..5 and pulse `bLer` for each. Paste the watch values of the target array, plus `sqlite3 /var/lib/dfi/historian.db` output of the same queries for comparison.
  4. On the CX: `apt policy tf2000-hmi-server`. Compare it with the PC (Server 23.0.421, Engineering 14.3.995, Framework 14.5.1).
- [ ] **Step 5: Apply the decision rule and record it** under "## Resultado do spike" at the end of this plan:
  - Values match sqlite3 → keep the types.
  - Integers wrong → switch the integer fields to the type the exported DUT uses (e.g. `DINT`) and repeat cases 1–2.
  - Text wrong or truncated → set `STRING(n)` to the exported length.
  - Still wrong → use the spec §9.2 fallback: every column `CAST(... AS TEXT)`, raw fields become `STRING(n)`, and Task 5's mappers convert with `STRING_TO_LINT`/`STRING_TO_LREAL`. Note any SQL change Task 4 must apply.
  - HMI server package missing or the version incompatible → stop and ask the user before Task 8.
- [ ] **Step 6: Commit**
  `git add` the 4 DUTs, the spike POU, `PLC.plcproj`, `MAIN.TcPOU` and this plan. Commit message: `chore: spike de leitura TF6420 (mapeamento SQLite -> struct)`.

---

### Task 2: Contract DUTs, constants, diagnostics, GVL symbols  ·  Haiku

**Files:**
- Create: `E_DfiPeriodo`, `E_DfiConsultaEstado`, `ST_DfiQueryReq`, `ST_DfiQueryRes`, `ST_DfiPonto`, `ST_DfiContagem`, `ST_DfiEventoLinha` (`.TcDUT`), `GVLs/GVL_DfiQueryConst.TcGVL`
- Modify: `DUTs/ST_DfiDiag.TcDUT`, `GVLs/GVL_Dfi.TcGVL`, `PLC.plcproj`

**Interfaces — Produces:**
- `{attribute 'qualified_only'} {attribute 'strict'} TYPE E_DfiPeriodo : (ULTIMA_HORA := 0, HOJE := 1, SETE_DIAS := 2, PERSONALIZADO := 3) INT;`
- `TYPE E_DfiConsultaEstado : (OCIOSO := 0, CONSULTANDO := 1, CONCLUIDO := 2, ERRO := 3) INT;` (same attributes)
- `ST_DfiQueryReq`: `ePeriodo : E_DfiPeriodo; sDe : STRING(19); sAte : STRING(19); bConsultar : BOOL;`
- `ST_DfiQueryRes`: `eEstado : E_DfiConsultaEstado; bOcupado : BOOL; sErro : STRING(255); sDeEfetivo : STRING(19); sAteEfetivo : STRING(19); nPontos : UINT; nBucketSeg : UDINT; nMinA, nMinB, nMinC, nMaxA, nMaxB, nMaxC : INT; nAmostras : UDINT; nContagens : UINT; nEventos : UINT; nEventosTotal : UDINT; bEventosTruncados : BOOL;`
- `ST_DfiPonto`: `x : LREAL; y : LREAL;`
- `ST_DfiContagem`: `sPeca : STRING(2); sEvento : STRING(24); nQtd : UDINT;`
- `ST_DfiEventoLinha`: `sTs : STRING(19); sEvento : STRING(24); sPeca : STRING(2); sDetalhe : STRING(64);`
- `GVL_DfiQueryConst` (`{attribute 'qualified_only'} VAR_GLOBAL CONSTANT`): `cMaxPontos : UINT := 240; cMaxContagens : UINT := 32; cMaxEventos : UINT := 100; cBucketMinSeg : UDINT := 60; cMaxDiasPeriodo : UDINT := 31; cBufferMaxConsulta : UDINT := 16;`
- `ST_DfiDiag` append: `nConsultas : ULINT; nConsultaErros : ULINT; sUltimoErroConsulta : STRING(255); eConsultaEstado : E_DfiConsultaEstado;`
- `GVL_Dfi` append, each line preceded by `{attribute 'TcHmiSymbol.AddSymbol'}`: `stQueryReq : ST_DfiQueryReq; stQueryRes : ST_DfiQueryRes; aGrafico : ARRAY[1..3, 1..241] OF ST_DfiPonto; aContagem : ARRAY[1..32] OF ST_DfiContagem; aEventos : ARRAY[1..100] OF ST_DfiEventoLinha; stEstoqueAtual : ST_EstoqueSnapshot; bEstoqueAtualValido : BOOL;`. Add a comment that the attribute auto-maps the symbol into the HMI server, and that if Task 8 shows it doesn't, the symbols are mapped manually.

- [ ] **Step 1: Create the DUTs and the constants GVL** with the declarations above. Register them in `PLC.plcproj`.
- [ ] **Step 2: Append the fields** to `ST_DfiDiag` and `GVL_Dfi` (keep the existing GUIDs).
- [ ] **Step 3: Commit** — `feat: contrato HMI<->PLC da consulta por periodo (DUTs, GVL, diag)`.

---

### Task 3: Period functions + tests  ·  Sonnet 5.5

**Files:**
- Create: `POUs/fb/F_DfiTsParse.TcPOU`, `F_DfiDtToTs.TcPOU`, `F_DfiResolvePeriodo.TcPOU`, `F_DfiBucketSeg.TcPOU`, `POUs/test/F_DfiPeriodo_Tests.TcPOU`
- Modify: `POUs/test/PRG_DfiTests.TcPOU` (add `fbPeriodoTests : F_DfiPeriodo_Tests;`), `PLC.plcproj`

**Interfaces — Produces:**
- `FUNCTION F_DfiTsParse : BOOL` — `VAR_INPUT sTs : STRING(19); END_VAR VAR_OUTPUT dtOut : DT; END_VAR`. TRUE only for strict `NNNN-NN-NN NN:NN:NN`: `LEN = 19`, `-` at positions 5 and 8, a space at 11, `:` at 14 and 17, digits elsewhere. Year 2000..2099, month 1..12, day 1..days in that month (leap years: divisible by 4, enough for 2000..2099), hour 0..23, min/sec 0..59. Converts with `STRING_TO_DT('DT#YYYY-MM-DD-HH:MM:SS')`. Validate digits and ranges yourself; never rely on `STRING_TO_DT` to reject bad input.
- `FUNCTION F_DfiDtToTs : STRING(19)` — `VAR_INPUT dtIn : DT; END_VAR`. Takes `DT_TO_STRING` output (`'DT#2026-11-19-08:05:09'`) and turns it into `'2026-11-19 08:05:09'`.
- `FUNCTION F_DfiResolvePeriodo : BOOL` — `VAR_INPUT ePeriodo : E_DfiPeriodo; sDe, sAte, sAgora : STRING(19); END_VAR VAR_OUTPUT sDeOut, sAteOut : STRING(19); nDurSeg : UDINT; sErro : STRING(80); END_VAR`.
  - `sAgora` not parseable → FALSE, `'relogio do PLC indisponivel'`.
  - Presets use `Até = agora + 1 s` (so the current second is included). `ULTIMA_HORA`: `De = agora − 3600 s`. `HOJE`: `De = LEFT(sAgora,10) + ' 00:00:00'`. `SETE_DIAS`: `De = agora − 604800 s`. Arithmetic goes through `DT_TO_UDINT` / `UDINT_TO_DT`.
  - `PERSONALIZADO`: parse `sDe` (else `'periodo invalido: formato De'`) and `sAte` (else `'periodo invalido: formato Ate'`); require `De < Até` (else `'periodo invalido: De >= Ate'`) and `Até − De <= 31 × 86400` (else `'periodo invalido: maximo 31 dias'`). Outputs are the inputs.
  - Any other enum value → `'periodo invalido: tipo'`.
  - `sErro` is `''` on success.
- `FUNCTION F_DfiBucketSeg : UDINT` — `VAR_INPUT nDurSeg : UDINT; END_VAR`. Returns `MAX(GVL_DfiQueryConst.cBucketMinSeg, (nDurSeg + 239) / 240)`.

- [ ] **Step 1: Write `F_DfiPeriodo_Tests`** (TcUnit, style of `FB_DfiSqlBuilder_Tests`; each test calls `TEST('<name>')` ... `TEST_FINISHED()`):
  - `Test_Parse_Valido`: `F_DfiTsParse('2026-11-19 08:05:09', dtOut => dt)` = TRUE and `F_DfiDtToTs(dt)` = `'2026-11-19 08:05:09'`.
  - `Test_Parse_RejeitaInvalidos`: FALSE for each of `'2026-02-30 10:00:00'`, `'2026-13-01 00:00:00'`, `'2026-11-19 24:00:00'`, `'2026-11-19 08:60:00'`, `'2026-11-19T08:00:00'`, `'2026-11-19 08:00:0$''` (quote), `''`, `'2026-11-19 08:00'`, `'1999-12-31 23:59:59'`.
  - `Test_Parse_Bissexto`: `'2028-02-29 12:00:00'` TRUE; `'2026-02-29 12:00:00'` FALSE.
  - `Test_UltimaHora`: agora `'2026-11-19 00:30:00'` → TRUE, De `'2026-11-18 23:30:00'`, Até `'2026-11-19 00:30:01'`, dur `3601`.
  - `Test_Hoje`: agora `'2026-11-19 14:00:00'` → De `'2026-11-19 00:00:00'`, Até `'2026-11-19 14:00:01'`, dur `50401`.
  - `Test_Hoje_LogoAposMeiaNoite`: agora `'2026-11-19 00:00:00'` → TRUE, De `'2026-11-19 00:00:00'`, Até `'2026-11-19 00:00:01'`, dur `1`.
  - `Test_SeteDias_ViradaDeAno`: agora `'2027-01-03 10:00:00'` → De `'2026-12-27 10:00:00'`, Até `'2027-01-03 10:00:01'`, dur `604801`.
  - `Test_Personalizado_ViradaDeAno`: `'2026-12-31 23:00:00'` → `'2027-01-01 01:00:00'`: TRUE, dur `7200`, outputs = inputs.
  - `Test_Personalizado_DeMaiorIgualAte`: De = Até `'2026-11-19 08:00:00'` → FALSE, `'periodo invalido: De >= Ate'`.
  - `Test_Personalizado_Limite31Dias`: `'2026-01-01 00:00:00'`→`'2026-02-01 00:00:00'` TRUE; `'2026-01-01 00:00:00'`→`'2026-02-01 00:00:01'` FALSE, `'periodo invalido: maximo 31 dias'`.
  - `Test_Personalizado_FormatoInvalido`: sDe `'19/11/2026 08:00'` → `'periodo invalido: formato De'`; valid De + sAte `'x'` → `'periodo invalido: formato Ate'`.
  - `Test_RelogioIndisponivel`: HOJE with agora `'0000-00-00 00:00:00'` → FALSE, `'relogio do PLC indisponivel'`.
  - `Test_BucketSeg`: `0→60`, `3601→60`, `7200→60`, `50401→211`, `604801→2521`, `2678400→11160`.
- [ ] **Step 2: Register the suite** in `PRG_DfiTests` and the files in `PLC.plcproj`.
- [ ] **Step 3: Implement the 4 functions** with the signatures above.
- [ ] **Step 4: Commit** — `feat: resolucao e validacao do periodo da consulta + testes`.

---

### Task 4: SQL builders + tests  ·  Sonnet 5.5

**Files:**
- Create: `POUs/fb/FB_DfiSqlText.TcPOU`, `POUs/fb/FB_DfiQuerySql.TcPOU`, `POUs/test/FB_DfiQuerySql_Tests.TcPOU`
- Modify: `PRG_DfiTests` (`fbQuerySqlTests : FB_DfiQuerySql_Tests;`), `PLC.plcproj`

**Interfaces — Produces:**
- `FB_DfiSqlText`:
  - `VAR_OUTPUT sCmd : STRING(1023); nLen : UINT; bOverflow : BOOL;`
  - `METHOD Clear` zeroes all three.
  - `METHOD Append : BOOL` (`VAR_INPUT sTexto : STRING(255)`) copies `LEN(sTexto)` bytes at `ADR(sCmd) + nLen` with `MEMCPY` and keeps the NUL terminator. If `nLen + LEN(sTexto) > 1023` it sets `bOverflow` and returns FALSE without copying.
  - `METHOD AppendUInt : BOOL` (`VAR_INPUT n : UDINT`) appends the decimal text of `n` (via `UDINT_TO_STRING`).
- `FB_DfiQuerySql`:
  - `VAR_OUTPUT sCmd : STRING(1023); nCmdLen : UINT;`, copied from an internal `fbText : FB_DfiSqlText` at the end of each method.
  - Each method is `: BOOL` (FALSE on overflow) and takes already-validated inputs:
    - `Serie(sDe, sAte : STRING(19); nBucketSeg : UDINT; nMax : UINT)`
    - `PontoInicial(sDe : STRING(19))`
    - `Resumo(sDe, sAte : STRING(19))`
    - `Contagem(sDe, sAte : STRING(19); nMax : UINT)`
    - `Eventos(sDe, sAte : STRING(19); nMax : UINT)`
  - Exact SQL, with `<De>`/`<Ate>`/numbers substituted. Every string below was validated against SQLite with the real schema:
    - Serie: `SELECT id, CAST((julianday(ts_plc) - julianday('<De>')) * 1440.0 AS REAL), estoque_a, estoque_b, estoque_c FROM estoque_hist WHERE id IN (SELECT MAX(id) FROM estoque_hist WHERE ts_plc >= '<De>' AND ts_plc < '<Ate>' GROUP BY CAST((julianday(ts_plc) - julianday('<De>')) * 86400.0 / <nBucketSeg> AS INTEGER)) ORDER BY id LIMIT <nMax>;`
    - PontoInicial: `SELECT id, 0.0, estoque_a, estoque_b, estoque_c FROM estoque_hist WHERE ts_plc < '<De>' ORDER BY id DESC LIMIT 1;`
    - Resumo: `SELECT COALESCE(MIN(estoque_a),-1), COALESCE(MIN(estoque_b),-1), COALESCE(MIN(estoque_c),-1), COALESCE(MAX(estoque_a),-1), COALESCE(MAX(estoque_b),-1), COALESCE(MAX(estoque_c),-1), COUNT(*) FROM estoque_hist WHERE ts_plc >= '<De>' AND ts_plc < '<Ate>';`
    - Contagem: `SELECT COALESCE(peca,'-'), evento, COUNT(*) FROM eventos_hist WHERE ts_plc >= '<De>' AND ts_plc < '<Ate>' GROUP BY peca, evento ORDER BY peca, evento LIMIT <nMax>;`
    - Eventos: `SELECT id, substr(ts_plc,1,19), evento, COALESCE(peca,''), COALESCE(detalhe,'') FROM eventos_hist WHERE ts_plc >= '<De>' AND ts_plc < '<Ate>' ORDER BY id DESC LIMIT <nMax>;`
  - If Task 1's "Resultado do spike" changed the SQL (e.g. text fallback), apply that change here and update the expected strings below to match.

- [ ] **Step 1: Write `FB_DfiQuerySql_Tests`**. The instances `fbText : FB_DfiSqlText; fbSql : FB_DfiQuerySql;` live in the suite VAR. Add a private helper `AssertTrecho(nOffset : UINT; sEsperado : STRING(255); sMsg : STRING(80))`, which asserts `MEMCMP(ADR(fbSql.sCmd) + nOffset, ADR(sEsperado), LEN(sEsperado)) = 0`. All tests use De `'2026-11-19 08:00:00'`, Até `'2026-11-19 12:00:00'`:
  - `Test_SqlText_AppendConcatena`: Clear, Append `'abc'`, Append `'def'` → `sCmd = 'abcdef'`, `nLen = 6`, `bOverflow = FALSE`.
  - `Test_SqlText_Overflow`: four Appends of a 255-char string succeed (`nLen = 1020`); the 5th returns FALSE, `bOverflow = TRUE`, `nLen` stays `1020`.
  - `Test_Serie`: `Serie(De, Ate, 60, 240)` = TRUE, `nCmdLen = 378`. `AssertTrecho(0, <first 200 chars>)` and `AssertTrecho(200, <last 178 chars>)`, both slices of the Serie string above.
  - `Test_PontoInicial`: `nCmdLen = 128`, `sCmd` equals the full string (fits in 255).
  - `Test_Resumo`: `nCmdLen = 281`. `AssertTrecho(0, <first 200>)`, `AssertTrecho(200, <last 81>)`.
  - `Test_Contagem`: `Contagem(De, Ate, 32)` → `nCmdLen = 188`, full-string equality.
  - `Test_Eventos`: `Eventos(De, Ate, 100)` → `nCmdLen = 198`, full-string equality.
- [ ] **Step 2: Register** the suite and files.
- [ ] **Step 3: Implement** both FBs.
- [ ] **Step 4: Commit** — `feat: montagem dos SELECT da consulta por periodo + testes`.

---

### Task 5: Mappers raw → display + tests  ·  Sonnet 5.5  ·  ⛳ CHECKPOINT

**Files:**
- Create: `POUs/fb/F_DfiMapSerie.TcPOU`, `F_DfiMapContagem.TcPOU`, `F_DfiMapEventos.TcPOU`, `POUs/test/F_DfiMap_Tests.TcPOU`
- Modify: `PRG_DfiTests` (`fbMapTests : F_DfiMap_Tests;`), `PLC.plcproj`

**Interfaces:**
- Consumes: the raw DUTs (Task 1), the display DUTs (Task 2).
- Produces:
  - `FUNCTION F_DfiMapSerie : UINT`
    - `VAR_IN_OUT stIni : ST_DfiQSerieRaw; aRaw : ARRAY[1..240] OF ST_DfiQSerieRaw; aGrafico : ARRAY[1..3, 1..241] OF ST_DfiPonto; END_VAR`
    - Returns the point count. If `stIni.nId > 0`, point 1 = `(x := 0, y := a/b/c)` for lines 1/2/3.
    - Then every `aRaw[i]` with `nId > 0`, in order, gives `x := fMin`, `y := nA/nB/nC`.
    - The tail up to 241 repeats the last valid point. With 0 points everything is 0 and it returns 0.
  - `FUNCTION F_DfiMapContagem : UINT`
    - `VAR_IN_OUT aRaw : ARRAY[1..32] OF ST_DfiQContagemRaw; aOut : ARRAY[1..32] OF ST_DfiContagem; END_VAR VAR_OUTPUT nTotal : UDINT; END_VAR`
    - Copies rows with `nQtd > 0` and sums `nTotal`. Unused `aOut` entries are cleared.
  - `FUNCTION F_DfiMapEventos : UINT`
    - `VAR_IN_OUT aRaw : ARRAY[1..100] OF ST_DfiQEventoRaw; aOut : ARRAY[1..100] OF ST_DfiEventoLinha; END_VAR`
    - Copies rows with `nId > 0`. Unused entries are cleared.

- [ ] **Step 1: Write `F_DfiMap_Tests`** (all arrays in the suite VAR). The fixture matches the SQLite check in the plan's derivation: ini `(1, 0, 5,5,5)`, `aRaw[1] = (3, 0.8333, 3,5,5)`, `aRaw[2] = (4, 2.1667, 3,4,5)`.
  - `Test_MapSerie_ComPontoInicial`: returns `3`. `aGrafico[1,1] = (0, 5)`, `aGrafico[1,2].y = 3`, `aGrafico[2,3].y = 4`, `aGrafico[3,3].y = 5`; tail `aGrafico[1,241].x` within 0.001 of `2.1667` and `.y = 3`.
  - `Test_MapSerie_SemPontoInicial`: ini `nId = 0` → returns `2`, `aGrafico[1,1].y = 3`.
  - `Test_MapSerie_Vazio`: all `nId = 0` → returns `0`, `aGrafico[2,241].y = 0`, after first prefilling `aGrafico` with junk (`y = 9`) to prove it gets cleared.
  - `Test_MapContagem`: `('-','erro',1)`, `('C','entrega',2)` → returns `2`, `nTotal = 3`, `aOut[2].sPeca = 'C'`, `aOut[3].nQtd = 0`.
  - `Test_MapEventos_TextosNoLimite`: rows `nId` 3, 2, 1. Row 1 has `sEvento = 'inicializacao'` and `sDetalhe` = 63×`'y'` → returns `3`, `aOut[1].sEvento = 'inicializacao'`, `LEN(aOut[1].sDetalhe) = 63`, `aOut[4].sTs = ''`.
- [ ] **Step 2: Register**, then **Step 3: implement** the 3 functions.
- [ ] **Step 4: ⛳ CHECKPOINT — user:** XAE Build 0 errors; activate; TcUnit: the new suites `F_DfiPeriodo_Tests`, `FB_DfiQuerySql_Tests`, `F_DfiMap_Tests` all green, and every existing suite still green. Paste the TcUnit summary. Fix failures before Task 6.
- [ ] **Step 5: Commit** — `feat: conversao dos resultados da consulta para o grafico e tabelas + testes`.

---

### Task 6: `FB_DfiQuery` state machine + fake + tests  ·  Sonnet 5.5

**Files:**
- Create: `POUs/fb/FB_DfiQuery.TcPOU`, `POUs/test/FB_DfiQuery_Fake.TcPOU`, `POUs/test/FB_DfiQuery_Tests.TcPOU`
- Modify: `PRG_DfiTests` (`fbQueryTests : FB_DfiQuery_Tests;`), `PLC.plcproj`

**Interfaces:**
- Consumes: Tasks 1–5 (`F_DfiResolvePeriodo`, `F_DfiBucketSeg`, `FB_DfiQuerySql`, the 3 mappers, all DUTs, `GVL_DfiQueryConst`).
- Produces: `FUNCTION_BLOCK FB_DfiQuery`
  - `VAR_INPUT stConfig : ST_DfiConfig; sAgora : STRING(19); eWriterState : E_DfiWriterState; nBufferCount : UDINT; END_VAR`
  - `VAR_IN_OUT stReq : ST_DfiQueryReq; stRes : ST_DfiQueryRes; aGrafico : ARRAY[1..3, 1..241] OF ST_DfiPonto; aContagem : ARRAY[1..32] OF ST_DfiContagem; aEventos : ARRAY[1..100] OF ST_DfiEventoLinha; END_VAR`
  - `VAR_OUTPUT nConsultas : ULINT; nConsultaErros : ULINT; sUltimoErro : STRING(255); END_VAR`
  - The body only calls `Cycle();` (same reason as in `FB_DfiDbWriter`: VAR_IN_OUT cannot be re-bound through `SUPER^()`).
  - `VAR` (accessible to the fake): `nEtapa : INT` (1 = PontoInicial, 2 = Serie, 3 = Resumo, 4 = Contagem, 5 = Eventos); the raw buffers `aRawIni : ARRAY[1..1] OF ST_DfiQSerieRaw; aRawSerie : ARRAY[1..240] OF ST_DfiQSerieRaw; aRawResumo : ARRAY[1..1] OF ST_DfiQResumoRaw; aRawContagem : ARRAY[1..32] OF ST_DfiQContagemRaw; aRawEventos : ARRAY[1..100] OF ST_DfiQEventoRaw;`; `fbSql : FB_DfiQuerySql`; `fbDb`, `fbCmd`, `fbResult` with the FB_init values from the Global Constraints.
  - Seams, each `METHOD PROTECTED ... : INT` (0 = busy, 1 = ok, 2 = error):
    - `DoConnect` — Connect, then CreateCmd, as in the writer.
    - `DoExecute` — `ExecuteDataReturn` with `fbSql.sCmd` / `fbSql.nCmdLen`.
    - `DoRead(pData : PVOID; cbData : UDINT; nCount : UDINT)` — Read with the Global Constraints arguments, then `Release`. Two phases inside one seam.
    - `DoDisconnect`.
- State flow, internal enum or INT, in `Cycle`:
  1. **Idle.** Wait for `stReq.bConsultar`. Accept: set `stReq.bConsultar := FALSE`.
     - Guard: if `eWriterState = E_DfiWriterState.ERROR` or `nBufferCount > cBufferMaxConsulta`, fail with `'historiador ocupado, tente de novo'`, no connect.
     - Otherwise call `F_DfiResolvePeriodo(... sErro => ...)`. On failure, fail with `sErro`, no connect.
     - Then clear `stRes`: counts 0, mins/maxs −1, `bEventosTruncados` FALSE, `sErro` `''`. Set `sDeEfetivo`, `sAteEfetivo`, `nBucketSeg := F_DfiBucketSeg(nDurSeg)`, `bOcupado := TRUE`, `eEstado := CONSULTANDO`.
  2. **Connect.**
  3. **For `nEtapa` 1..5:** build the SQL (PontoInicial(De); Serie(De, Ate, nBucketSeg, 240); Resumo; Contagem(…, 32); Eventos(…, 100)) → `MEMSET` the matching raw buffer → Execute → Read (nCount = 1/240/1/32/100) into it.
  4. **Map.**
     - `stRes.nPontos := F_DfiMapSerie(aRawIni[1], aRawSerie, aGrafico)`.
     - Summary from `aRawResumo[1]` via `LINT_TO_INT` / `LINT_TO_UDINT`.
     - `nContagens := F_DfiMapContagem(..., nTotal => stRes.nEventosTotal)`.
     - `nEventos := F_DfiMapEventos(...)`.
     - `bEventosTruncados := nEventosTotal > nEventos`.
  5. **Disconnect.** `eEstado := CONCLUIDO`, `bOcupado := FALSE`, `nConsultas := nConsultas + 1`, then back to idle.
  - **Failure (any step).** `sUltimoErro` and `stRes.sErro` get `RequestEventText` when `ipTcResult <> 0`, else the given text. `nConsultaErros := nConsultaErros + 1`. Best-effort `DoDisconnect` (if it reports an error, still return to idle). `eEstado := ERRO`, `bOcupado := FALSE`, back to idle.
  - While not idle, any `stReq.bConsultar = TRUE` is just reset to FALSE (ignored).
- `FB_DfiQuery_Fake EXTENDS FB_DfiQuery`:
  - The body calls `Cycle();`.
  - `METHOD SetScript(nFalharNaEtapa : INT)` (0 = never fail).
  - Counter `nConnectCalls : INT`.
  - Overrides:
    - `DoConnect` increments `nConnectCalls` and returns 1.
    - `DoExecute` returns 2 when `nEtapa = nFalharNaEtapa`, else 1.
    - `DoRead` `MEMCPY`s canned rows into `pData` per `nEtapa`, using the Task 5 fixture: ini `(1,0,5,5,5)`; series rows ids 3 and 4; summary `aRawResumo[1] = (nMinA 3, nMinB 4, nMinC 5, nMaxA 5, nMaxB 5, nMaxC 5, nAmostras 3)`; counts `('-','erro',1),('C','entrega',2)`; 3 events (ids 3, 2, 1). It returns 1.
    - `DoDisconnect` returns 1.

- [ ] **Step 1: Write `FB_DfiQuery_Tests`.** The suite VAR holds `fbQ : FB_DfiQuery_Fake`, `stReq`, `stRes`, `aGrafico`, `aContagem`, `aEventos`, and `stCfg` (`nDbId := 1`). Helper `Rodar(nCiclos : INT)` calls `fbQ(...)` with all IN_OUTs that many times. Default inputs: agora `'2026-11-19 12:00:00'`, writer `IDLE`, buffer `0`.
  - `Test_Sucesso_PreencheResultado`: `ePeriodo := HOJE`, `bConsultar := TRUE`, `Rodar(50)`. Expect:
    - `eEstado = CONCLUIDO`, `bOcupado = FALSE`, `stReq.bConsultar = FALSE`
    - `sDeEfetivo = '2026-11-19 00:00:00'`, `nBucketSeg = 181` (dur 43201 → (43201+239)/240 = 181)
    - `nPontos = 3`, `nMinA = 3`, `nMaxA = 5`, `nAmostras = 3`
    - `nContagens = 2`, `nEventosTotal = 3`, `nEventos = 3`, `bEventosTruncados = FALSE`
    - `fbQ.nConsultas = 1`
  - `Test_ErroNaSerie`: `SetScript(2)`, request, `Rodar(50)` → `eEstado = ERRO`, `bOcupado = FALSE`, `nConsultaErros = 1`, `nPontos = 0`.
  - `Test_PeriodoInvalido_NaoConecta`: `PERSONALIZADO`, De = Até = `'2026-11-19 08:00:00'` → `eEstado = ERRO`, `sErro = 'periodo invalido: De >= Ate'`, `nConnectCalls = 0`.
  - `Test_WriterOcupado_Recusa`: buffer `17` → `ERRO`, `sErro = 'historiador ocupado, tente de novo'`, `nConnectCalls = 0`. Then buffer `16` and a new request → `CONCLUIDO`.
  - `Test_WriterEmErro_Recusa`: writer `E_DfiWriterState.ERROR` → `ERRO`, `nConnectCalls = 0`.
  - `Test_PedidoDuranteConsulta_Ignorado`: request, `Rodar(1)`, set `bConsultar := TRUE` again, `Rodar(50)` → `nConsultas = 1`, `bConsultar = FALSE`, `nConnectCalls = 1`.
  - `Test_NovoPedido_LimpaResultadoAnterior`: a successful run, then `SetScript(1)` and a new request, `Rodar(50)` → `eEstado = ERRO`, `nPontos = 0`, `nEventos = 0`, `nContagens = 0`, `nMinA = -1`.
- [ ] **Step 2: Register** the suite and files. **Step 3: Implement** `FB_DfiQuery` and the fake.
- [ ] **Step 4: Commit** — `feat: FB_DfiQuery (consulta por periodo via TF6420) + fake + testes`.

---

### Task 7: MAIN wiring, spike removal  ·  Haiku  ·  ⛳ CHECKPOINT (bench, sem HMI)

**Files:**
- Modify: `POUs/MAIN.TcPOU`, `GVLs/GVL_Dfi.TcGVL`, `PLC.plcproj`
- Delete: `POUs/spike/PRG_DfiSpikeLeitura.TcPOU` (and its `Compile`/`Folder` entries)

**Interfaces — Consumes:** `FB_DfiQuery` (Task 6), the GVL symbols (Task 2).

- [ ] **Step 1: Append `fbQuery : FB_DfiQuery;`** to `GVL_Dfi`, after `fbWriter`.
- [ ] **Step 2: In `MAIN`, after the `fbWriter` call:**
  - Copy `GVL_Dfi.stEstoqueAtual := stUltimoEstoque; GVL_Dfi.bEstoqueAtualValido := bEstoqueValido;`.
  - Call `GVL_Dfi.fbQuery(stConfig := GVL_Dfi.gCfg, sAgora := LEFT(F_DfiNowString(), 19), eWriterState := GVL_Dfi.fbWriter.eState, nBufferCount := GVL_Dfi.fbBuffer.nCount, stReq := GVL_Dfi.stQueryReq, stRes := GVL_Dfi.stQueryRes, aGrafico := GVL_Dfi.aGrafico, aContagem := GVL_Dfi.aContagem, aEventos := GVL_Dfi.aEventos);`.
  - Add diag lines `gDiag.nConsultas / nConsultaErros / sUltimoErroConsulta / eConsultaEstado` from `fbQuery` and `stQueryRes.eEstado`.
  - Remove the spike line and file.
- [ ] **Step 3: ⛳ CHECKPOINT — user, on the CX with the simulator or the real system publishing:**
  1. Build 0 errors, activate, all TcUnit suites green.
  2. In the XAE watch window, set `GVL_Dfi.stQueryReq.ePeriodo := HOJE` then `bConsultar := TRUE`. Paste `stQueryRes`, `aGrafico[1,1..5]`, `aContagem[1..3]`, `aEventos[1..3]`. Compare with `sqlite3` running the Task 4 SQL for the same `sDeEfetivo`/`sAteEfetivo`.
  3. Repeat with `ULTIMA_HORA`, `SETE_DIAS`, and `PERSONALIZADO` (valid, and with De ≥ Até).
  4. During a `SETE_DIAS` query, note `gDiag.nRowsWritten` (keeps rising) and `gDiag.nBufferCount` (does not grow). If it grows, apply spec §9.3's fallback before continuing.
- [ ] **Step 4: Commit** — `feat: integra FB_DfiQuery no MAIN e remove spike`.

---

### Task 8: HMI server on the CX + HMI project skeleton  ·  Haiku (docs) + user  ·  ⛳ CHECKPOINT

**Files:**
- Modify: `docs/comissionamento-rt-linux.md` (new section "HMI (TF2000)")
- Create (by the user, in XAE): `TwinCAT HMI Project/DfiHmi/**`; the `.sln` gains the project

- [ ] **Step 1: Write the doc section** (pt-BR, same style as the file) with these steps:
  1. On the CX: `sudo apt update && sudo apt install tf2000-hmi-server`, then `apt policy tf2000-hmi-server`. The version must be compatible with the PC's HMI Server 23.0.421 / Engineering 14.3.995.
  2. Start/enable the service as the package documents (`systemctl status` check).
  3. TF2000 trial license on the CX target (XAE → License).
  4. Open TCP 1010 (HTTP) and 1020 (HTTPS/publish) on the CX firewall, in the same nftables style the file already uses for the other ports.
  5. In XAE: Add → New Project → TwinCAT HMI Project, name `DfiHmi`, location `Banco-de-Dados/CX9240_DataFlowInventory/TwinCAT HMI Project/`.
  6. TwinCAT HMI Configuration → ADS → runtime `PLC1` = CX AmsNetId, port 851.
  7. Check that the `GVL_Dfi` symbols with `TcHmiSymbol.AddSymbol` show up as mapped. If not, map `stQueryReq`, `stQueryRes`, `aGrafico`, `aContagem`, `aEventos`, `stEstoqueAtual`, `bEstoqueAtualValido` by hand.
  8. Publish to the CX (`tchmipublish.config.json` host = CX IP, port 1020).
  9. Open `http://<ip-do-cx>:1010`.
- [ ] **Step 2: ⛳ CHECKPOINT — user:**
  - Do steps 1–9.
  - On `Desktop.view`, add a temporary stub: a TextBlock bound to `%s%ADS.PLC1.GVL_Dfi.stQueryRes.eEstado%/s%` and a button that writes `TRUE` to `%s%ADS.PLC1.GVL_Dfi.stQueryReq.bConsultar%/s%`.
  - Publish, click in the browser, and confirm the state goes `CONSULTANDO`→`CONCLUIDO`.
  - Paste the versions and the result.
  - Stop here if the package or version blocks it.
- [ ] **Step 3: Commit** the doc and the generated HMI project. Use `git status` to confirm no `.hmiframework/`, `.hmipkgs/`, `Packages/` or `tchmipublish.journal.json` gets staged (already gitignored). Message: `feat: esqueleto do projeto HMI DfiHmi + comissionamento TF2000`.

---

### Task 9: The "Estoque por período" view  ·  Sonnet 5.5  ·  ⛳ CHECKPOINT

**Files:**
- Modify: `TwinCAT HMI Project/DfiHmi/Desktop.view` (replaces the stub)

**Interfaces — Consumes:** symbol paths `ADS.PLC1.GVL_Dfi.<name>` for every Task 2 symbol; enum values from Task 2.

Write the view as plain HTML in the format of the reference views (`data-tchmi-type`, `%s%…%/s%` bindings, `<script data-tchmi-target-attribute="data-tchmi-trigger" type="application/json">` blocks with `WriteToSymbol` actions, `asyncWait: true`). All labels in pt-BR. Layout follows the sketch in spec §5.6. Fine positioning is free.

- [ ] **Step 1: Period bar**
  - Buttons **Última hora / Hoje / 7 dias**. Each `onPressed` writes `stQueryReq.ePeriodo` (Number 0/1/2), then `stQueryReq.bConsultar` (Boolean `true`).
  - Two `TcHmiTextbox` controls labeled **De** and **Até**, with placeholder `AAAA-MM-DD HH:MM:SS`. They are prefilled one-way from `stQueryRes.sDeEfetivo` / `sAteEfetivo`, so after a preset the user edits only a few digits.
  - Button **Consultar** writes `sDe`/`sAte` from the textboxes' `::Text`, then `ePeriodo := 3`, then `bConsultar := true`.
  - All 4 buttons have `IsEnabled` bound to `NOT stQueryRes.bOcupado`. Use a binding with the framework's negation/function, or a hidden helper if the designer requires it.
- [ ] **Step 2: Status line.**
  - Text by `stQueryRes.eEstado`: `Consultando…`; `OK — <nPontos> pontos, <nEventos> eventos`; `stQueryRes.sErro` in red for ERRO.
  - `mostrando <nEventos> de <nEventosTotal> eventos` when `bEventosTruncados`.
  - `sem dados no período` when CONCLUIDO and `nPontos = 0`.
  - A line `Período: <sDeEfetivo> → <sAteEfetivo> · 1 ponto = <nBucketSeg> s`.
- [ ] **Step 3: `TcHmiLineChart`.** *Line Graph Data* = `%s%ADS.PLC1.GVL_Dfi.aGrafico%/s%`. Three graphs named **Peça A**, **Peça B**, **Peça C**. X axis label **minutos desde o início**, Y axis **estoque**.
- [ ] **Step 4: Summary block.**
  - **Atual**: A/B/C from `stEstoqueAtual.nA/nB/nC`, showing `—` when `bEstoqueAtualValido = FALSE`.
  - **Mín** / **Máx**: from `stQueryRes.nMin*/nMax*`, showing `—` when the value is `-1`.
- [ ] **Step 5: Tables.**
  - `TcHmiDatagrid` **Contagem** with src data `aContagem`, columns Peça (`sPeca`), Evento (`sEvento`), Qtd (`nQtd`).
  - `TcHmiDatagrid` **Eventos (100 mais recentes)** with src data `aEventos`, columns Horário (`sTs`), Evento, Peça, Detalhe.
  - Show only the first `nContagens` / `nEventos` rows (filter empty `sTs`/`sEvento` rows, or bind the row count if the control supports it).
- [ ] **Step 6: ⛳ CHECKPOINT — user:**
  - Open the view in the XAE designer. It must load with no errors; fix anything the designer flags and let it re-save the file.
  - Publish to the CX, then in the browser run the scenarios added in Task 10 (each preset, valid/invalid custom, empty period, double click, a second browser).
  - Paste results and screenshots.
- [ ] **Step 7: Commit** — `feat: tela Estoque por periodo (grafico, resumo, contagem e eventos)`.

---

### Task 10: Docs + final review  ·  Haiku (docs) → Opus 5.5 (review)

**Files:**
- Modify: `docs/roteiro-testes-bancada.md`, `README.md`

- [ ] **Step 1: Bench scenarios** (pt-BR, same table/checklist format as the existing ones). Append to `roteiro-testes-bancada.md`: H1 each preset vs `sqlite3`; H2 custom valid; H3 custom invalid (De ≥ Até, `2026-02-30`, > 31 days) shows the exact error copy; H4 empty period ("sem dados"); H5 double click / two browsers (one query, last result shared); H6 a query during publishing doesn't stall the writer; H7 historian in ERROR or buffer > 16 → `historiador ocupado, tente de novo`.
- [ ] **Step 2: README.** Add the HMI to the file table (`TwinCAT HMI Project/DfiHmi`, `FB_DfiQuery`, the design and plan docs) and add one line on opening `http://<ip-do-cx>:1010`.
- [ ] **Step 3: Commit** — `docs: HMI estoque por periodo (roteiro de bancada, README)`.
- [ ] **Step 4: Final review (Opus 5.5)** over the whole branch range against the spec. Check:
  - every Global Constraint
  - the Review Focus list
  - `=>` bindings on all outputs
  - no large stack locals
  - writer untouched
  - only in-scope paths touched

  Then hand back to the user for the PR.

---

## Resultado do spike

_(preenchido na Task 1, Step 5: tipos confirmados, mudanças de SQL, versões da TF2000)_
