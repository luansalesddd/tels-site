# COORDENACAO.md - dois agentes, um repositorio

Este repositorio e editado por dois agentes de IA: o **Claude** (Claude Code) e o **Antigravity** (Google). Os dois podem trabalhar ao mesmo tempo. Estas regras existem para um nunca escrever por cima do outro. Leia antes de qualquer mudanca.

## 1. Cada agente trabalha so na propria branch

- Claude: branch `claude/<assunto>`.
- Antigravity: branch `antigravity/<assunto>`.
- Ninguem commita direto na `main`. Ninguem faz push na branch do outro agente.
- Nunca `git push --force` na `main`. Nunca apagar branch do outro agente.

## 2. Antes de comecar: ver o que o outro esta fazendo

1. `git fetch --all --prune`.
2. Liste os PRs abertos: `gh pr list --state open` (ou a aba Pull requests do GitHub).
3. Liste os arquivos de cada PR aberto do outro agente: `gh pr diff <numero> --name-only`.
4. Se o seu trabalho toca um arquivo que esta num PR aberto do outro agente: **pare e pergunte** ao humano antes de editar. Diga o arquivo e o numero do PR.
5. Comece a sua branch a partir da `main` atualizada: `git checkout -b <prefixo>/<assunto> origin/main`.

## 3. O PR aberto e a reserva

- Abra o PR cedo (rascunho serve), com o titulo comecando por `[Claude]` ou `[Antigravity]`.
- Enquanto o PR esta aberto, os arquivos dele estao reservados para quem abriu.
- Um assunto por PR. PR pequeno fecha rapido e libera a reserva.

## 4. Para entrar na main

1. Atualize a sua branch com a `main` de agora: `git fetch origin && git rebase origin/main`.
2. Conflito no rebase quer dizer que o outro agente mexeu no mesmo trecho. Resolva mantendo as duas mudancas. Se nao der para manter as duas, pare e pergunte ao humano.
3. Rode o build (`npm run build`) depois do rebase.
4. Merge so por PR, com squash. Um merge por vez.

## 5. Banco (Supabase) e n8n: um de cada vez

- Mudanca de schema vai como arquivo `supabase/migration_<data>_<assunto>.sql` dentro do PR. Nao aplique no banco de producao antes de o PR entrar na `main`.
- Antes de criar uma migration, confira se ha outra migration em PR aberto. Se houver, espere ela entrar.
- Nunca altere workflow do n8n que outro agente esteja alterando. Na duvida, pergunte.

## 6. Quando parar e perguntar ao humano

- O outro agente tem PR aberto nos mesmos arquivos.
- O rebase deu conflito que nao da para resolver mantendo as duas mudancas.
- A tarefa pede apagar dados, mexer em segredo ou chave, ou mandar mensagem para cliente real.
