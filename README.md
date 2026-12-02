# Cartão de Visita Digital | Silva Advocacia & Consultoria Jurídica

Cartão digital do Dr. Fabiano Francisco da Silva, advogado, OAB/SP 359.143.
Publicado em https://silvaadvocaciaconsultoria.github.io/

## Estrutura
- `index.html`: página única (HTML e CSS embutido, sem JavaScript)
- `contato.vcf`: contato para o botão "Salvar contato"
- `assets/`: logotipo, retrato (WebP 480 px), QR Code (aponta para a URL do cartão), favicons

## Identidade
- Cores (originais do cartão): fundo `#0A0B0D` / `#121317` / `#0B0C0F`, dourado `#C2A25C` / `#E6CF93` / `#8F7433`, creme `#F5F1E6` / `#ECE6D8`, texto secundário `#B6AE9A`
- Fontes: Source Serif 4 (nomes) e Inter (demais textos), via Google Fonts
- QR Code: somente a URL em caixa-alta, versão 2, nível L, 25 x 25 módulos; não acrescentar dados

## Atualização de dados
Telefone, e-mail ou redes devem ser alterados em três lugares: `index.html` (texto, links e JSON-LD), `contato.vcf` e, se mudar a URL, o QR Code em `assets/qr-cartao.png`.

## Publicidade
Conteúdo restrito ao caráter informativo do Provimento nº 205/2021 do CFOAB e dos arts. 39 a 47 do Código de Ética e Disciplina da OAB.
