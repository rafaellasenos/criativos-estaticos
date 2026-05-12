# _assets — Arquivos do cliente

Esta pasta contém os assets visuais específicos de cada instalação.
Os arquivos de imagem **não são versionados** (ver `.gitignore`).

## Arquivos obrigatórios

| Arquivo | Descrição |
|---------|-----------|
| `logo-light.png` | Logo da empresa em versão clara (branco/claro, para fundo escuro). PNG com fundo transparente. Largura mínima: 120px. |

## Arquivos opcionais

| Arquivo / Pasta | Descrição |
|----------------|-----------|
| `logo-dark.png` | Versão escura do logo (para fundo claro), se disponível |
| `img-*.jpg` | Imagens de produtos, equipe, escritório |
| `produto/` | Screenshots de sistema, dashboards, telas do produto |
| `pessoas/` | Fotos da equipe, clientes, depoimentos |
| `referencias/` | Artes de referência para guiar o estilo visual |

## Como adicionar o logo

1. Exporte o logo em PNG com fundo transparente (versão branca/clara)
2. Salve como `_assets/logo-light.png`
3. Execute a squad — o Ministro da Informação detecta automaticamente

## Dica: extrair imagens do site

```
Marina, extrai as imagens de https://seusite.com.br
```
