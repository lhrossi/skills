---
name: git-workflow-and-versioning
description: >-
  Estrutura workflow de Git, branching git-flow (dev/develop, master/main, hotfix),
  commits atômicos, worktrees e resumos estruturados de mudanças. Use ao fazer
  alterações de código, criar commits, branches, merges, resolver conflitos,
  organizar fluxos paralelos de agentes ou quando o usuário pedir disciplina
  de Git ou versionamento.
---

# Workflow de Git e Versionamento

## Visão geral

Git é a rede de segurança. Trate commits como “save points”, branches como sandboxes e o histórico como documentação. Com agentes de IA gerando código rápido, um controle de versão disciplinado mantém mudanças gerenciáveis, revisáveis e reversíveis. [web:40][web:49]

## Quando usar

Aplique em toda mudança de código que toca o versionamento: commits, branches, merges, conflitos, trabalho em paralelo e handoffs com resumo de mudanças. [web:40][web:49]

## Princípios centrais

### Git-Flow (modelo de branching)

Use `master` ou `main` para produção e `dev` ou `develop` para integração da próxima release. `dev` e `develop` cumprem o mesmo papel; padrão de equipe: integração em `dev` (equivale a `develop` no git-flow clássico). [web:39][web:52]

```text
master  ●────────●── hotfix ──●   (produção)
         ╲      ╱    ╲      ╱
dev      ●──●──●──●──●──●──●      (integração; noutros repos: develop)
          ╲ ╱   ╲ ╱
       feature  feature
```

- Feature / bugfix (ciclo normal): cria branch a partir de `dev` (ou `develop`, conforme o padrão do repo) e faz merge de volta ali via PR. [web:39]
- Hotfix (produção): cria branch a partir de `master`/`main`, faz merge em `master` e também em `dev`/`develop` para a integração não perder a correção. [web:39]
- Release (quando a equipe usa): `release/*` a partir de `dev`/`develop` para estabilizar; faz merge em `master` (com tag) e volta para `dev`/`develop`. [web:39]

Mantenha topic branches curtas (idealmente poucos dias) para reduzir drift e conflitos com `dev`/`develop`. Feature flags ainda são melhores do que deixar trabalho incompleto em branch por semanas. [web:43][web:46]

Adapte o nome da branch de produção (`main` vs `master`) ao repositório; use `dev` para integração em repos de time ou `develop` quando for o padrão remoto. [web:39]

### 1. Commits cedo e frequentes

Cada incremento bem-sucedido merece um commit. Evite acumular grandes quantidades de código não commitado. [web:49]

```text
Padrão de trabalho: Implementar um “slice” → Testar → Verificar → Commit → Próximo slice
Evitar:            Implementar tudo → Commit gigante
```

### 2. Commits atômicos

Cada commit deve representar uma única mudança lógica. [web:40][web:46]

```text
# Bom
a1b2c3d Add task creation endpoint with validation
d4e5f6g Add task creation form component

# Ruim
x1y2z3a Add task feature, fix sidebar, update deps, refactor utils
```

### 3. Mensagens descritivas

Explique o porquê, não só o quê. [web:40][web:49]

```text
# Bom
feat: add email validation to registration endpoint

Prevents invalid email formats from reaching the database.
Uses Zod at the route handler, consistent with auth.ts.

# Ruim
update auth.ts
```

Formato sugerido: [web:40]

```text
<type>: <short description>

<optional body: why, context, trade-offs>
```

Tipos: `feat` | `fix` | `refactor` | `test` | `docs` | `chore`. [web:40]

### 4. Separe as preocupações

Não misture mudanças apenas de formatação com mudanças de comportamento, nem grandes refactors com novas features. Prefira commits (e idealmente PRs) separados; pequenos cleanups podem ir junto da feature a critério de quem revisa. [web:43][web:49]

### 5. Tamanho das mudanças

Mire em ~100 linhas por commit/PR quando viável; ~300 é aceitável para uma mudança lógica; acima de ~1000 linhas, divida. Para táticas de divisão, use a skill `code-review-and-quality` se estiver disponível no workspace. [web:43][web:46]

## Estratégia de branches

### Topic branches (git-flow)

```text
dev (integração — padrão da equipa; noutros repos: develop)
  ├── feature/task-creation
  ├── feature/user-settings
  ├── bugfix/ajusta-validacao   # ciclo normal; ou fix/ conforme o time
  └── release/1.2.0             # opcional

master (produção)
  └── hotfix/corrige-login      # partir de master; depois merge em dev
```

- Features / bugfixes: branch a partir de `dev` (ou `develop`) e apagar após o merge. [web:39]
- Hotfixes: branch a partir de `master`/`main`; depois do deploy, merge também em `dev` (ou `develop`). [web:39]
- Prefira feature flags a topic branches que ficam abertas por semanas. [web:43]

### Nomeação de branches

| Prefixo             | Exemplo                    |
| ------------------- | -------------------------- |
| `feature/`          | `feature/task-creation`    |
| `bugfix/` ou `fix/` | `bugfix/ajusta-validacao` |
| `hotfix/`           | `hotfix/corrige-login`    |
| `release/`          | `release/1.2.0`           |
| `chore/`            | `chore/update-deps`       |
| `refactor/`         | `refactor/auth-module`    |

## Trabalhando com worktrees

Para trabalho paralelo (humano ou agente), use git worktrees, mantendo cada diretório atrelado a uma branch. [web:50][web:53]

```bash
git worktree add ../project-feature-a feature/task-creation
git worktree add ../project-feature-b feature/user-settings
# ...
git worktree remove ../project-feature-a
```

Benefícios: trabalho paralelo sem ficar trocando de branch; experimentos falhos são removidos só apagando o worktree; isolamento até o merge. [web:44][web:53]

## Padrão de “save point”

Após cada incremento: testes passam → commit; testes falham → corrigir ou voltar ao último commit. Não perca mais de um incremento; `git reset --hard HEAD` volta ao último estado conhecido como bom. [web:49]

## Resumos de mudança

Depois das alterações, prefira um resumo estruturado para revisão e clareza de escopo:

```text
CHANGES MADE:
- path: o que mudou

THINGS I DIDN'T TOUCH (intencionalmente):
- path: por que está fora de escopo

POTENTIAL CONCERNS:
- riscos, suposições, dependências
```

## ADRs (Architectural Decision Records)

Ao organizar, commitar ou fazer push de trabalho que envolva novas features, mudanças arquiteturais ou grandes refactors, considere se cabe um ADR junto com a mudança, usando a skill `documentation-and-adrs` se estiver disponível. [web:45][web:48][web:51]

Regra para agentes: pergunte contexto, restrições e racional antes de rascunhar ADRs. Não invente motivos estratégicos ou operacionais. [web:51]

## Higiene pré-commit

Antes de commitar: [web:46][web:49]

1. `git diff --staged` — revise o que será commitado.
2. Procure segredos no diff (`password`, `secret`, `api_key`, `token`, etc.). Em PowerShell: `git diff --staged | Select-String -Pattern 'password|secret|api_key|token'`.
3. Rode os testes do projeto (`npm test`, `pytest`, etc.).
4. Rode lint e typecheck se o repo usar.

Opcional: automatize com husky + lint-staged no `package.json` em projetos JS/TS. [web:40]

## Arquivos gerados

- Commitar quando o projeto espera (ex.: lockfiles, migrations de ORM). [web:49]
- Não commitar build output (`dist/`, `.next/`), `.env*` ou configs pessoais de IDE, a menos que o time compartilhe. [web:49]
- Mantenha `.gitignore` para `node_modules/`, `dist/`, `.env`, `.env.local`, chaves (`*.pem`). [web:49]

## Usando Git para debug

```bash
git bisect start
git bisect bad HEAD
git bisect good <known-good-commit>

git log --oneline -20
git diff HEAD~5..HEAD -- path/
git blame path/to/file
git log --grep="keyword" --oneline
```

Esses comandos ajudam a localizar o commit que quebrou algo, inspecionar histórico e rastrear responsabilidades. [web:46][web:49]

## Racionalizações comuns

| Racionalização                       | Realidade                                                    |
| ------------------------------------ | ------------------------------------------------------------ |
| Commitar quando a feature tiver pronta | Commits gigantes são difíceis de revisar, debugar e reverter. [web:49] |
| Mensagem não importa                 | Histórico é documentação para humanos e agentes. [web:40]    |
| “Depois faço squash”                | Melhor manter commits limpos desde o início. [web:46]        |
| Branch dá trabalho                   | Topic branches são baratas; branches obsoletas custam caro. [web:39][web:43] |
| “Depois eu separo”                  | Separar antes da revisão reduz risco de bugs. [web:43]       |
| Ignorar .gitignore                   | Até que segredos ou artefatos caiam no repo. [web:49]       |

## Sinais de alerta

- Pilhas grandes de alterações não commitadas
- Mensagens como `fix`, `update`, `misc` sem corpo
- Formatação misturada com mudança de comportamento no mesmo commit
- `.gitignore` fraco ou inexistente
- Commitando `node_modules/`, `.env` ou artefatos de build
- `dev` (ou `develop`) defasado de `master`/`main`, ou hotfixes sem merge de volta na integração
- Force-push em branches compartilhadas sem alinhamento de time. [web:43][web:49]

## Checklist de verificação

- [ ] Uma mudança lógica por commit
- [ ] Mensagem explica o porquê; tipo usado como prefixo
- [ ] Testes (e lint/typecheck, se padrão) passando
- [ ] Nenhum segredo no diff
- [ ] Sem mistura de formatação com mudança de comportamento no mesmo commit
- [ ] `.gitignore` adequado
- [ ] ADR considerado; usuário consultado antes de escrever ADRs

Para detalhes extras, tabelas e exemplos de hooks, ver `reference.md`. [web:42]
