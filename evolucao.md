---
tipo: projeto
titulo: "Evolução do Radar Toga (changelog do prompt e aprendizados)"
data: 2026-09-29
fonte: "C:\Users\lucia\OneDrive\Área de Trabalho\radar-toga-v6.md (seção 2.4, semente)"
status: bruto
---

# Evolução do Radar Toga
Hub: [[00-radar-toga-v6]]. Narrativa V1–V4 em [[radar-toga]].

## Versões
- V1–V4: ver nota narrativa [[radar-toga]]
- V5 (21/09): pivô de notícia de Judiciário para dica de IA útil
- V5.1 (~28/09): padrões esgotados
- V5.2 (29/09 13:20 UTC): regra dura de 7 dias
- V5.3 (29/09 13:35 UTC): ordem de busca Anthropic → OpenAI → Google → terceiros
- V6 (29/09): memória em vault, teste de primeira aparição, fontes primárias, notícia só em dias fixos, ciclo de feedback. **APLICADA em 29/09/2026 (~15:30 UTC)** via RemoteTrigger update: modelo claude-sonnet-5-5, tools WebSearch/WebFetch/Read/Write/Edit/Bash, repo lucianoneiva02/radar-toga anexado, notificação e-mail+push. Rollback: prompts-anteriores/prompt-v5.3.md. Pendente: confirmar permissão de push em main
- V6.1 (29/09 ~15:53 UTC): novidade todos os dias (sem técnica nem banco de pautas), varredura de perfis e newsletters como pista, Microsoft entra nas fontes primárias, fallback = "SEM NOVIDADE QUALIFICADA HOJE". Aplicada na rotina NOVA trig_019MqpmvHxW9w2PcFxx4Vfhv (desativada até teste). Motivo: edição de teste de 29/09 ensinou técnica de prompt; Luciano quer novidade. Texto em prompt-v6.1.md

## Aprendizados do feedback
<!-- a rotina anexa aqui: data | sinal observado | ajuste aplicado -->
2026-10-02 | Sem feedback em 29/09 e 30/09 (grupo silencioso); 01/10 ainda sem registro | Sem sinal para ajustar; manter pauta pelo critério de impacto e evitar tom genérico (Luciano rejeitou Meetings em 02/10)
2026-10-02 | Feedback 01/10 (Gemini skills): 4 respostas em ~1h, tom positivo e de visão de mercado, 0 já conheciam, 0 testaram, sem dúvida de uso | Preferir pautas com ação testável no escritório e com aplicação clara, não só visão de mercado; corrige a linha anterior (01/10 agora tem registro)
2026-10-05 | Sem feedback novo registrado para 02/10 (v1 rejeitada e v2) | Dia sem pauta qualificada: não forçar; priorizei fonte primária e descartei repetição de padrão (Gemini skills, Copilot/PowerPoint)
2026-10-06 | Sem feedback novo registrado para 05/10 (sem edição) nem 02/10 | Dia sem pauta qualificada: não forçar; varredura das 4 fontes primárias sem item novo
2026-10-07 | Sem feedback novo registrado para 02/10, 05/10, 06/10 | Dia sem pauta qualificada: não forçar; Nano Banana 2.1 descartado por falta de data primária e uso no escritório
2026-10-08 | Sem feedback novo registrado para 02/10 a 07/10 (07/10 foi sem edição) | Voltei a pautar: capacidade nova de grande alcance com uso testável; evitei tom genérico, teste com dados fictícios sugerido
2026-10-09 | Sem feedback novo registrado para 05/10 a 08/10 | Voltei a pautar com capacidade nova e uso concreto (áudio de cliente, gravação de reunião); evitei repetir o enquadramento genérico do Meetings
2026-10-12 | Sem feedback novo registrado para 08/10 e 09/10 | Pautei agente com uso testável (colega de equipe no Workspace), disponibilidade dita com cautela
2026-10-13 | Sem feedback novo registrado para 08/10, 09/10 e 12/10 (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Muse Wonder descartado por ser só API/dev e EUA/Canadá
2026-10-14 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei capacidade nova com uso testável; dita disponibilidade honesta (Motion só Team/Enterprise)
2026-10-15 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Argon descartado (1ª aparição 30/09, modelo)
2026-10-16 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; GPT-Live 1.1 e extensão Chrome descartados por 1ª aparição antiga
2026-10-19 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei agente com uso testável; disponibilidade dita com honestidade (só Pro, sem limites informados)
2026-10-20 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Copilot for Legal descartado (vertical jurídico + Word)
2026-10-21 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei capacidade nova de grande alcance (privacidade de chat) com disponibilidade e limites honestos
2026-10-22 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei agente proativo de grande alcance; disponibilidade honesta (waitlist, Pro/Max EUA, mesmo limite do plano)
2026-10-23 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Customize do Gemini descartado (menu sobre Skills já publicado)
2026-10-26 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; OneDrive Copilot descartado (preview desde ago/set, licença Copilot)
2026-10-27 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; GPT-6.1 Terra descartado (modelo sem capacidade específica)
2026-10-28 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; iCloud plugins do ChatGPT descartado (1ª aparição incerta, nicho)
2026-10-29 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei capacidade nova específica de agente já conhecido (texting do dot), disponibilidade e risco de terceiro (Linq) ditos com honestidade
2026-10-30 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Gemini edição de arquivos descartado (padrão editor de documento, geração desde abr/2026)
2026-11-02 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; troca de contas no ChatGPT mobile descartada (incremental)
2026-11-03 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; message threads (API) e Enterprise smart reports descartados
2026-11-04 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; conectores financeiros e Nonprofits do Claude descartados (nicho)
2026-11-05 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei capacidade nova de grande alcance (GIF e referências salvas no ChatGPT) com disponibilidade e lacuna de limites ditas com honestidade
2026-11-06 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Personal Finance (EUA, pessoal) e Canvas sketch-to-app (recurso existente) descartados
2026-11-09 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Muse Spaces (consumo) e GPT-6 Sol/Luna (modelo) descartados
2026-11-10 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei modelo novo de grande alcance com capacidade e oferta; evitei enquadramento só de velocidade/preço; disponibilidade e viés de testadores ditos
2026-11-11 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei capacidade nova de colaboração (Whiteboards) com uso concreto; beta e limites não informados ditos com honestidade
2026-11-12 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; multi-agent Fable 5.2 (dev) descartado, OpenAI/Google inacessíveis
2026-11-13 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei agente de grande alcance com uso testável; disponibilidade (beta Team/Enterprise, só Google Meet) e restrições ditas com honestidade
2026-11-16 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; ChatGPT Wallet (Pro EUA, consumo) e guia always-on agents (dev) descartados
2026-11-17 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Anthropic/Microsoft sem item novo, OpenAI/Google inacessíveis
2026-11-18 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Copilot Ignite descartado (1ª aparição 25/09, Office in Copilot é padrão esgotado) e Desktop release channel (config de app)
2026-11-19 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Claude Data GA descartado por repetir Dashboards de 14/10
2026-11-20 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei modelo novo pela capacidade (template por print, pesquisa multi-fonte), não por preço/velocidade; disponibilidade (Work, admin Enterprise) e fonte dos benchmarks ditas
2026-11-23 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; computer use Team/Enterprise descartado (1ª aparição 23/03, padrão esgotado)
2026-11-24 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; ZDR Platform e Gemini 4 Neon descartados
2026-11-25 | Sem feedback registrado desde 01/10 (feedback.md só até 30/09) | Pautei capacidade nova de ação testável no escritório (app a partir de artefato que o mentorado já criou)
2026-11-26 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Reflect descartado (1ª aparição 09/07)
2026-11-27 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Copilot Ignite (17/11) fora da janela, entrada sem título da Anthropic inverificável
2026-11-30 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; nada novo em Anthropic/Microsoft desde 24/11, OpenAI/Google inacessíveis
2026-12-02 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Apple Watch e Android Auto descartados (consumo)
2026-12-03 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; dots/1Password descartados por 1ª aparição antiga e expansão de plano
2026-12-04 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Purview GA, auto-connect GA e Design descartados (GA/admin/produto antigo)
2026-12-07 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; MCP skills (13d) e Gemini 4 Neon (19d) descartados por janela
2026-12-08 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; edição de plugins no ChatGPT e Composer predictions descartados (incremental/Pro)
2026-12-09 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Claude Tag GA (Slack) e QuickBooks (1ª aparição fev/2026) descartados
2026-12-10 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei capacidade nova de colaboração em Claude (Explore); disponibilidade por plano e risco de dados na cópia ditos com honestidade
2026-12-11 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Duet GA descartado (mudança de status, já pautado 22/10)
2026-12-14 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; VS Code terminal, Dispatch retirado e Duet GA descartados
2026-12-15 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei capacidade específica do conector M365 (arquivo completo), disponibilidade e lacuna de limites ditas com honestidade
2026-12-16 | Feedback.md sem registro desde out/2026 (nenhuma entrada para as edições recentes) | Sem sinal; pautei capacidade nova de grande alcance com uso testável, só a capacidade (áudio/vídeo), sem benchmark
2026-12-17 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Sign in with Claude descartado (login, auto-connect desde 03/11)
2026-12-18 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei capacidade nova de grande alcance (ditado em qualquer app), disponibilidade e limite de admin ditos com honestidade
2026-12-21 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei capacidade nova de voz com limite de uso jurídico dito com honestidade
2026-12-22 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei modelo novo só pelas capacidades (gráficos/documentos, volume, tarefa longa), sem benchmark; limites e Enterprise desligado ditos
2026-12-23 | Sem feedback novo registrado (feedback.md só até 01/10) | Pautei capacidade nova em Projects (agente/colaboração), só a capacidade; beta, planos e privacidade entre projetos ditos com honestidade
2026-12-24 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Gemini agent (10 dias, sem primária) e dot no Apple Watch descartados
2026-12-25 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; Helium e Voyager sem primária, Conjectures com 8 dias
2026-12-29 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; candidatos só em secundárias, changelog Claude sem entradas novas
2026-12-30 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; voz com tarefas de arquivo (19 dias) e candidatos sem primária descartados
2026-12-31 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; candidatos só em secundárias e fora da janela de 7 dias
2027-01-01 | Sem feedback novo registrado (feedback.md só até 01/10) | Dia sem pauta qualificada: não forçar; OpenAI abriu via Firecrawl (última 23/12), tudo fora dos 7 dias
