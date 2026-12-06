# Wiki da CRIAtech — Automação & Inteligência Artificial

Bem-vindo à documentação completa da **CRIAtech**. Este documento reúne em uma única página as informações sobre o projeto, seus objetivos, funcionalidades, tecnologias, estrutura de arquivos, instalação, autenticação, segurança e publicação.

- **Site:** https://criatech.vercel.app
- **Repositório:** https://github.com/ruanrodrigodeandrade21-source/pi

---

## 1. Sobre o projeto

A **CRIAtech** é um projeto de automação empresarial que busca reduzir tarefas repetitivas, otimizar processos e liberar tempo para que as equipes possam se concentrar em atividades estratégicas.

A proposta é conectar ferramentas e utilizar recursos de inteligência artificial para apoiar atividades como atendimento ao cliente, agendamentos, vendas, rotinas administrativas e geração de relatórios.

### Problema que busca resolver

Muitas empresas gastam tempo com processos manuais, informações espalhadas em diferentes ferramentas e tarefas repetitivas. Isso pode dificultar o atendimento, atrasar atividades e reduzir a produtividade das equipes.

### Objetivo

Apresentar uma proposta de solução digital capaz de conectar ferramentas e automatizar etapas de processos empresariais, mantendo regras claras e supervisão humana quando necessário.

### Público-alvo

Pequenas e médias empresas e equipes que desejam organizar processos, reduzir tarefas operacionais e explorar automações adequadas à sua realidade.

### Objetivo acadêmico

O Projeto Integrador reúne conhecimentos de desenvolvimento web, estruturação com HTML, estilização com CSS, programação JavaScript, responsividade e integração com um serviço externo de autenticação.

---

## 2. Funcionalidades e páginas

### Página inicial — `index.html`

Apresenta a CRIAtech, sua proposta de valor e os principais caminhos de navegação do site.

### Soluções — `solucaos.html`

Apresenta possibilidades de automação organizadas por área:

- **Atendimento com IA:** apoio a respostas, triagem e encaminhamento para a equipe.
- **Agendamento inteligente:** organização de agendamentos, confirmações e reagendamentos.
- **Automação comercial:** apoio ao acompanhamento de contatos e oportunidades.
- **Integração de sistemas:** comunicação entre ferramentas, como CRM e ERP.
- **Rotinas administrativas:** organização de documentos, planilhas e relatórios.
- **Agentes personalizados:** assistentes voltados a tarefas específicas, com limites definidos.
- **Financeiro assistido:** lembretes e organização financeira com aprovação humana.
- **Marketing e pós-venda:** apoio ao relacionamento com clientes, respeitando autorizações.

### Como funciona — `como-funciona.html`

Explica o processo proposto em quatro etapas:

1. **Entender a operação:** mapear tarefas, identificar necessidades e escolher um processo que possa ser melhorado.
2. **Desenhar a solução:** definir integrações, regras, limites, responsabilidades e escopo.
3. **Construir e testar:** implementar por etapas, testar falhas e validar a solução com supervisão.
4. **Acompanhar e evoluir:** monitorar resultados, revisar indicadores e planejar melhorias.

### Planos — `planos.html`

Apresenta opções de planos e formas de contato para conversar sobre necessidades e orçamento.

### Área do cliente — `login.html`

Disponibiliza interface para login e cadastro. O código também contempla recuperação de senha e integração com Supabase Auth, desde que a configuração esteja correta.

### Navegação responsiva

O menu do site possui comportamento adaptado para telas menores, com interação controlada por JavaScript e estilos CSS.

---

## 3. Tecnologias utilizadas

| Tecnologia/serviço | Utilização |
|---|---|
| HTML5 | Estrutura e conteúdo das páginas. |
| CSS3 | Identidade visual, layout e responsividade. |
| JavaScript | Interações, menu e lógica da interface de autenticação. |
| Supabase Auth | Serviço externo para autenticação de usuários. |
| Vercel | Hospedagem e publicação do site. |
| GitHub | Versionamento e armazenamento do código-fonte. |

### Ferramentas apresentadas como possibilidades de integração

O site também apresenta ferramentas e serviços que podem compor soluções de automação:

- **n8n e Make:** automação e integração de fluxos.
- **OpenAI:** recursos de inteligência artificial.
- **WhatsApp:** canal de comunicação com clientes.
- **CRM e ERP:** sistemas de relacionamento e gestão empresarial.

> **Importante:** essas ferramentas são apresentadas como possibilidades de integração. Sua presença no site não significa que todas estejam implementadas ou conectadas nesta versão do projeto.

---

## 4. Estrutura dos arquivos

Principais arquivos identificados no repositório:

```text
pi/
├── CONFIGURAR-AUTENTICACAO.md
├── README.md
├── wiki/
│   └── Home.md
├── index.html
├── solucaos.html
├── como-funciona.html
├── planos.html
├── style.css
├── planos.css
├── script.js
├── login.html
├── login.css
├── login2.js
└── supabase-config.js
```

| Arquivo | Descrição |
|---|---|
| `index.html` | Página inicial. |
| `solucaos.html` | Apresentação das soluções. |
| `como-funciona.html` | Etapas do processo de trabalho. |
| `planos.html` | Apresentação dos planos. |
| `style.css` | Estilos gerais do site e ajustes responsivos. |
| `planos.css` | Estilos específicos da página de planos. |
| `script.js` | Interações gerais, incluindo o menu. |
| `login.html` | Interface de login e cadastro. |
| `login.css` | Estilos da área de autenticação. |
| `login2.js` | Lógica do fluxo de autenticação no navegador. |
| `supabase-config.js` | URL e chave pública do projeto Supabase. |
| `CONFIGURAR-AUTENTICACAO.md` | Orientações complementares para configurar o Supabase. |

A estrutura pode mudar durante o desenvolvimento. Consulte o repositório para conferir a versão mais recente.

---

## 5. Instalação e execução local

### Requisitos

- Git (opcional, para clonar o repositório).
- Navegador atualizado.
- Editor de código, como Visual Studio Code.
- Extensão de servidor local, como Live Server.

### Baixar o projeto

Clone o repositório:

```bash
git clone https://github.com/ruanrodrigodeandrade21-source/pi.git
```

Entre na pasta:

```bash
cd pi
```

### Executar

1. Abra a pasta do projeto no Visual Studio Code.
2. Inicie um servidor local, por exemplo, usando a extensão Live Server.
3. Abra a página inicial (`index.html`) pelo endereço local fornecido pelo servidor.
4. Navegue pelas páginas usando o menu do site.

As páginas institucionais podem ser visualizadas localmente sem uma conta. Para testar login, cadastro e recuperação de senha, configure primeiro o Supabase.

---

## 6. Autenticação com Supabase

A área de acesso utiliza o **Supabase Auth** para gerenciar cadastro, login, sessão e recuperação de senha. As senhas são gerenciadas pelo serviço Supabase, não devem ser armazenadas manualmente no código do navegador.

### Arquivos envolvidos

- `login.html`: interface de login e cadastro.
- `login.css`: aparência da tela.
- `login2.js`: chamadas ao Supabase Auth e controle da interface.
- `supabase-config.js`: configuração pública do projeto.
- `CONFIGURAR-AUTENTICACAO.md`: instruções complementares.

### Configuração

1. Crie ou selecione um projeto no [Supabase](https://supabase.com/).
2. No painel do projeto, localize a **Project URL** e a chave pública (*publishable* ou anon legada).
3. Confira os valores de `url` e `anonKey` em `supabase-config.js`.
4. Em **Authentication → URL Configuration**, configure a URL principal do site e os endereços permitidos para redirecionamento.
5. Em **Authentication**, confira as opções do provedor de e-mail e a confirmação de cadastro.
6. Publique novamente o site e teste cadastro, confirmação de e-mail, login, persistência da sessão e recuperação de senha.

### Fluxos contemplados no código

- Cadastro com nome, e-mail e senha.
- Login com e-mail e senha.
- Mensagem solicitando confirmação de e-mail quando não há sessão imediata.
- Persistência e renovação automática da sessão.
- Solicitação de recuperação de senha por e-mail.
- Logout pelo controle de acesso, quando uma sessão é encontrada.

---

## 7. Segurança e boas práticas

A segurança deve fazer parte do desenvolvimento e da operação de qualquer solução que manipule dados de clientes.

### Cuidados com credenciais

- Mantenha no frontend apenas a URL do projeto e a chave pública do Supabase.
- Nunca publique a chave `service_role`, tokens privados, senhas ou credenciais de serviços.
- Se uma credencial privada for exposta, revogue-a e gere outra pelo painel do serviço correspondente.

### Autenticação e banco de dados

- Utilize o Supabase Auth para gerenciar credenciais de usuários.
- Configure corretamente as URLs de retorno e redirecionamento.
- Caso o projeto passe a armazenar dados de clientes no Supabase, configure políticas de **Row Level Security (RLS)** e permissões adequadas.
- Cada usuário deve acessar somente os dados que estiver autorizado a consultar ou alterar.

### Uso responsável de IA e automações

- Defina limites e regras para cada automação.
- Solicite aprovação humana para decisões sensíveis, financeiras ou irreversíveis.
- Evite coletar dados pessoais desnecessários.
- Informe aos usuários quando estiverem interagindo com um sistema automatizado, quando aplicável.
- Revise registros e resultados para identificar falhas.

### Privacidade

Trate dados de clientes com cuidado, limite o acesso às pessoas autorizadas e observe a legislação aplicável, incluindo a LGPD.

---

## 8. Publicação na Vercel

O repositório pode ser conectado à [Vercel](https://vercel.com/) para publicação do site.

### Fluxo geral

1. Acesse a Vercel e entre na sua conta.
2. Importe o repositório GitHub da CRIAtech.
3. Confira se a configuração de build corresponde à estrutura do repositório. Para páginas estáticas, normalmente não é necessária uma etapa de build.
4. Defina a pasta raiz como a raiz do repositório, caso não tenha uma subpasta específica para o site.
5. Faça o deploy.
6. Após cada atualização enviada à branch configurada, a Vercel poderá gerar uma nova implantação automaticamente.

### Domínio e autenticação

Se utilizar domínio personalizado, configure-o no painel da Vercel e atualize no Supabase a **Site URL** e as **Redirect URLs** para incluir o domínio correto.

### Verificação após publicar

- Abra a página inicial.
- Teste os links de navegação.
- Confira a apresentação em celular e desktop.
- Teste a tela de login.
- Verifique os redirecionamentos de confirmação e recuperação de senha, caso a autenticação esteja habilitada.

---

## 9. Perguntas frequentes

### O site funciona sem Supabase?

As páginas institucionais podem ser abertas sem autenticação. Os recursos reais de login e cadastro dependem da configuração correta do Supabase.

### Por que aparece a mensagem de que a autenticação não foi configurada?

O JavaScript não encontrou uma configuração válida ou a biblioteca do Supabase não foi carregada. Confira a URL, a chave pública, a ordem dos scripts e o arquivo `supabase-config.js`.

### Por que a confirmação de e-mail pode redirecionar para uma página não encontrada?

Verifique se a URL de retorno configurada no Supabase corresponde a uma página existente, como `/login.html`, e se esse endereço está listado em **Authentication → URL Configuration → Redirect URLs**.

### Todas as ferramentas exibidas no site já estão integradas?

Não necessariamente. n8n, Make, OpenAI, WhatsApp, CRM e ERP são apresentados como possibilidades de integração. A integração efetiva depende de implementação e configuração próprias.

### Como executar o projeto no computador?

Clone ou baixe o repositório, abra a pasta no editor e utilize um servidor local, como Live Server. Consulte a seção **Instalação e execução local** desta página.

### Onde encontro o código-fonte?

No [repositório da CRIAtech no GitHub](https://github.com/ruanrodrigodeandrade21-source/pi).

---

## 10. Equipe e informações acadêmicas

**Projeto Integrador — Técnico em Informática para Internet.**

Os nomes dos integrantes, turma, unidade curricular e orientação devem ser preenchidos conforme os dados oficiais do trabalho.

## 11. Licença

Este projeto foi desenvolvido para fins educacionais. Caso deseje permitir reutilização ou distribuição formal do código, adicione uma licença ao repositório.

---

**Documentação da CRIAtech** — conteúdo reunido em uma única página para facilitar a leitura e consulta.
