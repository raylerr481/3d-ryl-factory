# 3D RYL Factory

Site comercial independente para impressão 3D FDM no Brasil. O conteúdo público é em português brasileiro e mantém identidade visual roxa/escura alinhada à página WordPress.

## Canais oficiais
- WordPress: https://3drylfactory.wordpress.com/
- Worker planejado: https://3d-ryl-factory.raylerr481.workers.dev
- Repositório: https://github.com/raylerr481/3d-ryl-factory

## Conteúdo
- Site responsivo em HTML/CSS/JS.
- Categorias: decoração, organização, personalizados, utilidades, miniaturas/presentes e protótipos.
- Processo de orçamento e produção sob encomenda.
- SEO básico, textos alternativos e créditos de imagem.
- Sem checkout ou pagamento online nesta versão.

## MEI e contato
A marca comercial exibida é 3D RYL Factory. Os dados cadastrais completos do MEI (nome empresarial/CNPJ) e o telefone/WhatsApp não foram incluídos porque ainda não foram fornecidos nesta configuração. Não publique dados pessoais ou cadastrais sem conferir a exatidão e a finalidade. Depois de receber o número comercial, configure `BUSINESS.whatsapp` no `index.html` com código do país + DDD + número, apenas dígitos (ex.: formato 55 + DDD + número). O botão WhatsApp será ativado automaticamente.

## Deploy Cloudflare Workers (assets estáticos)
O projeto usa `wrangler.jsonc` com assets estáticos em `public/`.
1. Instale/autentique Wrangler com uma conta Cloudflare autorizada.
2. Execute `npx wrangler deploy` na raiz do projeto.
3. Configure o domínio/URL `3d-ryl-factory.raylerr481.workers.dev` no painel Cloudflare se ainda não estiver associado ao Worker.
4. Para atualizar, publique os commits seguintes com novo deploy.

O conector Cloudflare não está disponível nesta sessão; portanto, o código e a configuração ficam versionados no GitHub, mas o Worker ainda precisa ser implantado/autorizado na conta Cloudflare.

## Imagens
As fotografias são de Jakub Zerdzicki via Pexels e são ilustrativas. Verifique os termos atuais da licença Pexels e mantenha atribuição/crédito. Substitua por fotos próprias dos produtos à medida que o catálogo real for produzido.

## Catálogo e vendas
Os itens e categorias descrevem possibilidades de produção, não estoque confirmado. Preços, materiais, dimensões, prazo, licença comercial dos modelos 3D e disponibilidade devem ser validados antes de anunciar no Mercado Livre.


## Aplicativo administrativo (PWA)
- Acesso: `/app/` após publicar o Worker.
- Instalável em Android e Windows por navegador compatível.
- Login por Supabase Auth; somente membros com papel `owner` ou `admin` entram.
- Cadastro e listagem inicial de produtos com preço, custo, estoque, categoria e publicação.
- Usa somente a chave pública `sb_publishable_`; nunca colocar a chave `service_role` no navegador.
- SDK Supabase JS fixado em `2.120.1`.
- A segurança de dados depende das políticas RLS já ativas no projeto.

## Publicação e validação
Os arquivos do PWA ficam em `public/app/`. O Worker está configurado para servir os arquivos de `public/`. Depois de publicar o repositório na conta Cloudflare com o Wrangler, abrir `/app/` e testar o login com a conta proprietária. O código foi enviado ao GitHub; isso, por si só, não publica uma nova versão no Cloudflare.

## Próximas etapas
A versão inicial cobre autenticação administrativa e cadastro de produtos. Ainda faltam o fluxo de pedidos dos clientes, catálogo público ligado ao banco, gestão de produção/insumos e integrações externas (por exemplo, Telegram). Não considerar esses módulos ativos até serem implementados e testados.
