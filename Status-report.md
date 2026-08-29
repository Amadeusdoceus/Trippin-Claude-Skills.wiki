# Relatório de Status — Trippin

| Campo | Valor |
|---|---|
| **Tipo** | Relatório de status gerencial — atualizado a cada ciclo, não é parte da cadeia numerada `00→07` |
| **Base** | `00-visao-de-negocio-final.md`, `02-UXUI-spec.md`, `03-backlog.md` |
| **Atualização atual** | 2026-08-28 |
| **Atualização anterior** | — (primeira versão) |
| **Como manter** | A cada novo ciclo: atualizar seções 1–4 com o estado atual e adicionar uma linha em "Histórico" (seção 6). Não reescrever o histórico de ciclos passados. |

---

## 1. Resumo executivo

Projeto ainda **pré-código**. A base de documentação de produto está fechada e consistente: VN
final (`00-F`), spec de UX/UI (`02`) e backlog (`03`) todos alinhados à mesma fonte de verdade.
Nenhuma linha de código foi escrita. Estimativa preliminar: **~12 semanas até a V1**, a partir do
início da construção — número sujeito a confirmação de equipe (seção 4).

**Pendência que mais afeta o prazo real:** ainda não há equipe/cadência definida para converter a
estimativa em semanas de calendário reais (ver seção 4, nota de premissa).

---

## 2. Evolução desde a última atualização

Primeira versão deste relatório — cobre tudo feito até 2026-08-28:

- **Visão de Negócio consolidada** (`00-visao-de-negocio-final.md`): uniu a VN original e a
  revisão crítica em um único documento, resolvendo 7 lacunas (modelo de negócio, definição de
  "viagem concluída", premissa de aquisição, diferencial competitivo, risco de manutenibilidade,
  retenção de dados sensíveis, concorrência direta) e formalizando a integração de e-mail como
  capacidade de v2.
- **Spec de UX/UI reescrita** (`02-UXUI-spec.md`): trocou a fonte de verdade de `briefing.md` para
  `00-F` (decisão do stakeholder). Isso ampliou o escopo do MVP: entram Mapa, Docs (com
  inteligência), Galeria e Sugestões, que antes estavam fora de escopo.
- **Backlog reescrito** (`03-backlog.md`): 15 épicos, ~53 histórias com critério de aceite, incluindo
  épicos novos que não existiam antes (infraestrutura Supabase/GitHub Pages, Docs com inteligência,
  Mapa, Galeria, Sugestões, Retenção e privacidade).
- Nenhum código, protótipo ou infraestrutura foi criado ainda.

---

## 3. Próximos passos imediatos

**Decisões de negócio pendentes** (bloqueiam ou distorcem priorização, não bloqueiam início de
construção):
1. Modelo de negócio do Trippin — sem dono definido (`00-F` §14). Recomenda-se indicar um dono esta
   semana.
2. Confirmar com o stakeholder a leitura de "Sugestões" adotada em `02-UXUI-spec.md` §8 (MVP sem
   dados agregados, distinto de "Recomendações Trippin" de v2).
3. Confirmar moeda única por viagem no MVP — decisão tomada pela spec, não pela VN (`02` §0).

**Construção — Fase A do backlog (Fundação), nesta ordem:**
- E1 — Design system ("Golden Hour": tokens, componentes base, i18n).
- E2 — Infraestrutura (Supabase: Auth/DB/Storage/Edge Functions; GitHub Pages + CI de deploy; RLS).
- E3 — Autenticação e perfil (onboarding, código de usuário, CPF opcional).
- E4 — Viagens, convites e permissões.

E2 é o maior risco de atraso da Fase A: envolve decisões de schema e RLS que os épicos seguintes
dependem.

---

## 4. Roadmap semanal até a V1

> **Premissa desta estimativa (sem confirmação de equipe até esta data):** assume um time dedicado
> e estável, sem interrupções, capaz de fechar cada fase abaixo no prazo indicado. O backlog
> (`03`) é explícito em **não ter sizing nem cadência de time definida** — os números abaixo são um
> ponto de partida de planejamento, não um compromisso de prazo. Atualizar esta tabela assim que
> houver equipe alocada e velocidade real medida (mesmo que só depois da Fase A).

| Semanas | Fase (backlog `03`) | Épicos | Entrega observável ao final |
|---|---|---|---|
| 1–3 | A — Fundação | E1, E2, E3, E4 | Login funcional, criação/entrada em viagem, permissões — sem telas de conteúdo ainda |
| 4–5 | B — Esqueleto vertical mínimo | E5, E6-mín, E7-mín | Fluxo ponta a ponta: criar viagem → ver painel → 1 evento → 1 despesa |
| 6–7 | C — Diferencial central | E8 (Docs com inteligência) | Anexar um documento popula o cronograma, com confirmação humana — a promessa central da VN |
| 8–10 | D — Completar módulos | E6-completo, E7-completo, E9, E10, E11 | Cronograma e Despesas completos; Mapa, Galeria e Sugestões no ar |
| 11–12 | E — Infraestrutura transversal | E12, E13, E14, E15 | Offline, notificações, privacidade/retenção e observabilidade — critério de "visão atingida" da VN completo |

**Data-alvo estimada da V1:** ~2026-11-20 (12 semanas a partir de hoje, 2026-08-28) — **estimativa
de planejamento**, não uma data comprometida, pelas razões da premissa acima.

---

## 5. Evoluções mapeadas pós-V1 (v2+)

Da VN (`00-F` §8/§9), fora do backlog da V1, sem data por não terem prioridade nem estimativa
ainda:

- Integração com e-mail (Gmail/Outlook) — depende de verificação de escopo do Google e registro no
  Microsoft Graph, prazos fora do controle do time.
- Rastreamento de localização em tempo real.
- "Recomendações Trippin" com dados agregados de uso (depende de massa de usuários pós-V1).
- Preços ao vivo de hospedagem (depende de fechar parceria).
- Tradução completa dos 8 idiomas restantes (trabalho contínuo, não um marco único).

---

## 6. Histórico de atualizações

| Data | Resumo em uma linha |
|---|---|
| 2026-08-28 | Primeira versão — VN/UX/backlog consolidados, projeto ainda pré-código, roadmap preliminar de 12 semanas até V1 |
