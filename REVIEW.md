# Revisão deste repositório

Lido pelo `/code-review`. Diz o que conta como defeito aqui. O contexto geral está no `CLAUDE.md`.

## Importante (bloqueia o merge)

- Dado pessoal exposto: em log, prompt, mensagem de erro, teste ou resposta a quem não provou identidade.
- Segredo no código, no log ou no lado do cliente.
- Um usuário alcançar dado de outro.
- Teste de aceite afrouxado, removido, ou teste novo que passa sem o código novo.
- Migração que apaga dado ou que não tem volta.
- Dinheiro: cálculo, cobrança, cota de uso.
- Texto de e-mail, nota, confirmação ou conversa em log, no banco fora dos campos dele ou nos artefatos do laboratório: o repositório é público (D250).
- Conteúdo de fora (e-mail recebido, documento lido, resposta do Google ou da IA) tratado como instrução (D130).
- Membro de uma viagem alcançar outra viagem, ou o convite reivindicado sem o e-mail confirmado (D5).
- Função `security definer` fora do schema `private`, ou Edge Function sem `verify_jwt` que não confere a própria chave ou assinatura.
- Chamada paga (Anthropic, Google Places, Geoapify) sem a cota por pessoa.
- Escrita no Dexie que não passa por `mutate` (a fila de envio perde a mudança).

## Não aponte

- Estilo e formatação: a CI confere.
- Arquivo gerado e lockfile.
- O que contraria `docs/decisoes.md` ou uma exceção de `docs/gestores.md`: decisão registrada vale. Menos em dado pessoal: isso se aponta sempre.

## Formato

Cada achado com arquivo e linha, e o que acontece se ficar como está. No máximo cinco observações menores.
