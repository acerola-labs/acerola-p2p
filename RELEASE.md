# Versões

Cada seção vira o texto da release do GitHub da versão, e sem ela a release não sai.

## 1.1.3 · 1 jan 2027

- **Pedidos sem resposta:** quem inicia a conexão agora também escuta os pedidos que o outro aparelho faz por ela.
  Antes, eles ficavam parados até estourar o tempo.
- **Relay oficial:** o padrão passa a ser `relay.reader.acerola.app`. O endereço antigo, `relay.acerola.app`, leva ao
  mesmo servidor.

## 1.1.2 · 24 dez 2026

- **iroh 1.7 e irpc 1.0:** transporte, blobs e as demais dependências em dia, sem mudança na API nem no protocolo.
- **Blobs:** quando o outro aparelho cai no meio da transferência, algumas falhas agora chegam como `PeerDisconnected`, e não mais como `StreamFailed`.

## 1.1.1 · 24 dez 2026

- **Repositório próprio:** a biblioteca sai do acerola-reader e volta para o `acerola-labs/acerola-p2p`, agora
  público. A API é a mesma da 1.1.0.
- **Instalação por tag:** use `acerola-p2p = { git = "https://github.com/acerola-labs/acerola-p2p", tag = "v1.1.1" }`.
