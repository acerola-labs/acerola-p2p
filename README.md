# Acerola P2P

Biblioteca P2P em Rust dos apps Acerola: conexão direta entre dispositivos por
[iroh](https://github.com/n0-computer/iroh) (QUIC / TLS 1.3), sem conta e sem servidor central. É ela que
sincroniza o Android e o desktop do [Acerola Reader](https://github.com/acerola-labs/acerola-reader).

A referência completa (arquitetura, builder, blobs, handlers e guards) está em [p2p/README.md](p2p/README.md).

## Usar

```toml
[dependencies]
acerola-p2p = { git = "https://github.com/acerola-labs/acerola-p2p", tag = "v1.1.1" }
```

Cada versão é uma tag `vX.Y.Z`, listada nas [releases](https://github.com/acerola-labs/acerola-p2p/releases).
O GitHub Packages não tem registry de Cargo, por isso a dependência é pela tag.

Para testar uma mudança local num app sem publicar, acrescente ao `Cargo.toml` dele, sem commitar:

```toml
[patch."https://github.com/acerola-labs/acerola-p2p"]
acerola-p2p = { path = "../caminho/para/acerola-p2p/p2p" }
```

## Desenvolver

```bash
node scripts/git/setup-git.mjs     # Git-Flow, template de commit e hooks (lefthook)
cd p2p && cargo make ci            # check, lint e testes
```

## Estrutura

```
p2p/          a crate
scripts/      git, design, i18n e release (padrão Acerola)
.claude/      skills e hooks (padrão Acerola)
```

## Padrão

Segue o padrão Acerola: estrutura e git iguais em todo projeto. Veja `CLAUDE.md` e as skills em
`.claude/skills/`. Para contribuir, [CONTRIBUTING.md](CONTRIBUTING.md).

## Licença

[MPL-2.0](LICENSE).
