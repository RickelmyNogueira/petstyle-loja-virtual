# Pet&Style
 
Página de uma loja virtual fictícia de produtos para pets, criada com **HTML5** e **Tailwind CSS** (carregado por CDN). Todo o visual é feito com classes utilitárias, sem nenhum arquivo CSS próprio.
 
## Seções da página
 
| Seção | Descrição |
|---|---|
| Header e Hero | Menu com links para as seções, título principal, botão "Ver produtos" e um selo circular com o mascote Thor e o telefone da loja |
| Produtos | Quatro cards de "Mais vendidos": Osso de nylon (R$ 34,90), Comedouro (R$ 49,90), Bola maciça (R$ 24,90) e Coleira (R$ 44,90) |
| Depoimentos | Três depoimentos de clientes, com nome e o pet de cada um |
| Contato | E-mail e telefone da loja, e um formulário com nome, e-mail e mensagem |
| Rodapé | Direitos reservados e aviso de que a loja é fictícia |
 
## Destaques
 
- **Responsividade:** os cards de produtos ocupam uma coluna no celular, duas em telas pequenas e quatro em telas grandes (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-4`). Os depoimentos e o contato também mudam de layout com os prefixos `md:`.
- **Hero adaptável:** o título e o selo do Thor ficam um embaixo do outro no celular e lado a lado em telas médias (`flex-col md:flex-row`).
- **Identidade visual:** paleta em amarelo, azul, laranja e grafite, com bordas grossas e cantos arredondados.
- **Formulário:** os campos são obrigatórios (`required`) e, ao enviar, aparece o aviso "Mensagem enviada!". Nenhum dado é enviado, pois o envio é apenas simulado.
 
## Estrutura
 
| Arquivo | Descrição |
|---|---|
| `index.html` | Página completa, com o Tailwind CSS carregado por CDN |

 
## Conceitos praticados
 
- Estrutura semântica com `header`, `nav`, `section`, `figure`, `blockquote` e `footer`
- Tailwind CSS e a abordagem *utility-first*
- Layout com `flex` e `grid`
- Design responsivo com os prefixos `sm:`, `md:` e `lg:`
- Espaçamento, tipografia, cores, bordas e `rotate` com classes utilitárias
- Âncoras internas para navegar entre as seções
- Validação básica de formulário com atributos HTML
