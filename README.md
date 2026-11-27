
<img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%">

<h1 align="center">📚 BibliotecaQRCode</h1>

<h3 align="center">
  Sistema Integrado de Gestão e Autoatendimento de Bibliotecas
</h3>

<p align="center">
  <i>Transformando a experiência de empréstimo de livros através da tecnologia.</i>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,sqlite,visualstudio" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows_Forms-512BD4?style=for-the-badge">
  <img src="https://img.shields.io/badge/Entity_Framework_Core-68217A?style=for-the-badge">
  <img src="https://img.shields.io/badge/Projeto_Acadêmico-238636?style=for-the-badge">
  <img src="https://img.shields.io/badge/Licença-MIT-blue?style=for-the-badge">
</p>

## 💡 A origem do projeto

Durante minha formação técnica, recebi uma proposta acadêmica para desenvolver uma aplicação desktop utilizando tecnologias previamente estabelecidas, aplicando conhecimentos de programação, modelagem de dados e desenvolvimento de interfaces gráficas.

Decidi aproveitar essa oportunidade para explorar uma ideia própria: transformar o atendimento tradicional de uma biblioteca em uma experiência de autoatendimento.

A proposta foi integrar a identificação dos alunos, a utilização de QR Codes e a gestão administrativa em um único sistema, permitindo que os próprios usuários realizassem empréstimos e devoluções de livros.

Mais do que cumprir os requisitos da atividade, busquei desenvolver uma solução que pudesse ser aplicada a um problema real.

## 🎯 Proposta da solução

O sistema foi idealizado para proporcionar maior autonomia aos alunos, sem retirar do administrador o controle sobre o acervo e as operações realizadas.

A aplicação é dividida em dois ambientes integrados:

- **Autoatendimento:** direcionado aos alunos.
- **Gestão administrativa:** direcionado aos responsáveis pela biblioteca.

Ambos utilizam uma mesma base de dados, permitindo que as operações sejam registradas e acompanhadas.

## 👨‍🎓 Módulo do aluno

### Identificação

O aluno informa sua matrícula na tela de acesso.

O sistema consulta o banco de dados, verifica se existe um cadastro correspondente e direciona o usuário para o ambiente de autoatendimento.

A interface apresenta o nome e a matrícula do aluno identificado.

### Empréstimo de livros

O aluno pode utilizar um leitor de QR Code compatível com entrada via teclado ou informar manualmente o código associado ao livro.

O sistema realiza automaticamente as seguintes operações:

- Identificação do livro cadastrado;
- Verificação de empréstimos atrasados;
- Verificação de disponibilidade do exemplar;
- Registro do empréstimo associado ao aluno;
- Definição do prazo de devolução de sete dias;
- Apresentação da confirmação com o título do livro e o prazo de devolução.

Caso alguma condição não seja atendida, a operação é interrompida e o usuário recebe uma mensagem informativa.

### Devolução de livros

A partir da interface de autoatendimento, o aluno pode acessar a funcionalidade de devolução.

Após informar ou realizar a leitura do QR Code, o sistema:

- Identifica o livro;
- Localiza o empréstimo em andamento mais recente;
- Registra a data da devolução;
- Atualiza a situação do empréstimo;
- Apresenta a confirmação da operação.

O fluxo foi pensado para reduzir a necessidade de intervenção manual durante o atendimento.

## ⚙️ Módulo administrativo

O administrador possui um ambiente próprio, separado da interface utilizada pelos alunos.

O painel permite visualizar e manipular os registros da biblioteca por meio de tabelas integradas ao banco de dados.

### 📚 Gestão do acervo

- Cadastro de novos livros;
- Registro de título e autor;
- Associação de códigos QR aos exemplares;
- Visualização dos livros cadastrados;
- Edição das informações;
- Exclusão de registros, respeitando as restrições do banco de dados.

Os códigos QR associados aos livros permitem sua identificação durante as operações de autoatendimento.

### 👥 Gestão de alunos

- Cadastro de alunos;
- Registro de nome e matrícula;
- Consulta dos registros;
- Atualização de informações;
- Exclusão de registros, respeitando seus vínculos;
- Validação dos campos obrigatórios.

### 📋 Gestão de empréstimos

- Visualização dos empréstimos registrados;
- Identificação do aluno e do livro vinculados;
- Consulta das datas e situações dos empréstimos;
- Registro manual de novos empréstimos;
- Edição dos registros existentes;
- Alteração de datas e situações;
- Exclusão de registros.

O administrador pode realizar operações manualmente, além de acompanhar os registros gerados pelo autoatendimento.

### 🔐 Controle de acesso

- Seleção do perfil de acesso;
- Tela de autenticação administrativa;
- Validação de credenciais;
- Mecanismo de recuperação de acesso.

## 🔄 Fluxo de funcionamento

```mermaid
flowchart TD
    A([BibliotecaQRCode]) --> B{Perfil de acesso}

    B -->|Aluno| C[Informar matrícula]
    C --> D{Aluno cadastrado?}
    D -->|Não| E[Exibir aviso]
    E --> C
    D -->|Sim| F[Autoatendimento]

    F --> G[Empréstimo]
    F --> H[Devolução]

    G --> I[Informar ou ler QR Code]
    I --> J{Validar condições}
    J -->|Impedido| K[Informar motivo]
    J -->|Permitido| L[Registrar empréstimo]
    L --> M[Informar prazo de 7 dias]

    H --> N[Informar ou ler QR Code]
    N --> O{Empréstimo em andamento?}
    O -->|Não| P[Exibir aviso]
    O -->|Sim| Q[Registrar devolução]

    B -->|Administrador| R[Login administrativo]
    R --> S{Credenciais válidas?}
    S -->|Não| R
    S -->|Sim| T[Painel administrativo]

    T --> U[Gestão de livros]
    T --> V[Gestão de alunos]
    T --> W[Gestão de empréstimos]

    U --> X[Cadastrar, consultar, editar e excluir]
    V --> Y[Cadastrar, consultar, editar e excluir]
    W --> Z[Registrar, consultar, editar e excluir]

    L --> DB[(Banco de dados SQLite)]
    Q --> DB
    X <--> DB
    Y <--> DB
    Z <--> DB

    classDef aluno fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef admin fill:#7c3aed,color:#fff,stroke:#6d28d9
    classDef banco fill:#059669,color:#fff,stroke:#047857

    class C,D,E,F,G,H,I,J,K,L,M,N,O,P,Q aluno
    class R,S,T,U,V,W,X,Y,Z admin
    class DB banco
```

## 🗄️ Modelagem de dados

O projeto utiliza um banco de dados relacional para armazenar e relacionar as informações necessárias ao funcionamento da biblioteca.

```mermaid
erDiagram
    ALUNO ||--o{ EMPRESTIMO : realiza
    LIVRO ||--o{ EMPRESTIMO : possui

    ALUNO {
        int Id PK
        string Nome
        string Matricula UK
        string Curso
    }

    LIVRO {
        int Id PK
        string Titulo
        string Autor
        string CodigoQR UK
    }

    EMPRESTIMO {
        int Id PK
        int AlunoId FK
        int LivroId FK
        datetime DataEmprestimo
        datetime DataDevolucao
        string Status
    }
```

O contexto do banco de dados também contempla a entidade administrativa.

Foram implementadas restrições de unicidade para matrículas e códigos QR, além de relacionamentos que restringem a exclusão de alunos e livros vinculados a empréstimos.

## 💻 Tecnologias utilizadas

| Tecnologia | Aplicação no projeto |
|---|---|
| C# | Desenvolvimento da aplicação |
| .NET 8 | Plataforma de execução |
| Windows Forms | Interfaces gráficas |
| Entity Framework Core 9.0.8 | Persistência e manipulação de dados |
| SQLite | Banco de dados relacional local |
| LINQ | Consultas e tratamento de dados |
| Visual Studio | Ambiente de desenvolvimento |

## 🗂️ Organização do projeto

- `Data/` — Contexto e configuração do banco de dados.
- `Models/` — Entidades utilizadas pelo sistema.
- `Migrations/` — Histórico de alterações na estrutura do banco.
- `Resources/` — Recursos visuais da aplicação.
- `FrmEscolha.cs` — Seleção do perfil de acesso.
- `FrmLogin.cs` — Identificação do aluno.
- `FrmEmprestimo.cs` — Autoatendimento e empréstimos.
- `FrmDevolucao.cs` — Processamento de devoluções.
- `FrmAdminLogin.cs` — Autenticação administrativa.
- `FrmAdmin.cs` — Painel de gerenciamento.
- `FrmLivroEditar.cs` — Cadastro e edição de livros.
- `FrmAlunoEditar.cs` — Cadastro e edição de alunos.
- `FrmEmprestimoEditar.cs` — Gerenciamento manual de empréstimos.
- `RoundedButton.cs` — Componente personalizado de interface.

## 🧠 Conhecimentos aplicados

Durante o desenvolvimento, coloquei em prática conceitos de:

- Programação orientada a objetos;
- Modelagem de banco de dados;
- Relacionamento entre entidades;
- Operações CRUD;
- Persistência de informações;
- Manipulação de eventos;
- Desenvolvimento de interfaces gráficas;
- Componentes personalizados;
- Validação de informações;
- Implementação de regras de negócio;
- Integração com dispositivos de entrada;
- Automação de processos;
- Controle de acesso.

## 🚀 Como executar

### Pré-requisitos

- Windows;
- .NET 8 SDK;
- Visual Studio com suporte ao desenvolvimento desktop .NET.

### Configuração

1. Clone ou baixe o repositório.
2. Abra o arquivo `BibliotecaQRCode.sln`.
3. Restaure as dependências NuGet.
4. Verifique a configuração e as migrações do banco de dados.
5. Compile o projeto.
6. Execute a aplicação.

O banco SQLite é configurado para utilizar o arquivo `biblioteca.db` na pasta local de dados do usuário.

Para testar o autoatendimento, é necessário possuir alunos e livros cadastrados.

## 🔮 Possibilidades de evolução

Este projeto representa uma versão acadêmica, com diversas possibilidades de aprimoramento:

- Modernização das interfaces;
- Geração automática de QR Codes;
- Consulta individual do histórico de empréstimos pelo aluno;
- Dashboard administrativo;
- Indicadores de utilização do acervo;
- Relatórios de empréstimos e devoluções;
- Notificações de prazos e atrasos;
- Aprimoramento da autenticação e segurança;
- Padronização das regras de negócio;
- Correção da persistência do campo curso;
- Separação do prazo previsto e da data efetiva de devolução;
- Desenvolvimento de uma versão web.

## 📌 Considerações finais

Este projeto representa minha iniciativa de explorar a tecnologia além dos exercícios tradicionais de programação.

A partir de uma proposta acadêmica, desenvolvi uma ideia própria, combinando diferentes conhecimentos para criar uma solução integrada de gestão e autoatendimento.

Acredito que desenvolver software não significa apenas escrever código, mas compreender necessidades, questionar processos existentes e explorar novas possibilidades.

## 📄 Licença

Projeto disponibilizado sob a licença MIT.

Consulte o arquivo LICENSE.txt para mais informações.

---

<p align="center">
  Desenvolvido por <a href="https://github.com/MillenaKappaun">Millena Kappaun</a>
</p>

<p align="center">
  <i>Grandes soluções começam com a ousadia de questionar o que já existe.</i>
</p>

<img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%">
