# 3D-Ryl Factory

Site institucional e vitrine comercial para a 3D-Ryl Factory, iniciativa de impressão 3D FDM no Brasil.

## O que já está incluído

- Página responsiva em português brasileiro.
- Apresentação da marca e da fabricação FDM.
- Categorias e vitrine inicial com exemplos de produtos.
- Busca e filtros por categoria.
- Chamadas para orçamento de produtos e projetos personalizados.
- Integração preparada para contato via WhatsApp.
- Estrutura estática, sem banco de dados, sem mensalidade de hospedagem obrigatória.

## Configuração antes de divulgar

Abra `index.html` e localize:

```js
const STORE_CONFIG = { whatsapp: "", mercadoLivre: "" };
```

Preencha `whatsapp` com código do país + DDD + número, somente dígitos. Exemplo de formato: `5551999999999`.

O campo `mercadoLivre` fica reservado para o link da loja/perfil do vendedor. Nesta primeira versão não há checkout, cobrança ou integração automática de pedidos; os botões direcionam para orçamento via WhatsApp.

## Publicar gratuitamente com GitHub Pages

1. Abra **Settings → Pages** neste repositório.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione a branch **main** e a pasta **/(root)**.
4. Salve e aguarde a publicação.
5. O endereço padrão será `https://raylerr481.github.io/3d-ryl-factory/`.

## Importante sobre o catálogo

Os seis itens são exemplos de linhas de produto, não confirmação de estoque. Atualize textos, imagens, preços, dimensões, materiais e prazos quando os produtos reais estiverem definidos. Verifique também licenças comerciais dos arquivos 3D usados na fabricação e as regras aplicáveis aos produtos anunciados.

## Estrutura

- `index.html` — site completo (estilos e interações incluídos).
- `README.md` — documentação e instruções de publicação.
