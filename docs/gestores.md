---
padrao: 2026.12.2
classe: estudo
aderiu: 24/12/2026
---

# Gestores neste projeto

Classe `estudo`, definida pelo Douglas em 24/12/2026: Engenharia, Qualidade e Segurança inteiros; de Produto, a tese de cinco linhas; de Receita, só o custo por uso; de Operação, só custo, backup e aviso de falha do que fica no ar. O app guarda dado de outras pessoas (contatos, convidados, reservas, fotos), então a parte de LGPD vale inteira.

## Onde está cada coisa

| O quê | Arquivo |
|---|---|
| Tese | falta (a dor está em `docs/prompt-implementacao.md:21`) |
| Roteiro e estado | `docs/fases/plano-melhorias.md` (a ordem e o que o Douglas decidiu) e `docs/fases/orquestracao.md` (o relatório por fase) |
| Decisões e propostas | `docs/decisoes.md` (D1 a D325) |
| Prompts de fase | `docs/fases/` |
| Ideias | `docs/ideias/` |
| Prompt mestre | `docs/prompt-implementacao.md` |
| Mapa de dados | falta |

## Exceções do dono

Decisão do Douglas que vence o padrão neste projeto. Não dispensa LGPD e não se reabre.

| Data | Regra do padrão | O que vale aqui | Por quê |
|---|---|---|---|
| 08/11/2026 | Remoto privado (Engenharia, regra 11) | `dougedss/viajei` é público | Não está escrito; o efeito anotado é que os minutos do Actions deixam de contar (`docs/fases/orquestracao.md:25-27`) |
| 06/11 e 08/11/2026 | O que só o aparelho prova é portão (Qualidade, regra 9) | Teste nos aparelhos não é portão: a CI e o laboratório provam o que dá na web | D91 (`docs/decisoes.md:522`); "nenhum teste nos aparelhos antes da viagem" (`docs/teste-final.md:700`). A viagem foi de 11 a 14/12/2026; o que vale depois dela não está escrito |
| 21/11/2026 | Termos de terceiro lidos e a decisão registrada (Segurança, regra 14) | O roteiro guarda nome e endereço do lugar do Google; os termos do Google Places não entram na conta | O app é estudo fechado, "apenas para nós usar" (`docs/fases/plano-melhorias.md:1297`, decisão 4) |

## Situação por gestor

Conferida em 24/12/2026. Cada linha: `ok`, `falta` ou `não vale` (pela classe ou por exceção).

| Gestor | Situação | O que falta |
|---|---|---|
| Produto | falta | a tese de cinco linhas |
| Receita | ok | só o custo por uso vale; está em `README.md`, seção Custos |
| Engenharia | falta | o estado num arquivo do git; `.claude/commands/ideia.md` fora do git |
| Qualidade | falta | revisão do diff antes do merge, main protegida, produção presa à CI, laboratório da produção vermelho |
| Segurança e LGPD | falta | cadastro aberto sem aviso de privacidade; mapa de dados; canal do titular; excluir a conta; classificação de risco; plano de incidente |
| Operação e Custo | falta | backup e restauração; fatura conferida no mês |

### Item por item

**Produto**
- ok · classe escrita: este arquivo
- falta · tese de cinco linhas em `docs/tese.md`
- ok · ideias fechadas: `docs/ideias/` (cinco)
- ok · critério escrito antes do código: a "Prova" de cada entrega (`docs/fases/fase-28.md`)

**Receita**
- não vale (classe) · hipótese, canal, primeira pessoa de fora, ativação e pagamento, meio de pagamento
- ok · custo por usuário e cota de uso: `README.md`, seção Custos (custo por leitura e por conversa; cotas por pessoa em 24 h)

**Engenharia**
- ok · remoto na conta certa (`dougedss/viajei`, conta da pasta `pessoal`), `pnpm-lock.yaml` e `supabase/migrations/` no git
- não vale (exceção) · remoto privado: público desde 08/11/2026
- ok · `CLAUDE.md` e `.claude/rules/gestores.md`: nesta adesão
- falta · roteiro com o estado: a ordem está no plano, mas a fase em curso, as branches fora da main e as pendências do Douglas estão só na memória do agente; a seção "Sessão" da fase 28 está vazia (`docs/fases/orquestracao.md:1110`)
- ok · decisões numeradas, com as revistas marcadas: `docs/decisoes.md`
- ok · prompts de fase: `docs/fases/fase-3.md` a `fase-28.md`

**Qualidade**
- ok · CI em push (`main`, `fase-*`) e em pull request: `.github/workflows/ci.yml:4-7`
- falta · produção só com a CI verde: a Vercel publica a main no push (`README.md:178`), sem esperar a CI
- falta · main protegida: `gh api repos/dougedss/viajei/branches/main/protection` responde "Branch not protected" e não há ruleset
- ok · unidade, banco e ponta a ponta: Vitest, pgTAP e Playwright na CI
- falta · revisão do diff antes do merge: o merge é `git push origin <sha>:main` (`docs/fases/fase-28.md:86`), sem revisão; `REVIEW.md` entrou nesta adesão
- ok · conferência em produção depois do merge: `.github/workflows/lab.yml`, uma vez por fase e todo dia

**Segurança e LGPD**
- falta · `docs/dados-pessoais.md`
- falta · aviso de privacidade e canal do titular: a busca por privacidade em `src`, nas migrações e nas funções não achou nada
- falta · ver, exportar, corrigir e excluir: a viagem se exclui, com expurgo em 30 dias (`README.md:284`); a conta não, pela mesma busca
- falta · classificação de risco e decisão sobre menores
- falta · plano de incidente e política de segurança de uma página
- ok · segredos fora do git (`.gitignore:9-12`) e varredura de segredos no `dist` na CI (`.github/workflows/ci.yml:86-89`); a busca por chave no git só achou chaves de teste
- falta · `.env*` bloqueado para o agente pelo projeto: o bloqueio que vale hoje vem das regras da sessão do Douglas; `.claude/` não tem `settings.json` no git
- ok · acesso por linha com teste (pgTAP em `supabase/tests/`) e migrações versionadas (`supabase/migrations/0001` a `0021`)
- ok · rastreadores: nenhum (busca por analytics, Sentry, PostHog, gtag e afins em `src`, `index.html` e `package.json`)

**Operação e Custo**
- ok · produção descrita: `README.md:176-191`
- ok · aviso de falha fora do computador: o laboratório diário no Actions, que avisa por e-mail do GitHub (`README.md:195`)
- falta · backup do banco e restauração testada: nada no README, nas decisões nem no prompt mestre
- falta · fatura conferida no mês: o teto por fase e as cotas estão escritos; a conferência da fatura não
- não vale (classe) · vencimentos

## Pendências, na ordem

1. **Risco no ar.** A produção aceita cadastro de qualquer pessoa e não tem aviso de privacidade, canal do titular nem exclusão de conta. O app guarda contatos, e-mail de convidado, reservas e e-mails encaminhados, fotos e o rastro de GPS, e manda texto e anexos à Anthropic. Evidência: `supabase/config.toml:178` (`enable_signup = true`), que o `config push` aplica no hospedado (`README.md:191`); a rota `/criar-conta` (`README.md:83`). Não conferi o hospedado nem se há conta de fora. Conter: `enable_signup = false` e `pnpm remote:config-push`, depois do `remote:config-diff`, sem apagar dado; antes, conferir o que acontece com o convite a quem ainda não tem conta. A exceção dos termos do Google se apoia em o app ser fechado ("é apenas para nós usar"). · Segurança e LGPD · já, pela sessão principal com o Douglas
2. `docs/dados-pessoais.md`: as tabelas com dado de pessoa (de `profiles` a `received_reservations`, `trip_tracks`, `push_subscriptions`, `ai_imports`), quem vê, quanto tempo fica, e os operadores (Supabase, Vercel, Anthropic, Google, Geoapify, o Resend da empresa no SMTP do Auth, o Resend do recebimento, OpenStreetMap e BrasilAPI pelo aparelho). · Segurança e LGPD · fase de adequação, antes da 29
3. Aviso de privacidade, canal do titular, e ver, exportar, corrigir e excluir a conta, com teste. · Segurança e LGPD · fase de adequação
4. Classificação de risco, decisão sobre menores, plano de incidente e política de segurança de uma página. · Segurança e LGPD · fase de adequação
5. Repositório público: a viagem real do Douglas (datas, hospedagens, origem) está em `docs/prompt-implementacao.md`, seção 16 (linha 744), e no seed; os prints do laboratório ficam baixáveis por qualquer conta do GitHub (não conferi o que há neles); `README.md:180` diz "privado". Decidir o que fica público. · Segurança e LGPD · com o Douglas
6. `.claude/settings.json` no git com o bloqueio de `.env*`, para valer em qualquer máquina. · Segurança e LGPD · fase de adequação
7. A main só por pull request, com a revisão do diff por contexto limpo (`/code-review`; em zona de risco, também `/security-review`), e o avanço direto do commit que a CI testou. · Qualidade · fase de adequação
8. Proteger a main e prender a publicação da Vercel à CI; se o GitHub recusar a proteção, registrar a recusa aqui. · Qualidade · fase de adequação
9. `.claude/rules/gestores.md` no `.prettierignore`: a cópia do núcleo é exata e não segue o formato do prettier, que a CI confere. · Qualidade · antes do merge desta adesão
10. O laboratório da produção está vermelho em 20 das 32 execuções desde 23/11 (`gh run list --workflow lab.yml`). Nas 17 em que o log diz o que falhou: `lighthouse` em 12 e `app_email_recebido` em 4 (em 23/12, dois cartões com o mesmo nome na caixa do lab-a). Teste instável é defeito. · Qualidade · primeiro item da 29
11. Backup do banco escrito e restauração testada (Supabase, plano Free). · Operação e Custo · fase de adequação
12. O aviso de falha depende do agendado do laboratório: confirmar na documentação do GitHub de hoje se o agendado de repositório público para sozinho depois de um tempo sem commit (não conferi), e ter um aviso que não dependa dele. · Operação e Custo · fase de adequação
13. Conferir a fatura no mês (Google Cloud, Anthropic, Vercel, Supabase) e anotar aqui. · Operação e Custo · todo mês
14. `docs/tese.md` de cinco linhas: para quem (o Douglas) e que dor. · Produto · fase de adequação
15. O estado num arquivo do git: a fase em curso, a próxima (29), as branches `fase-26-sushi` e `fase-sushi` fora da main, as branches remotas das fases fechadas, o relatório da 28 e as pendências do Douglas. · Engenharia · fase de adequação
16. `.claude/commands/ideia.md` no git; o `.env.example` modificado na pasta do projeto desde a fase 23 fica com o Douglas. · Engenharia · fase de adequação

## Propostas para o padrão

O que a retro de uma fase sugere mudar no padrão. Quem recolhe é o chat que decide o radar da semana.

- 24/12/2026 · O núcleo copiado em `.claude/rules/gestores.md` não segue o prettier: o `aderir` devia pôr `.claude/rules/` no ignore do formatador, ou o núcleo sair já formatado.
- 24/12/2026 · Repositório público por decisão do dono: o padrão podia pedir, nessa exceção, uma busca por dado de pessoa no git e a decisão sobre os artefatos da CI.
