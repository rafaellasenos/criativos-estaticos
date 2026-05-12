# Squad Memory — Criativos Estáticos

## Especificações aprovadas

> As runs aprovadas ficam registradas aqui automaticamente após cada execução.

---

## Regras técnicas de execução (Puppeteer)

- `deviceScaleFactor: 2`, `waitUntil: 'networkidle0'`
- Todos os `<img src>` no HTML devem usar caminhos absolutos `file:///` com espaços codificados como `%20`
  - Exemplo: `file:///C:/caminho/para/o/projeto/_assets/imagem.jpg`
- Caminhos relativos (`../../_assets/`) não funcionam com protocolo `file://` no Puppeteer
- No Windows: evitar espaços no caminho de instalação do Puppeteer
  - Recomendado: instalar via `npm install puppeteer --prefix _temp/puppeteer` dentro da pasta da squad

## Configuração de templates — fundo

| Template | Fundo |
|---|---|
| t01-fullbleed-overlay | Imagem + overlay |
| t03-tipografico-puro | Imagem + overlay |
| t06-tipografico-destaque-numerico | Imagem + overlay |
| t08-citacao-depoimento | Sólido (var(--primary)) |
| t09-lista-bullets | Imagem + overlay |
| t11-antes-depois | Imagem + overlay (duas colunas) |
| t12-numero-centralizado | Sólido (var(--primary)) |
| t14-icone-central | Imagem + overlay |

## Regras de diversidade

- Variar templates a cada run — não repetir o mesmo template em runs consecutivas
- t11-antes-depois: adicionar `padding-top` suficiente para a headline não sobrepor o logo
- t11-antes-depois: subheadline deve usar layout de duas colunas com `.sub-col` e `.sub-divider`
- Destaque cromático na headline (span.destaque com var(--accent)) funciona bem em templates tipográficos e fullbleed
