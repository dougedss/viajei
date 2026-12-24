# Viajei

PWA offline-first, em pt-BR, para planejar e seguir roteiros de viagem de carro; estudo do Douglas.

Este projeto segue o padrão Gestores. As regras estão em `.claude/rules/gestores.md` e o estado em `docs/gestores.md` (classe, exceções do dono, pendências).

## Verificar

- Rápido, no computador: `pnpm format:check`, `pnpm typecheck`, `pnpm lint`, `pnpm test` (Vitest). Nada além disso roda no Mac.
- Completo, só na CI (`.github/workflows/ci.yml`): pgTAP, build, varredura de segredos no `dist` e Playwright. Depois do merge, o laboratório na produção (`.github/workflows/lab.yml`).
- CI de um commit: `gh run list --repo dougedss/viajei --commit <sha>`

## Onde está o estado

- A ordem das fases e o que o Douglas decidiu: `docs/fases/plano-melhorias.md`
- O relatório de cada fase: `docs/fases/orquestracao.md`
- Por que as coisas são como são: `docs/decisoes.md` (grande: procure pelo assunto, nunca leia inteiro)
- O prompt mestre: `docs/prompt-implementacao.md`

## Só deste projeto

- Cada fase só começa a pedido do Douglas no chat. O prompt da fase traz a autorização antecipada e os limites que nenhum ok desfaz.
- Teste nos aparelhos não é portão de fase: a CI e o laboratório provam o que dá na web (D91; `docs/teste-final.md`).
- No Mac, só os testes rápidos; um push com tudo pronto, nunca a cada mudança (14/11/2026).
- Um laboratório por fase, na produção, depois do merge; nenhum no preview. Bateria e medição com custo, uma vez por fase (22/11/2026).
- Código escrito e a próxima ação é testar: avisar o Douglas para trocar o modelo do Fable para o Opus (22/11/2026).
- Chave nova vem com o comando zsh (`read -rs`) que a grava no `.env.local` e, se for de Edge Function, no `supabase secrets`. O agente não escreve nem lê a chave (22/11/2026).
- A viagem real do Douglas nunca é critério de ordem, prazo ou prioridade (15/11/2026).
- O repositório é público: nada de dado de pessoa em commit, log, teste ou artefato do laboratório (D250).
