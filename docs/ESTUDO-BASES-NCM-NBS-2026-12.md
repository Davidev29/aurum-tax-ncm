# Estudo completo das bases NCM e NBS — Reforma Tributária (LC 214/2025 e alterações)

> **Documento de mapeamento pronto para correção/implementação.**
> Gerado em **26/12/2026** a partir da árvore de trabalho do Aurum Tax NCM (v1.2.0,
> base embutida auditada em 26/11/2026) e da consulta às fontes oficiais
> (Planalto, Senado, STF, CGIBS, MDIC, Siscomex, CFF/SVRS, Receita Federal).
>
> Escopo: **bases de dados** (NCM, NBS, CNAE, classificação tributária/CFF),
> **Lei Complementar 214/2025 e suas alterações** (LC 227/2026, LC 235/2026,
> LC 242/2026), atos infralegais (Decretos 12.955/2026 e 13.194/2026,
> Resoluções CGIBS 6/13/23/2026, Res. Senado 61/2026) e a decisão do STF que
> adiou o início da cobrança para **01/03/2027**.
>
> Este documento **não altera código**; ele mapeia tudo o que precisa ser alterado,
> por quê, onde e em que ordem.

---

## 1. Resumo executivo

1. **A estrutura das bases está correta** (NCM 8 dígitos, NBS 2.00 9 dígitos,
   CNAE 7 dígitos, CST×cClassTrib do CFF, vínculos NCM×Classificação). O
   compilador (`scripts/build-base.mjs`) e o verificador (`scripts/verificar-build.mjs`)
   funcionam e a base embutida está versionada.
2. **O que envelheceu é o conteúdo**, não o formato:
   - Nomenclatura NCM vigente na base é de **22/09/2026** (Res. Gecex 926/2026);
     a tabela vigente em 20/11/2026 já tem 10.516 códigos e novas resoluções
     Gecex (963, 969, 977, 985/2026) publicadas em out/nov/2026.
   - NBS 2.00 segue vigente (Portaria Conjunta RFB/SCS 2.000/2018); o painel
     MDIC foi capturado em 11/11/2026 e não houve publicação de NBS 2.01.
   - Classificação tributária do CFF (164 referências, 2.335 vínculos NCM) é
     **manual** e pode ter sido revista desde 13/11/2026.
   - CNAE×Anexo Simples (1.090 CNAEs) é arquivo vivo do projeto e precisa de
     revisão frente à LC 242/2026 e aos novos anexos do Simples 2027/2028.
3. **Parâmetros de referência estão desatualizados** frente ao ato vigente:
   - `refCBS 11.3` (proposta do TCU, out/2026) → **Senado fixou 10,5%**
     (Res. Senado 61/2026, 09/12/2026).
   - `CBS_REF_PADRAO 8.8` (estimativa antiga da LC 214) → **10,5%** para 2027.
   - `refIBS 19` → a margem deixada pelo Senado é de **16,0 pontos** para o IBS
     (26,5% − 10,5%), não 19.
   - `refPorAno(2026)` usa CBS 0,1% → o correto é **0,9%** (LC 214/2025,
     art. 346).
   - `vigenciaInicio 2027-01-01` → a cobrança plena começa em **01/03/2027**
     (STF, 21/12/2026).
4. **Legislação referenciada no app está incompleta**: faltam LC 227/2026,
   LC 235/2026, LC 242/2026, Decreto 13.194/2026, Res. CGIBS 13/2026 e
   23/2026, Res. Senado 61/2026 e a decisão do STF.
5. **Simples Nacional**: a LC 242/2026 e a CGSN (ago/2026) incorporaram IBS/CBS
   aos anexos 2027/2028 (início da cobrança 01/03/2027, não 01/01/2027).
   O módulo Simples do app precisa revisar datas, percentuais e a opção
   híbrida.

---

## 2. Estado atual das bases (árvore, 26/11/2026)

| Artefato (`public/base/`) | Contagem | Fonte | Captura |
|---|---|---|---|
| `nomenclatura.json` | 15.156 itens | Siscomex (Res. Gecex 926/2026) | 22/09/2026 |
| `reforma.json` (vínculos NCM) | 2.335 | CFF/SVRS (LC 214/2025) | 13/11/2026 |
| `classificacao-tributaria.json` | 164 ref. / 132 cClassTrib / 17 CST | CFF/SVRS | 13/11/2026 |
| `cnae.json` | 1.090 CNAEs | Arquivo vivo do projeto | — |
| `cnae-nbs.json` | 6.641 links (508 CNAEs) | qualclasstrib.com.br (não-oficial) | 24/11/2026 |
| `classificacoes-consolidadas.json` | 1.145 templates | Derivado | 26/11/2026 |
| `nbs-nomenclatura.json` | 3.239 posições (919 folhas) | MDIC Power BI (NBS 2.00) | 11/11/2026 |
| `nbs-depara.json` | 1.391 linhas (876 mapeadas) | MDIC Correlações | 13/11/2026 |
| `parametros.json` | IBS 19 / CBS 11.3 | Espelho editável | 26/11/2026 |
| `MANIFEST.json` | metadados + sha256 | Gerado | 26/11/2026 |

Fontes vivas em `bases-fonte/` (ver `bases-fonte/README.md` §1 e `FONTES.json`).

---

## 3. Mudanças legais relevantes (cronologia)

### 3.1 Lei Complementar 214/2025 (base)

- Institui IBS, CBS e IS; substitui PIS, Cofins, IPI, ICMS, ISS (EC 132/2023).
- Anexos I–XV (bens) e Anexo II (serviços/NBS) definem reduções (0/30/40/50/60/70/80/100).
- Arts. 127 (30%), 128 (60%), 135 (60% alimentos), 137, 158 (60% reabilitação),
  261 (50%/70%), 275–289 (40%), 308 (Prouni 60/100) — referenciados na UI
  (`src/ui/ncm-resultado.tsx`, `src/ui/servicos.tsx`).
- Transição: 2026 ano-teste (IBS 0,1% + CBS 0,9%); 2027–2033 transição;
  2033 regime pleno (26,5% combinado).

### 3.2 Alterações à LC 214/2025

| Ato | Data | O que mudou | Impacto no app |
|---|---|---|---|
| **LC 227/2026** | 13/01/2026 | Institui CGIBS; PNCT; split payment opcional; consulta escrita (art. 323-A); alterou grande número de dispositivos da LC 214; renumerou artigos | Verificar se arts. referenciados (127,128,135,137,158,261,275–289,308) foram renumerados ou alterados. Adicionar à lista de legislação. |
| **LC 235/2026** | 2026 | Ajustes na suspensão de exportação de produtos agropecuários e no cálculo da carga dos combustíveis | Revisar anexos de combustíveis (arts. 172+) e exportação. |
| **LC 242/2026** | 18/12/2026 | Transporte aéreo (crédito depende da cia. aérea); reciclagem (crédito presumido CBS 7%→9,5%); exclusão de incentivos culturais/esportivos da receita do Simples/MEI; Simples: IBS/CBS nos anexos 2027/2028; créditos diferidos | Módulo Simples (anexos, percentuais, opção híbrida). Lista de legislação. |

### 3.3 Atos infralegais

| Ato | Data | Impacto |
|---|---|---|
| Decreto 12.955/2026 | 29/04/2026 | Regulamento da CBS (base de cálculo, créditos, regimes específicos). Referenciado no app. |
| Decreto 13.194/2026 | 02/12/2026 | Altera o regulamento da CBS (Regulamento 2.0): brindes/doações, NF-e com erro, imóveis, créditos de estoque. **Adicionar.** |
| Res. CGIBS 6/2026 | 30/04/2026 | Regulamento do IBS. Referenciado. |
| Res. CGIBS 13/2026 | 22/07/2026 | Altera o Regulamento do IBS. **Adicionar.** |
| Res. CGIBS 23/2026 | 02/12/2026 | Altera a Res. CGIBS 6/2026 (brindes, NF-e, imóveis, créditos). **Adicionar.** |
| Portaria Conjunta MF/CGIBS 7/2026 | 30/04/2026 | Disposições comuns CBS/IBS. |
| Res. Senado 61/2026 | 09/12/2026 | Fixa alíquota de referência da CBS em **10,5%** para 2027 (TCU havia calculado 11,3%). **Crítico para parâmetros.** |
| STF (Toffoli), 21/12/2026 | 21/12/2026 | Homologa acordo: cobrança da CBS, novas alíquotas do IBS e IS adiada para **01/03/2027** (excepcional, única, improrrogável). Período de testes até 28/02/2027. |

### 3.4 NCM/NBS (fontes oficiais)

- **NCM**: Mercosul, 8 dígitos. Tabela vigente no app é de 22/09/2026
  (Res. Gecex 926/2026). Novas resoluções Gecex publicadas em out/nov/2026
  (963, 969, 977, 985/2026) alteraram a tabela. Siscomex publica a tabela vigente
  (endpoint público).
- **NBS**: 2.00 (Portaria Conjunta RFB/SCS 2.000/2018), publicada via painel MDIC
  (Power BI). Sem NBS 2.01 publicada até 26/12/2026. Comitê Gestor da NBS/NEBS
  instituído pela Portaria Interministerial MDIC/MF 163/2026 (jan/2026) recebe
  propostas de alteração. A NBS usada na LC 214/2025 é a 2.00.
- **CFF/SVRS**: classificação tributária (CST×cClassTrib) e exportação NCM da
  Reforma. Fonte manual (portal exige sessão). Pode ter sido revista.
- **CNAE**: 7 dígitos, mapeamento Simples (CNAE×Anexo) é arquivo vivo do projeto.

---

## 4. O que precisa mudar — por base

### 4.1 NCM (`public/base/nomenclatura.json` + `reforma.json`)

| # | Item | Por quê | Ação |
|---|---|---|---|
| N1 | Atualizar `Tabela_NCM_Vigente_*.json` | Base está em 22/09/2026; tabela vigente em 20/11/2026 tem 10.516 códigos e novas resoluções Gecex | Rodar `npm run fontes:sync -- --only=ncm` (baixa, versiona, move anterior para `.historico/`) e depois `npm run base` |
| N2 | Revalidar vínculos NCM×Classificação (2.335) | Se a nomenclatura mudou, podem surgir NCMs sem vínculo ou vínculos com código extinto | `npm run base` regenera `reforma.json`; checar `MANIFEST.ncmSemNomenclatura` (hoje 6) e `codigosIgnorados` |
| N3 | Atualizar `EXPECTED_NCM` / contagens em `scripts/verificar-build.mjs` | O verificador falha se a contagem divergir | Só após confirmar que a nova fonte está correta (README §5) |
| N4 | Reexecutar `scripts/mapear-familias-ncm.mjs` | Herança por família (SH6/SH4/capítulo) depende da nomenclatura vigente | Rodar e revisar `docs/MAPEAMENTO-HIERARQUICO-NCM.md` |
| N5 | Validar herança por família | Novos códigos podem mudar cobertura/unanimidade por prefixo | Revisar limiares em `src/domain/services/hierarquia-fiscal.ts` |
| N6 | Revisão jurídica dos anexos (I–XV) | LC 227/235/242 podem ter alterado anexos (combustíveis, resíduos, transporte aéreo) | Conferir `reforma_tributaria_por_ncm.json` (CFF) contra o texto compilado |

### 4.2 NBS (`public/base/nbs-nomenclatura.json` + `nbs-depara.json`)

| # | Item | Por quê | Ação |
|---|---|---|---|
| B1 | Re-sincronizar NBS oficial (MDIC Power BI) | Painel capturado em 11/11/2026; Comitê Gestor pode ter publicado revisão | `npm run fontes:sync -- --only=nbs` e `npm run base` |
| B2 | Re-sincronizar DE-PARA 1.1↔2.0 | CSV bruto não mudou, mas o sync normaliza | `npm run fontes:sync -- --only=depara` |
| B3 | Verificar se NBS 2.01 foi publicada | Se publicada, migração dos 122 vínculos e da nomenclatura | Monitorar MDIC; hoje não existe NBS 2.01 |
| B4 | Revalidar os 122 vínculos NBS (Anexo II/IX) | Dependem do CFF; se o CFF reviu, os códigos podem mudar | Baixar `NBS SERVIÇOS.json` novo do CFF e rodar `npm run base` |
| B5 | Ponte CNAE→NBS (qualclasstrib) | Fonte não-oficial; pode estar desatualizada | Re-capturar se o volume justificar (ver `docs/nbs-avaliacao-2026-11.md` §9) |
| B6 | Busca textual sobre a nomenclatura oficial | Hoje a busca NBS só varre os 122 vínculos | Próximo passo sugerido (não bloqueante) |

### 4.3 Classificação tributária (CFF/SVRS)

| # | Item | Por quê | Ação |
|---|---|---|---|
| C1 | Baixar `classificacao_tributaria.json` novo | Fonte manual; >120 dias dispara aviso no sync | Portal CFF → Classificação Tributária → exportar JSON |
| C2 | Baixar `reforma_tributaria_por_ncm.json` novo | Vínculos NCM/NBS×CST×cClassTrib (2.335) | Mesmo portal CFF |
| C3 | Conferir novos CST/cClassTrib | LC 227/235/242 e CGIBS podem ter criado novos códigos | Comparar contagens (hoje 17 CST / 132 cClassTrib / 164 ref.) |
| C4 | Atualizar `bases-fonte/README.md` e `docs/fontes-oficiais-nbs.md` | Documentar novas contagens e datas | Editar após a recompilação |

### 4.4 CNAE (Simples Nacional)

| # | Item | Por quê | Ação |
|---|---|---|---|
| A1 | Revisar `CNAE X ANEXO.json` | LC 242/2026 e CGSN (ago/2026) alteraram anexos/percentuais do Simples 2027/2028 | Revisar mapeamento CNAE→Anexo + Fator R |
| A2 | Atualizar anexos do Simples no código | O app referencia anexos I–V (LC 123) e Anexos XVIII–XXII (LC 214) para 2027/2028 | Ver `src/simples/` e `docs/PROMPT_TECNICO_CALCULADORA_SIMPLES_NACIONAL.md` |
| A3 | Início da cobrança 01/03/2027 | STF adiou de 01/01/2027 para 01/03/2027 | Ajustar datas nos cálculos do Simples (IBS/CBS dentro do DAS) |

---

## 5. Parâmetros de referência (IBS/CBS) — correções necessárias

Arquivos: `src/domain/constants/parametros.ts`, `src/domain/constants/index.ts`,
`src/domain/services/cnae-nbs.ts`, `public/base/parametros.json`.

| Constante | Valor atual | Valor correto | Fonte | Por quê |
|---|---|---|---|---|
| `PARAMETROS_REF.refIBS` | 19 | **16,0** | Senado (Res. 61/2026): 26,5% − 10,5% | A margem deixada para o IBS é de 16,0 pontos, não 19 |
| `PARAMETROS_REF.refCBS` | 11,3 | **10,5** | Res. Senado 61/2026 (09/12/2026) | Senado fixou 10,5% (TCU havia calculado 11,3%) |
| `PARAMETROS_REF.soma` | 30,3 | **26,5** | LC 214/2025 (parâmetro legal) | 16,0 + 10,5 = 26,5 |
| `PARAMETROS_REF.vigenciaInicio` | 2027-01-01 | **2027-03-01** | STF (21/12/2026) | Cobrança plena adiada para 01/03/2027 |
| `PARAMETROS_REF.ato` | LC 214/2025 | LC 214/2025 + Res. Senado 61/2026 + STF 21/12/2026 | — | Rastreabilidade |
| `REF_DEFAULT` (index.ts) | `{ IBS: 19, CBS: 11.3 }` | `{ IBS: 16, CBS: 10.5 }` | Idem | Usado em `refPorAno` para 2033 e transição |
| `CBS_REF_PADRAO` (cnae-nbs.ts) | 8,8 | **10,5** | Res. Senado 61/2026 | 2027: CBS plena (não 8,8%) |
| `refPorAno(2026)` CBS | 0,1 | **0,9** | LC 214/2025, art. 346 | Ano-teste: CBS 0,9% + IBS 0,1% |
| `refPorAno(2027)` CBS | `CBS_REF_PADRAO` (8,8) | **10,5** (após correção) | Idem | — |

**Atenção**: `REF_DEFAULT` e `CBS_REF_PADRAO` são estimativas de referência.
A calibragem anual do IBS é feita pelos Estados/Municípios; o valor de 16,0
é a margem legal, não a alíquota final fixada. Manter o banner de fallback
(`BANNER_REF_FALLBACK`) e o aviso de estimativa na UI.

**Testes a atualizar** (assertam os valores antigos):
- `tests/auditoria-ncm.test.ts:263` — `REF_DEFAULT` {19, 11.3}
- `tests/calculo-gates.test.ts:45` — `REF_DEFAULT.CBS` 11.3
- `tests/agente4-smoke.test.ts:18` — validação de `parametros.json`
- `tests/cnae-nbs-motor.test.ts:232-243` — `refPorAno(2026)` e `refPorAno(2033)`

---

## 6. Simples Nacional — revisões necessárias

Arquivos: `src/simples/`, `src/simples-projection/`, `docs/PROMPT_TECNICO_CALCULADORA_SIMPLES_NACIONAL.md`.

| # | Item | Por quê | Ação |
|---|---|---|---|
| S1 | Início da cobrança IBS/CBS no Simples | STF adiou para 01/03/2027 | Ajustar datas (hoje assume 01/01/2027 / 01/03/2027 parcial) |
| S2 | Anexos 2027/2028 (XVIII–XXII) | LC 214/2025 + LC 227/2026 + LC 242/2026 | Conferir percentuais de partilha (CBS/IBS) nos anexos |
| S3 | Opção híbrida (recolher IBS/CBS por fora) | CGSN (ago/2026) regulamentou a opção em setembro/março | Implementar regras de opção e exclusão da receita |
| S4 | Sublimite R$ 3,6M passa a incluir IBS | CGSN | Ajustar cenários de sublimite |
| S5 | Exclusão de incentivos culturais/esportivos da receita | LC 242/2026 | Ajustar base de cálculo do RBT12 |
| S6 | Trava ISS 5% + redistribuição | LC 123 + Reforma | Revalidar contra LC 242 |
| S7 | Dados de teste/expectativas | Testes do Simples assertam percentuais antigos | Atualizar testes após S1–S6 |

---

## 7. Módulo de Legislação (`src/pages/Legislacao.tsx`, `src/ui/ModalLegislacao.tsx`)

Adicionar à lista in-app (hoje: LC 214/2025 + Decreto 12.955/2026 + Res. CGIBS 6/2026 +
RICMS-CE + portais):

- LC 227/2026 (CGIBS, PNCT, split payment, consulta)
- LC 235/2026 (ajustes: exportação agro, combustíveis)
- LC 242/2026 (transporte aéreo, reciclagem, Simples, incentivos culturais)
- Decreto 13.194/2026 (Regulamento 2.0 da CBS)
- Res. CGIBS 13/2026 e 23/2026
- Portaria Conjunta MF/CGIBS 7/2026
- Res. Senado 61/2026 (CBS 10,5%)
- Decisão do STF (Toffoli, 21/12/2026) — início 01/03/2027

Atualizar também `build/LICENCA.txt`, `build/LICENCA.rtf` e `scripts/gen-contrato.py`
(referências a "Decreto 12.955/2026, Res. CGIBS 6/2026").

---

## 8. Mapa de arquivos a alterar (pronto para implementação)

### 8.1 Dados / bases

| Arquivo | Ação |
|---|---|
| `bases-fonte/Tabela_NCM_Vigente_*.json` | Substituir pelo download mais recente (sync) |
| `bases-fonte/classificacao_tributaria.json` | Baixar do CFF (manual) |
| `bases-fonte/reforma_tributaria_por_ncm.json` | Baixar do CFF (manual) |
| `bases-fonte/CNAE X ANEXO.json` | Revisar manualmente |
| `bases-fonte/NBS SERVIÇOS.json` | Revalidar contra CFF |
| `bases-fonte/NBS 2.00 (oficial).json` | Re-sincronizar |
| `bases-fonte/NBS DE-PARA (oficial).json` | Re-sincronizar |
| `public/base/*` | Regenerar via `npm run base` |
| `public/base/MANIFEST.json` | Regenerado (contagens/sha256) |
| `bases-fonte/FONTES.json` | Regenerado pelo sync |

### 8.2 Código

| Arquivo | Ação |
|---|---|
| `src/domain/constants/parametros.ts` | Atualizar `PARAMETROS_REF` (IBS 16, CBS 10,5, soma 26,5, vigência 01/03/2027, ato) |
| `src/domain/constants/index.ts` | Atualizar `REF_DEFAULT` |
| `src/domain/services/cnae-nbs.ts` | Atualizar `CBS_REF_PADRAO` (10,5) e `refPorAno(2026)` (CBS 0,9) |
| `src/domain/services/hierarquia-fiscal.ts` | Revalidar herança após nova nomenclatura |
| `src/simples/*` | Datas/anexos/opção híbrida (S1–S6) |
| `src/ui/ncm-resultado.tsx`, `src/ui/servicos.tsx` | Verificar arts. referenciados |
| `src/pages/Legislacao.tsx` | Adicionar novos atos (§7) |
| `scripts/verificar-build.mjs` | Atualizar contagens esperadas após recompilação |

### 8.3 Documentação

| Arquivo | Ação |
|---|---|
| `README.md` | Atualizar tabela de legislação e contagens |
| `build/LICENCA.txt`, `build/LICENCA.rtf` | Adicionar novos atos |
| `scripts/gen-contrato.py` | Adicionar novos atos |
| `docs/MAPEAMENTO-HIERARQUICO-NCM.md` | Regenerar após `mapear-familias-ncm.mjs` |
| `docs/nbs-avaliacao-2026-11.md` | Anotar re-sincronização |
| `docs/fontes-oficiais-nbs.md` | Atualizar datas/contagens |

### 8.4 Testes

| Arquivo | Ação |
|---|---|
| `tests/auditoria-ncm.test.ts` | `REF_DEFAULT` {16, 10.5} |
| `tests/calculo-gates.test.ts` | `REF_DEFAULT.CBS` 10.5 |
| `tests/agente4-smoke.test.ts` | Validar `parametros.json` com novos valores |
| `tests/cnae-nbs-motor.test.ts` | `refPorAno(2026)` CBS 0,9; `refPorAno(2033)` {16, 10.5} |
| Testes do Simples | Atualizar percentuais/datas |

---

## 9. Ordem de execução recomendada

1. **Sincronizar fontes automáticas**:
   `npm run fontes:sync` (NBS oficial + DE-PARA + NCM Siscomex).
2. **Baixar fontes manuais** (CFF: `classificacao_tributaria.json`,
   `reforma_tributaria_por_ncm.json`, `NBS SERVIÇOS.json`).
3. **Revisar** `CNAE X ANEXO.json` e `NBS SERVIÇOS.json`.
4. **Recompilar**: `npm run base` → checar `MANIFEST.json` e avisos.
5. **Revalidar herança**: `node scripts/mapear-familias-ncm.mjs`.
6. **Atualizar constantes** (§5) e **código** (§8.2).
7. **Atualizar documentação** (§8.3) e **testes** (§8.4).
8. **Atualizar contagens** em `scripts/verificar-build.mjs` (só após confirmar).
9. **Validar**: `npm run typecheck && npm test`.
10. **Gerar instalador**: `npm run dist:win`.

---

## 10. Riscos e limitações

- **Nomenclatura NCM muda com frequência** (resoluções Gecex). A contagem
  esperada (2.335 vínculos, 15.156 itens) pode divergir; não atualizar o
  verificador antes de confirmar a fonte.
- **CFF é manual** (portal com sessão). Se estiver >120 dias, o sync avisa mas
  não baixa. Risco de base desatualizada silenciosamente.
- **NBS não tem API oficial**; o painel MDIC (Power BI) é a publicação. Se o
  endpoint mudar, o sync falha sem tocar no artefato vigente (fail-safe).
- **Alíquotas de referência são estimativas**; a calibragem anual do IBS é dos
  Estados/Municípios. Manter o banner de fallback.
- **STF adiou para 01/03/2027** de forma excepcional e improrrogável; se houver
  nova prorrogação, revisar datas (S1, A3).
- **LC 227 renumerou artigos**; as referências hardcoded (127, 128, 135, 137,
  158, 261, 275–289, 308) devem ser conferidas contra o texto compilado.
- **DE-PARA NBS tem 1 linha inconsistente** (1.0119.10.00 → 1.0105.21.00,
  código inexistente) — mantida fiel à fonte, sinalizada como aviso.

---

## 11. Checklist de execução (marcar ao implementar)

- [ ] Fontes automáticas sincronizadas (`fontes:sync`)
- [ ] Fontes manuais baixadas (CFF)
- [ ] `npm run base` executado sem erros
- [ ] `MANIFEST.json` revisado (contagens, sha256)
- [ ] Herança NCM revalidada (`mapear-familias-ncm.mjs`)
- [ ] Constantes de referência atualizadas (§5)
- [ ] `refPorAno(2026)` corrigido (CBS 0,9%)
- [ ] Simples atualizado (datas/anexos/opção híbrida)
- [ ] Legislação atualizada (novos atos)
- [ ] Documentação atualizada
- [ ] Testes atualizados e verdes
- [ ] `verificar-build.mjs` atualizado (contagens)
- [ ] `npm run typecheck && npm test` verdes
- [ ] Instalador gerado (`dist:win`)

---

## 12. Fontes consultadas

- Planalto — LC 214/2025 compilada (com alterações LC 227/2026 e LC 235/2026):
  https://www.planalto.gov.br/ccivil_03/leis/lcp/lcp214.htm
- Planalto — LC 227/2026: https://portaldalegislacao.presidencia.gov.br/ccivil_03/leis/lcp/lcp227.htm
- Planalto — LC 242/2026: https://portaldalegislacao.presidencia.gov.br/ccivil_03/leis/lcp/lcp242.htm
- Senado — Res. 61/2026 (CBS 10,5%): https://www12.senado.leg.br/noticias/materias/2026/12/09/...
- STF — homologação do adiamento para 01/03/2027 (Toffoli, 21/12/2026)
- CGIBS — Regulamentos: https://cgibs.gov.br/regulamentos (Res. 6, 13, 23/2026)
- MDIC — NBS: https://www.gov.br/mdic/pt-br/assuntos/sdic/comercio-e-servicos/nbs-...
- Siscomex — Nomenclatura NCM: https://portalunico.siscomex.gov.br/classif/
- CFF/SVRS — Classificação Tributária: https://dfe-portal.svrs.rs.gov.br/Cff
- Receita Federal — NCM download: https://www.gov.br/receitafederal/pt-br/assuntos/aduana-e-comercio-exterior/classificacao-fiscal-de-mercadorias/download-ncm-...
- Portal NF-e — tabelas (NCM, CBS, IS): https://www.nfe.fazenda.gov.br/portal/...
- CGSN — Simples Nacional e Reforma: https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/agosto/...

---

*Documento gerado para servir de base de implementação. Não altera código por si só;
as mudanças devem ser aplicadas conforme a ordem da §9 e validadas pela §11.*
