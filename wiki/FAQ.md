# Perguntas frequentes

## O site funciona sem Supabase?

As páginas institucionais podem ser abertas sem autenticação. Os recursos reais de login e cadastro dependem da configuração correta do Supabase.

## Por que aparece a mensagem de que a autenticação não foi configurada?

O JavaScript não encontrou uma configuração válida ou a biblioteca do Supabase não foi carregada. Confira a URL, a chave pública, a ordem dos scripts e o arquivo `supabase-config.js`.

## Por que a confirmação de e-mail pode redirecionar para uma página não encontrada?

Verifique se a URL de retorno configurada no Supabase corresponde a uma página existente, como `/login.html`, e se esse endereço está listado em **Authentication → URL Configuration → Redirect URLs**.

## Todas as ferramentas exibidas no site já estão integradas?

Não necessariamente. n8n, Make, OpenAI, WhatsApp, CRM e ERP são apresentados como possibilidades de integração. A integração efetiva depende de implementação e configuração próprias.

## Como executar o projeto no computador?

Clone ou baixe o repositório, abra a pasta no editor e utilize um servidor local, como Live Server. Veja [Instalação e execução local](Instalacao.md).

## Onde encontro o código-fonte?

No [repositório da CRIAtech no GitHub](https://github.com/ruanrodrigodeandrade21-source/pi).
