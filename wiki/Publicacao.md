# Publicação na Vercel

O repositório pode ser conectado à Vercel para publicação do site.

## Fluxo geral

1. Acesse [Vercel](https://vercel.com/) e entre na sua conta.
2. Importe o repositório GitHub da CRIAtech.
3. Para este projeto de páginas estáticas, confira se a configuração de build corresponde à estrutura do repositório e se não há uma etapa de build desnecessária.
4. Defina a pasta raiz como a raiz do repositório, caso não tenha uma subpasta específica para o site.
5. Faça o deploy.
6. Após cada atualização enviada para a branch configurada, a Vercel poderá gerar uma nova implantação automaticamente.

## Domínio e autenticação

Se utilizar domínio personalizado, configure-o no painel da Vercel e atualize no Supabase a **Site URL** e as **Redirect URLs** para incluir o domínio correto.

## Verificação após publicar

- Abra a página inicial.
- Teste os links de navegação.
- Confira a apresentação em celular e desktop.
- Teste a tela de login.
- Verifique os redirecionamentos de confirmação e recuperação de senha, caso a autenticação esteja habilitada.
