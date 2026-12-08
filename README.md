# VT Gastronomia

Demonstração de cardápio digital da Markter, construída em HTML, CSS e JavaScript puro. O projeto usa um estabelecimento fictício (Forno 27) para demonstrar uma experiência gastronômica coerente, com catálogo, personalização de produtos e montagem de pedidos.

## Publicação na Vercel

O repositório é estático e não exige etapa de build:

- Framework Preset: **Other**
- Build Command: vazio
- Output Directory: `.`
- Install Command: vazio

A integração Git da Vercel pode publicar automaticamente os commits enviados à branch de produção.

## Adaptar para um estabelecimento

Os dados do estabelecimento e os canais de atendimento ficam no objeto `CONFIG`, no início do script de `index.html`:

- `name`: nome usado na mensagem do pedido.
- `whatsapp`: telefone com DDI, DDD e número, somente dígitos (ex.: `5551999999999`). Sem número válido, o site entra em modo de demonstração e não afirma que o pedido foi enviado.
- `deliveryFee`: taxa numérica em reais ou `null` quando o valor for combinado com o estabelecimento.
- `deliveryUrl`, `ifoodUrl` e `locationUrl`: links opcionais para canais externos.

Os produtos ficam no array `PRODUCTS`. Cada item pode definir:

- `id`, `category`, `name`, `description`, `price`, `badge` e `image`.
- `featured`: destaca o produto no catálogo.
- `sizes`: opções de tamanho com acréscimo de preço.
- `extras`: adicionais opcionais com seus preços.

Categorias aceitas na demonstração: `pizzas`, `entradas`, `bebidas` e `sobremesas`. Para outro segmento, atualize os produtos, categorias e textos mantendo o mesmo formato de dados.

## Funcionalidades

- Busca textual e filtros por categoria.
- Detalhes do produto, tamanhos e adicionais configuráveis.
- Carrinho com itens personalizados, quantidades e cálculo de subtotal.
- Persistência local do carrinho no navegador.
- Identificação do cliente, retirada ou entrega, endereço obrigatório para entrega e observações.
- Preparação do resumo para WhatsApp quando um número válido estiver configurado.
- Modo de demonstração explícito, com visualização e cópia do resumo sem simular envio.
- Layout responsivo e respeito a `prefers-reduced-motion`.

## Limites da demonstração

Não há backend, pagamento, gestão de estoque, cálculo automático de prazo/frete, armazenamento de pedidos ou confirmação de recebimento. O WhatsApp abre uma conversa com a mensagem preenchida; o cliente ainda precisa confirmar o envio no aplicativo. Dados e preços atuais são fictícios e devem ser substituídos antes de uso comercial real.

Feito pela **Markter**.
