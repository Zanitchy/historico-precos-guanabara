# Histórico de Preços Guanabara

Histórico de preços de todos os produtos que apareceram nos encartes semanais do Supermercados Guanabara, com tema de supermercado: letreiro de ofertas, gôndolas de filtros, cartões de produto, detalhe em forma de cupom fiscal e o Seu Toninho, o cliente mais antigo, passeando pela loja.

**Ver o site:** https://zanitchy.github.io/historico-precos-guanabara/

Este repositório guarda a **cópia pública** do painel. O original é um artefato privado no Claude, onde os encartes são lidos e os dados são montados. A cópia daqui é uma fotografia dos dados e só muda quando é republicada.

| | |
|---|---|
| Produtos monitorados | 1.011 (23 categorias, 362 marcas) |
| Encartes (vigências) | 38, de 01/07/2026 a 03/12/2026 |
| Páginas de encarte | 474 |
| Ofertas registradas | 15.589 (uma por produto em cada vigência em que aparece) |
| Fotos de produto | 536 da internet, 475 recortadas do encarte, 2 enviadas manualmente |
| Versão dos dados | 35.0 (03/12/2026) |
| Última atualização desta cópia | 03/12/2026 |

---

## Relatório técnico

### 1. O que o painel faz

- Lista cada produto que apareceu em algum encarte, com marca, categoria, forma de venda (unidade ou kg) e foto.
- Mostra o preço de cada produto em cada vigência, com preço De/Por, preço Guana Clube, "Leve X Pague Y", desconto na 2ª unidade e demais condições da oferta.
- Marca **N/D** quando o produto não está no encarte daquele período.
- Oferece duas visões: cartões (uma vigência por vez, com navegação pela linha do tempo) e **tabela histórica** (uma coluna por vigência, com opção de recolher as datas por mês).
- Filtra por busca, marca, categoria, disponibilidade, tipo de oferta, forma de venda e faixa de preço, com 8 ordenações.
- Abre o detalhe do produto com estatísticas, gráfico do histórico, tabela de preços, preço por medida, produtos da mesma categoria e as páginas do encarte com o produto destacado.
- Mostra a lista de versões (o que foi incluído ou removido em cada atualização).
- Exporta a lista de produtos em CSV.

### 2. Arquitetura

O painel é uma página única, sem framework e sem etapa de build: HTML, CSS e JavaScript puro num só arquivo, que lê os dados de um JSON.

```
index.html          página inteira (estilos e código embutidos)
dados.json          cadastro de produtos, ofertas, encartes e versões
sprites/sNN.jpg     miniaturas dos produtos (grades de 6 x 6 células de 280 px)
encartes/eMMDD.webp folhas com todas as páginas de cada encarte
fotos/              fotos enviadas manualmente e fotos.json (índice)
```

Dependência externa: Google Fonts (Anton, Figtree, IBM Plex Mono). Sem a fonte, a página usa as fontes do sistema.

Os gráficos são SVG gerados em JavaScript. O Seu Toninho e as gôndolas são SVG e CSS, sem imagens.

#### Diferenças entre o artefato original e esta cópia

| | Artefato (privado) | Cópia pública (este repositório) |
|---|---|---|
| Dados | arquivos do artefato, atualizados a cada encarte | `dados.json` estático |
| Fotos enviadas manualmente | banco do artefato, com tela de envio ("Fotos dos produtos") | 2 arquivos em `fotos/`; **tela de envio removida** |
| Lista de produtos (CSV) | recurso de download do artefato | download direto pelo navegador |
| Preferências de visão e itens por página | `localStorage` | `localStorage` |

### 3. Modelo de dados

`dados.json` tem estas chaves:

| Chave | Conteúdo |
|---|---|
| `atualizado` | data da última atualização dos dados |
| `versoes` | lista de versões do histórico (`v`, `data`, `titulo`, `itens[]`) |
| `loja` | nome da rede |
| `sprites` | tamanho da célula (280 px), da grade (1680 px) e lista de arquivos |
| `encartes[]` | `id` (data de início), `titulo`, `inicio`, `fim`, `paginas`, `promocoes[]`, `sheet` (arquivo, colunas, largura e altura) e `pags[]` |
| `produtos[]` | `id`, `nome`, `marca`, `categoria`, `unidade`, `foto` (`web` ou `encarte`) e `sp` (sprite, x, y, largura, altura do recorte) |
| `ofertas[]` | `p` (produto), `e` (encarte), `preco`, `de`, `clube`, `obs[]`, `pags[]` e `loc[]` |

- O `id` do produto é o nome em minúsculas, sem acentos, com hífens.
- `loc` guarda, para cada página em que o produto aparece, o retângulo do produto normalizado para uma página de 1300 x 2220 pixels (`[página, x0, y0, x1, y1]`). É daí que vem o destaque do produto sobre a página do encarte.
- As folhas de página (`encartes/*.webp`) têm páginas de 900 x 1537 px, dispostas em 4 colunas.
- Produto ausente de uma vigência não tem registro em `ofertas`; o painel mostra N/D.

### 4. Como os dados são montados

1. **Leitura.** Cada encarte em PDF é lido página por página e cada oferta é transcrita com descrição, preço e condições. Fotos de produto vêm de lojas online ou, quando não há foto individual, do recorte do encarte.
2. **Itens individuais.** Produtos anunciados juntos pelo mesmo preço viram itens separados. Ofertas do tipo "nesta embalagem sai por" viram produtos de tamanho próprio.
3. **Variantes.** Quando o título tem "ou" (por exemplo, "Leite UHT Desnatado ou Semidesnatado Glória ou Elegê"), o item é separado em um produto por variante, e a regra que vem depois da última marca vale só para essa marca. Em títulos genéricos, entram só as variantes visíveis na foto do encarte.
4. **Nome único.** O mesmo item escrito com ordem de palavras ou grafia diferentes é unificado em um só produto.
5. **Páginas repetidas.** Quando duas vigências seguidas repetem uma página, os dados da página anterior são reaproveitados. Para não deixar passar preço alterado, cada caixa de produto é comparada pixel a pixel entre as duas páginas, e as caixas com diferença são conferidas visualmente.
6. **Agregação.** Se o mesmo produto aparece em mais de uma página da mesma vigência, vale o primeiro preço encontrado, as observações são unidas e todas as páginas ficam registradas.
7. **Miniaturas.** Cada produto ganha um recorte em uma grade (sprite). Produtos novos usam o recorte do encarte, ajustado à célula de 280 px.
8. **Versões.** Toda inclusão ou remoção de produto, e toda correção, gera uma nota de versão (1.0, 2.0, ...), com data no formato AAAA-MM-DD.

### 5. Limitações conhecidas

- **Preço não impresso.** Algumas ofertas aparecem só como "oferta especial", sem valor. Ficam registradas sem preço.
- **Transcrição manual.** Os preços foram lidos dos encartes e podem conter erros de leitura, apesar das conferências.
- **Identidade de produto.** Marca, gramatura e variante nem sempre estão impressas. Quando há dúvida, o item é mantido separado em vez de unificado.
- **Foto ilustrativa.** A foto da internet pode não ser exatamente a embalagem anunciada.
- **Cópia estática.** Os dados deste repositório não se atualizam sozinhos.
- **Peso.** O repositório tem cerca de 117 MB, quase todo em imagens dos encartes.

### 6. Como atualizar esta cópia

A cópia só é republicada a pedido. A atualização consiste em substituir `dados.json`, acrescentar os novos `sprites/` e `encartes/` (e `fotos/`, se houver) e conferir o `index.html`, que é o mesmo do artefato com a tela de envio de fotos removida.

### 7. Créditos e avisos

- Projeto pessoal, sem vínculo com o Supermercados Guanabara. Os encartes, as marcas e as fotos pertencem aos respectivos titulares e aparecem aqui só para consulta de preços.
- Os preços são os impressos nos encartes e valem apenas para as vigências indicadas. Confirme o preço atual na loja.
- Feito por Alexandre Almeida com o Claude.
