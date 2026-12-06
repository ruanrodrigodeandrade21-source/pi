# Autenticação com Supabase

A área de acesso utiliza o Supabase Auth para gerenciar cadastro, login, sessão e recuperação de senha. As senhas são gerenciadas pelo serviço Supabase, não devem ser armazenadas manualmente no código do navegador.

## Arquivos envolvidos

- `login.html`: interface de login e cadastro.
- `login.css`: aparência da tela.
- `login2.js`: chamadas ao Supabase Auth e controle da interface.
- `supabase-config.js`: configuração pública do projeto.
- `CONFIGURAR-AUTENTICACAO.md`: instruções complementares já existentes no repositório.

## Configuração

1. Crie ou selecione um projeto no [Supabase](https://supabase.com/).
2. No painel do projeto, localize a Project URL e a chave pública (*publishable* ou anon legada).
3. Confira os valores de `url` e `anonKey` em `supabase-config.js`.
4. Em **Authentication → URL Configuration**, configure a URL principal do site e os endereços permitidos para redirecionamento.
5. Em **Authentication**, confira as opções do provedor de e-mail e a confirmação de cadastro.
6. Publique novamente o site e teste cadastro, confirmação de e-mail, login, persistência da sessão e recuperação de senha.

## Fluxos contemplados no código

- Cadastro com nome, e-mail e senha.
- Login com e-mail e senha.
- Mensagem solicitando confirmação de e-mail quando não há sessão imediata.
- Persistência e renovação automática da sessão.
- Solicitação de recuperação de senha por e-mail.
- Logout pelo controle de acesso, quando uma sessão é encontrada.

## Segurança

Use somente a chave pública apropriada para o frontend. Nunca coloque a chave `service_role`, senhas ou outros segredos em arquivos públicos ou no navegador.

Consulte também [Segurança e boas práticas](Seguranca.md).
