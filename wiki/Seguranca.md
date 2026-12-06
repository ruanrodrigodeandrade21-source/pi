# Segurança e boas práticas

A segurança deve fazer parte do desenvolvimento e da operação de qualquer solução que manipule dados de clientes.

## Cuidados com credenciais

- Mantenha no frontend apenas a URL do projeto e a chave pública do Supabase.
- Nunca publique a chave `service_role`, tokens privados, senhas ou credenciais de serviços.
- Se uma credencial privada for exposta, revogue-a e gere outra pelo painel do serviço correspondente.

## Autenticação

- Utilize o Supabase Auth para gerenciar credenciais de usuários.
- Configure corretamente as URLs de retorno e redirecionamento.
- Teste os fluxos de cadastro, confirmação de e-mail, login e recuperação de senha.

## Banco de dados

Caso o projeto passe a armazenar dados de clientes no Supabase, configure políticas de Row Level Security (RLS) e permissões adequadas. Cada usuário deve acessar somente os dados que estiver autorizado a consultar ou alterar.

## Uso responsável de IA e automações

- Defina limites e regras para cada automação.
- Solicite aprovação humana para decisões sensíveis, financeiras ou irreversíveis.
- Evite coletar dados pessoais desnecessários.
- Informe aos usuários quando estiverem interagindo com um sistema automatizado, quando aplicável.
- Revise registros e resultados para identificar falhas.

## Privacidade

Trate dados de clientes com cuidado, limite o acesso às pessoas autorizadas e observe a legislação aplicável, incluindo a LGPD.
