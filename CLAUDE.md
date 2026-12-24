# Acerola P2P — regras do projeto

Biblioteca P2P em Rust (iroh / QUIC) usada pelo Android e pelo desktop do
[acerola-reader](https://github.com/acerola-labs/acerola-reader).

## Regra core: mensagem de tag 🔒

Vale para toda tag deste repositório, sem exceção e sem desvio.

- A mensagem é **exatamente** `Versão X.Y.Z: <o que muda, numa frase>`, em português, para quem usa:
  `git tag -a v1.4.2 -m "Versão 1.4.2: cards clicáveis e o logo de cada app"`.
- `X.Y.Z` é o número da tag, e nada entre ele e os dois pontos.
- Nunca `[tipo](local): …`: esse formato é do commit de merge (`[merge](local): Versão X.Y.Z`), não
  da tag.

## Regra core: fluxo git 🔒

Vale para todo commit, branch, push e PR deste repositório, sem exceção e sem desvio.

- **Worktree sempre**: nada é salvo na pasta principal do projeto. Todo trabalho nasce em
  `git worktree add ../<repo>-<nome> -b feature/<nome> origin/develop`.
- **100% via PR**: `main` e `develop` não recebem commit, merge nem push direto. Tudo entra por
  pull request com base `develop`; título no mesmo formato do commit, `[tipo](local): Mensagem`.
- **Depois do merge**: apague a worktree e a branch (`git worktree remove`, `git branch -d`).
- **Imposto por código**: `scripts/git/branch-guard.sh` e `scripts/git/commit-msg.mjs`, pelo
  lefthook, bloqueiam o que fugir disso. Nunca use `--no-verify`: se bloquear, corrija a causa.

## Padrão Acerola — REGRA OBRIGATÓRIA

Antes de mexer, carregue a skill certa e siga-a:

| Vai mexer em | Skill |
|---|---|
| tela, componente, cor, fonte, ícone, peça de marca | `acerola-design` |
| nome, pasta, rota, banco, texto de tela, i18n, camada, licença | `acerola-project` |
| commit, branch, PR, issue, workflow, release | `acerola-git` |

- **Tudo que o usuário não vê é em inglês**: pastas, arquivos, rotas, identificadores, chaves,
  tabelas, colunas, modelos, logs e comentários de código.
- **i18n obrigatório**: nenhum texto de tela no código; chave em inglês e aninhada por assunto,
  sem `_`/`-` emendando contexto.
- Commit `[tipo](local): Mensagem`; locais em `acerola.config.json` (`commit.scopes`).
- **Só três branches vivas: `main`, `develop` e a de trabalho.** Juntou, apaga (local e remota).
  Outra branch só fica se quem administra pedir de forma específica.
- `node scripts/design/check-design.mjs` e `node scripts/i18n/check-i18n.mjs` precisam passar
  (hooks do Claude, `pre-commit` e CI).
- Licença MPL-2.0.

## Deste projeto

- A crate mora em `p2p/`; o guia dela é `p2p/CONTRIBUTING.md` e as pendências estão no `TODO.md`.
- **A tag é a publicação**: o GitHub Packages não tem registry de Cargo, então os apps dependem deste
  repositório por tag git (`tag = "vX.Y.Z"`). Nada chega aos apps sem release aqui e sem subir a tag nos
  dois `Cargo.toml` do acerola-reader (`acerola/desktop/src-tauri` e `acerola/android/native/rust`), no
  mesmo PR de lá.
- **API pública é `p2p/src/api/`**: quebrou quem usa, é MAJOR. Confira o Android (UniFFI) e o desktop antes.
- O repositório precisa continuar público: os apps e a CI deles baixam a crate sem token.
- **Sem tela**: aqui não há interface nem texto para quem usa, então `design.scan` e `i18n.messages`
  ficam vazios no `acerola.config.json`. Entrou tela ou texto, as duas regras valem na hora.

## Desvios do padrão

- **Pastas da crate**: `p2p/src/` usa `api/`, `core/`, `data/` e `infra/` em vez de `cmd/` e `domain/`: é
  biblioteca, sem ponto de entrada, e `api/` é a superfície pública.
- **`repo`** é o local de commit da configuração da raiz e de `scripts/`.
