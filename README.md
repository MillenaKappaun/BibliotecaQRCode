
<img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%">

<h1 align="center">📚 Biblioteca de Autoatendimento</h1>

<h3 align="center">
  Tecnologia, autonomia e inovação na gestão de bibliotecas
</h3>

<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,sqlite,visualstudio" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows_Forms-512BD4?style=for-the-badge">
  <img src="https://img.shields.io/badge/Entity_Framework_Core-68217A?style=for-the-badge">
  <img src="https://img.shields.io/badge/Projeto_Acadêmico-238636?style=for-the-badge">
  <img src="https://img.shields.io/badge/Licença-MIT-blue?style=for-the-badge">
</p>

## 💡 Como surgiu a ideia?

Este projeto nasceu de uma proposta acadêmica que estabelecia o desenvolvimento de uma aplicação desktop utilizando C#, .NET 8, Windows Forms, Entity Framework Core e um banco de dados local.

Enxerguei nessa atividade uma oportunidade de ir além dos requisitos técnicos e desenvolver uma solução que pudesse ser aplicada a um ambiente real.

A partir dessa iniciativa, idealizei um sistema de autoatendimento para bibliotecas, utilizando QR Codes para facilitar os processos de empréstimo e devolução de livros.

Minha intenção foi explorar como a tecnologia pode proporcionar maior autonomia aos usuários, reduzir tarefas manuais e transformar processos tradicionais em experiências mais práticas e eficientes.

## 🎯 Objetivo

Desenvolver uma aplicação desktop capaz de automatizar operações de uma biblioteca, integrando identificação de alunos, gerenciamento do acervo, empréstimos e devoluções em um único sistema.

## ✨ Funcionalidades

### 👤 Autoatendimento

- Identificação do aluno pela matrícula;
- Identificação de livros pelo código QR;
- Registro de empréstimos;
- Registro de devoluções;
- Confirmação das operações;
- Consulta de disponibilidade dos livros.

### ⚙️ Área administrativa

- Gerenciamento de alunos;
- Gerenciamento de livros;
- Controle de empréstimos;
- Edição de registros;
- Interface administrativa separada do autoatendimento.

### 🛡️ Regras de negócio

- Bloqueio de novos empréstimos para alunos com devoluções em atraso;
- Impedimento de empréstimo de livros que já estão emprestados;
- Validação dos códigos informados;
- Definição automática do prazo de devolução de sete dias;
- Atualização da situação do empréstimo após a devolução.

## 🔄 Fluxo de funcionamento

```mermaid
flowchart TD
    A[Início] --> B{Escolher operação}
    B --> C[Empréstimo]
    B --> D[Devolução]

    C --> E[Informar matrícula]
    E --> F[Identificar livro pelo QR Code]
    F --> G{Empréstimo permitido?}
    G -->|Sim| H[Registrar empréstimo]
    G -->|Não| I[Exibir aviso]

    D --> J[Identificar livro pelo QR Code]
    J --> K{Existe empréstimo ativo?}
    K -->|Sim| L[Registrar devolução]
    K -->|Não| I

    H --> M[(Banco de dados SQLite)]
    L --> M
```

## 💻 Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| C# | Linguagem de programação |
| .NET 8 | Plataforma de desenvolvimento |
| Windows Forms | Interface gráfica desktop |
| Entity Framework Core | Persistência e manipulação de dados |
| SQLite | Banco de dados local |
| LINQ | Consultas e tratamento de informações |
| Visual Studio | Ambiente de desenvolvimento |

## 🗂️ Estrutura do projeto

```text
BibliotecaQRCode/
├── Data/
├── Models/
├── Migrations/
├── Resources/
├── Properties/
├── FrmAdmin.cs
├── FrmAdminLogin.cs
├── FrmAlunoEditar.cs
├── FrmDevolucao.cs
├── FrmEmprestimo.cs
├── FrmEmprestimoEditar.cs
├── FrmEscolha.cs
├── FrmLivroEditar.cs
├── FrmLogin.cs
├── RoundedButton.cs
├── Program.cs
└── BibliotecaQRCode.sln
```

## 🧠 Conhecimentos aplicados

O desenvolvimento deste projeto permitiu colocar em prática diversos conceitos:

- Programação orientada a objetos;
- Modelagem de dados;
- Relacionamento entre entidades;
- Operações CRUD;
- Persistência de informações;
- Manipulação de eventos;
- Desenvolvimento de interfaces gráficas;
- Implementação de regras de negócio;
- Validação de informações;
- Automação de processos.

## 🚀 Como executar

### Pré-requisitos

- Sistema operacional Windows;
- .NET 8 SDK;
- Visual Studio com suporte ao desenvolvimento desktop .NET.

### Instalação

1. Clone ou baixe o repositório.
2. Abra o arquivo `BibliotecaQRCode.sln` no Visual Studio.
3. Restaure os pacotes NuGet.
4. Verifique a configuração do banco de dados local.
5. Compile a solução.
6. Pressione F5 para executar.

O sistema foi preparado para receber códigos de leitores QR que simulam a digitação pelo teclado.

## 🔮 Possibilidades de evolução

- Modernização da interface gráfica;
- Geração automática de QR Codes;
- Dashboard com indicadores da biblioteca;
- Relatórios de empréstimos e devoluções;
- Notificações de prazos e atrasos;
- Aprimoramento da autenticação;
- Desenvolvimento de uma versão web;
- Adaptação para diferentes instituições.

## 💭 Considerações finais

Mais do que cumprir uma proposta acadêmica, este projeto representa minha vontade de explorar possibilidades, questionar processos tradicionais e desenvolver soluções com propósito.

A tecnologia não precisa apenas digitalizar uma atividade existente. Ela também pode transformar a maneira como essa atividade é realizada.

Este sistema representa uma etapa importante da minha trajetória no desenvolvimento de software e do meu interesse por automação, inovação e empreendedorismo.

## 📄 Licença

Este projeto está disponível sob a licença MIT.
Consulte o arquivo LICENSE.txt para mais informações.

---

<p align="center">
  Desenvolvido por <a href="https://github.com/MillenaKappaun">Millena Kappaun</a>
</p>

<p align="center">
  <i>Grandes soluções começam com a ousadia de questionar o que já existe.</i>
</p>

<img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%">

