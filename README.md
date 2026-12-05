# Aprende-Ka-apor


## Registro de alterações

### 04/12/2026 — Reformulação da página inicial e protótipo de sinais

Foi construída uma nova versão da página inicial do Aprende Ka’apor, com foco na apresentação da língua de sinais Ka’apor, na preservação cultural e na futura exploração dos sinais documentados.

- [index.html](index.html) recebeu um cabeçalho com logo, navegação principal e botão de contato com ícone; uma seção hero com chamada, descrição, botão **Começar agora**, imagem de demonstração e crédito; e a seção **Explore os Sinais**.
- A seção de sinais foi prototipada com seis cards reutilizáveis, cada um contendo imagem, título, descrição e link **Conhecer sinal**. Os nomes, significados e destinos dos sinais ainda são placeholders para preenchimento posterior.
- [style.css](style.css) passou a concentrar a nova identidade visual: fonte Open Sans, paleta verde/amarela/azul, cabeçalho com estados de foco e hover, hero com imagem de fundo, sobreposição escura e recorte curvo, além de layout responsivo para tablets e celulares.
- [assets/demonstracao-de-utilizacao-da-ferramenta.png](assets/demonstracao-de-utilizacao-da-ferramenta.png) foi incluído como imagem principal do hero e dos cards.
- Foram retirados da estrutura ativa os assets antigos `fundo-hero-kaapor.png`, `hero-pagina-inicial.png`, `image copy.png`, `image.png`, `imagem-de-fundo-paginal-inicial.png` e `ornamento-kaapor-transparente-original.png`, que não são mais referenciados pela página atual.

Pendências identificadas no estado atual: substituir o conteúdo provisório dos cards, apontar os links para as páginas funcionais e criar a seção ou página correspondente ao destino `#contato`.

### 29/11/2026 — Ícone do botão de contato

O botão **Entre em contato**, no cabeçalho, recebeu um envelope amarelo à esquerda do texto. O endereço do botão é `#contato`.

- [index.html](index.html) inclui o ícone com dimensões de 20 × 20 px e `alt=""`, pois o texto do botão já informa sua função.
- [style.css](style.css) escurece o ícone quando o ponteiro passa sobre o botão ou quando ele recebe foco pelo teclado. Isso mantém o envelope visível sobre o fundo amarelo nesses estados.
- [assets/icone-contato.png](assets/icone-contato.png) contém o ícone fornecido, um PNG transparente de 80 × 80 px.
