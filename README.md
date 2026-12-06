# CRIAtech — Automação & Inteligência Artificial

A **CRIAtech** é um projeto de automação empresarial que busca reduzir tarefas repetitivas, otimizar processos e liberar tempo para que as equipes foquem no que realmente importa. A proposta é conectar ferramentas e utilizar inteligência artificial para apoiar atividades como atendimento ao cliente, agendamentos, rotinas administrativas, vendas e geração de relatórios.

🌐 **Site do projeto:** https://criatech.vercel.app  
📦 **Repositório:** https://github.com/ruanrodrigodeandrade21-source/pi

## ✨ Sobre o projeto

O site apresenta a proposta da CRIAtech, suas soluções, o processo de implantação e os planos de atendimento. O projeto também possui uma área de acesso de clientes com interface de login e cadastro, preparada para autenticação com Supabase.

A ideia central é ajudar empresas a economizar tempo e organizar melhor suas operações por meio de automações e integrações.

## 📚 Documentação / Wiki

A documentação completa do projeto está organizada na pasta **[wiki](wiki/Home.md)**. Ela contém informações sobre:

- Apresentação e objetivos do projeto;
- Funcionalidades e páginas do site;
- Tecnologias utilizadas;
- Estrutura dos arquivos;
- Instalação e execução local;
- Autenticação com Supabase;
- Segurança e boas práticas;
- Publicação na Vercel;
- Perguntas frequentes.

## 🚀 Funcionalidades e páginas

- **Página inicial:** apresentação da CRIAtech e de sua proposta de valor.
- **Soluções:** apresentação de possibilidades de automação, como atendimento com IA, agendamento inteligente, automação comercial, integração de sistemas, rotinas administrativas, agentes personalizados, apoio financeiro e pós-venda.
- **Como funciona:** explica as etapas de diagnóstico, planejamento, desenvolvimento, testes e acompanhamento.
- **Planos:** apresenta as opções Essencial, Profissional e Avançado, com valores estimados e contato para orçamento.
- **Área do cliente:** interface de login, criação de conta e recuperação de senha, integrada ao fluxo de autenticação do Supabase.
- **Menu responsivo:** navegação adaptada para dispositivos móveis.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| HTML5 | Estrutura e conteúdo das páginas |
| CSS3 | Estilização, identidade visual e responsividade |
| JavaScript | Interações da interface e menu mobile |
| Supabase Auth | Serviço de autenticação de usuários |
| Vercel | Hospedagem e publicação do site |

O projeto também apresenta ferramentas e serviços que podem fazer parte das soluções de automação, como **n8n, Make, OpenAI, WhatsApp, CRM e ERP**. A presença dessas ferramentas no site representa possibilidades de integração, não significa que todas estejam necessariamente conectadas nesta versão.

## 📁 Estrutura do projeto

```text
pi/
├── CONFIGURAR-AUTENTICACAO.md
├── README.md
├── wiki/
│   ├── Home.md
│   ├── Sobre-o-projeto.md
│   ├── Funcionalidades.md
│   ├── Tecnologias.md
│   ├── Estrutura-do-projeto.md
│   ├── Instalacao.md
│   ├── Autenticacao.md
│   ├── Seguranca.md
│   ├── Publicacao.md
│   └── FAQ.md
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

## 💻 Como executar localmente

1. Faça o download do projeto ou clone o repositório:

   ```bash
   git clone https://github.com/ruanrodrigodeandrade21-source/pi.git
   ```

2. Entre na pasta:

   ```bash
   cd pi
   ```

3. Abra a pasta em seu editor de código, como o Visual Studio Code.

4. Execute o projeto com uma extensão de servidor local, como **Live Server**, ou publique-o em uma hospedagem de páginas estáticas.

5. Acesse a página inicial pelo endereço local fornecido pelo servidor.

## 🔐 Configuração da autenticação

A área de login utiliza a biblioteca JavaScript do Supabase e lê as configurações presentes em `supabase-config.js`.

Para utilizar a autenticação em outro ambiente:

1. Crie ou utilize um projeto no [Supabase](https://supabase.com/).
2. Confira a URL do projeto e a chave pública (*publishable key* ou chave anon, conforme a configuração do projeto).
3. Atualize os valores de `url` e `anonKey` em `supabase-config.js`.
4. No painel do Supabase, configure as URLs permitidas do site e o endereço de redirecionamento de confirmação de e-mail para a página `/login.html`.
5. Habilite e configure o provedor de e-mail em **Authentication**.

**Segurança:** nunca coloque a chave `service_role`, senhas ou outros segredos no código do navegador ou no repositório. Utilize somente a chave pública apropriada para aplicações frontend e configure as políticas de acesso do banco de dados (RLS) quando houver dados armazenados.

## 📱 Responsividade

As páginas utilizam layouts adaptáveis para diferentes tamanhos de tela. O menu mobile é controlado por JavaScript e os estilos CSS ajustam a navegação e o conteúdo para celulares e tablets.

## 🎯 Objetivo do Projeto Integrador

Aplicar conhecimentos de desenvolvimento web na construção de uma solução digital com proposta prática, reunindo estruturação de páginas, estilização, programação no lado do cliente, responsividade e integração com um serviço externo de autenticação.

## 👥 Equipe e informações acadêmicas

Projeto Integrador — Técnico em Informática para Internet.

> Atualize esta seção com os nomes dos integrantes, turma, unidade curricular e orientação, conforme os dados oficiais do trabalho.

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais. Caso deseje permitir reutilização ou distribuição formal do código, adicione uma licença ao repositório.
