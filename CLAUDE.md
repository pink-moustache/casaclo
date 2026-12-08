# CLAUDE.md — casaclo

<!-- TRACK:inicio v3 (secção comum a todos os repositórios; fonte única: pink-moustache/o-track docs/templates/seccao-track.md; não editar à mão aqui, corre scripts/propagar-seccao-track.mjs) -->
## TRACK: onde o trabalho é registado

Este repositório faz parte do TRACK (https://track.oooooo.systems), onde a Inês vê o que depende dela e onde está cada projeto.
Projeto no TRACK: **CASA CLO**.

- **Claude**: usa o conector Supabase, projeto DECIMA-TRACK (`lqjwbokuwiptrrnfbqly`), ou o servidor MCP `track` no Claude Code. No início, corre `select track_ajuda();` e segue essas instruções. Para ver o projeto: `select track_projeto_estado('CASA CLO');`
- **Z e Orins**: servidor MCP `track` ou a API `/api/v1/agent/*` (ver `docs/AGENTES-CONVERSA.md` no `pink-moustache/o-track`).
- **Antes de construir**: antes de propor uma ferramenta, serviço ou integração nova, procura no mapa do universo O se já existe noutro produto: `select track_universo('<o que precisas>');` (ou a ferramenta MCP `track_universo`, ou `GET /api/v1/agent/universe?q=`). Se já existe, usa-o pelo contrato do `pink-moustache/o-interop`. Se não tem contrato, propõe-o no projeto interop. Não construas uma segunda versão do que outro produto já faz.
- Regista no TRACK no mesmo momento: uma tarefa por trabalho (`track_tarefa_nova`), progresso na conversa da tarefa (`agent_say`), decisões com a Inês (`track_dizer`, `agent_decide`) e, no fim, `track_tarefa_concluir` com o PR.
- **Prompts que aprendem**: os prompts (de Orins, bancadas, agentes, automatismos) são muito detalhados. A cada erro detetado escreve-se uma regra nova no prompt que o teria evitado, com a origem (caso, corrida ou tarefa, e o erro visto), e nunca se apaga uma regra em silêncio. Regra da Inês (07/12/2026).
- Missões para o Z são tarefas no TRACK com Dono `ZCode`, nunca ficheiros no Desktop.
- Merges e GOs pedem-se com `approvals_request` (botão em «O que depende de ti»). Não peças «integra» nem SQL para colar.
- Migrações de um projeto com base própria aplicam-se pelo release desse projeto ou por `approvals_request('MIGRATION', …)` com `p_target_ref` dessa base. Nunca `MIGRATION` sem `target_ref`: correria na base do TRACK (e o TRACK recusa-a, ver `docs/APPROVALS.md`).
<!-- TRACK:fim -->
