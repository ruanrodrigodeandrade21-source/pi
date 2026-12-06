# Instalação e execução local

## Requisitos

- Git (opcional, para clonar o repositório).
- Navegador atualizado.
- Editor de código, como Visual Studio Code.
- Extensão de servidor local, como Live Server, para executar as páginas durante o desenvolvimento.

## Baixar o projeto

Clone o repositório:

```bash
git clone https://github.com/ruanrodrigodeandrade21-source/pi.git
```

Entre na pasta:

```bash
cd pi
```

Também é possível baixar o projeto em formato ZIP pela página do GitHub.

## Executar

1. Abra a pasta do projeto no Visual Studio Code.
2. Inicie um servidor local, por exemplo, usando a extensão Live Server.
3. Abra a página inicial (`index.html`) pelo endereço local fornecido pelo servidor.
4. Navegue pelas páginas usando o menu do site.

## Observação sobre autenticação

As páginas de apresentação podem ser visualizadas localmente sem uma conta. Para testar login, cadastro e recuperação de senha, configure primeiro um projeto Supabase e os endereços autorizados conforme a página [Autenticação com Supabase](Autenticacao.md).
