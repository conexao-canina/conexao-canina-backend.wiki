# 🐾 Documentação do Backend - Conexão Canina

#### Este é o backend da aplicação de encontro de cães, desenvolvido com ASP.NET Web API utilizando Clean Architecture. A API permite o gerenciamento de perfis de cães, fotos e históricos de saúde. Além disso, oferece funcionalidades de autenticação e autorização para permitir que usuários administrem os dados dos seus cães.


## 🏛️ Estrutura do Projeto
* Linguagem: C#
* Framework: ASP.NET Web API
* Arquitetura: Clean Architecture
* ORM: Entity Framework Core
* Autenticação: JWT (Json Web Token)
* Banco de Dados: SQL Server

## 🔗 Endpoints da API

### Cão

| Método  | Endpoint                                     | Descrição                                                        |
|---------|----------------------------------------------|------------------------------------------------------------------|
| `GET`   | `/api/Cao/{id}`                              | Retorna as informações de um cão específico.                     |
| `GET`   | `/api/Cao/{id}/detalhes`                     | Retorna os detalhes completos de um cão, como raça, idade, etc.   |
| `GET`   | `/api/Cao/verificar-permissao/{caoId}/{usuarioId}` | Verifica se o usuário tem permissão para editar ou visualizar o perfil do cão. |
| `POST`  | `/api/Cao`                                   | Cria um novo perfil de cão.                                      |
| `PUT`   | `/api/Cao/{id}/aprovar`                      | Aprova o cadastro de um cão, tornando-o público no sistema.       |
| `PUT`   | `/api/Cao/editar`                            | Edita as informações de um cão.                                  |
| `PUT`   | `/api/Cao/{id}/atualizar-informacoes`         | Atualiza informações específicas do cão (como nome, idade, etc.). |
| `PUT`   | `/api/Cao/publicar/{id}`                     | Publica ou remove o perfil de um cão do diretório público.        |
| `DELETE`| `/api/Cao/{id}`                              | Remove um cão do sistema.                                        |

### Foto

| Método  | Endpoint                                     | Descrição                                                        |
|---------|----------------------------------------------|------------------------------------------------------------------|
| `POST`  | `/api/Foto/{caoId}/upload`                   | Faz o upload de uma foto para o perfil de um cão.                |
| `PUT`   | `/api/Foto/reordenar`                        | Reordena as fotos de um cão.                                     |
| `DELETE`| `/api/Foto/{fotoId}`                         | Remove uma foto específica de um cão.                            |
| `GET`   | `/api/Foto/{caoId}/galeria`                  | Retorna todas as fotos de um cão em uma galeria.                 |

### Histórico de Saúde

| Método  | Endpoint                                     | Descrição                                                        |
|---------|----------------------------------------------|------------------------------------------------------------------|
| `GET`   | `/api/HistoricoSaude/{caoId}`                | Retorna o histórico de saúde de um cão.                          |
| `POST`  | `/api/HistoricoSaude`                        | Adiciona um novo registro ao histórico de saúde de um cão.        |
| `PUT`   | `/api/HistoricoSaude`                        | Atualiza um registro existente no histórico de saúde de um cão.   |

---

## 🔐 Estrutura de Autenticação e Autorização

A API utiliza **JWT (Json Web Tokens)** para autenticação. Todos os endpoints que envolvem a criação, edição ou remoção de dados são protegidos por autenticação e requerem que o token JWT seja fornecido no cabeçalho da requisição.

### Exemplo de uso do JWT

Nas requisições que exigem autenticação, adicione o token JWT no cabeçalho da seguinte forma:

```bash
Authorization: Bearer {token}
`````
_Certifique-se de substituir {token} pelo token JWT válido fornecido no processo de login._

## ⚙️ Instalação e Configuração

### Pré-requisitos

Antes de começar, certifique-se de ter os seguintes requisitos instalados:

- .NET 6
- SQL Server
- Ferramenta de gerenciamento de pacotes NuGet

### Passos

Siga os passos abaixo para configurar e rodar o projeto localmente:

1. **Clone o repositório:**

   Execute o seguinte comando no seu terminal para clonar o repositório:

````bash
   git clone https://github.com/conexao-canina/conexao-canina-backend.git
````
2. **Instale as dependências do projeto:**

   Após clonar o repositório, navegue até o diretório do projeto e instale as dependências necessárias:

````bash
dotnet restore
````

3. **Configure o banco de dados:**

Edite o arquivo _appsettings.json_ para configurar a string de conexão do banco de dados. Altere o campo DefaultConnection para refletir seu servidor e credenciais do SQL Server:

````json
"ConnectionStrings": {
  "DefaultConnection": "Server=localhost;Database=ConexaoCanina;User Id=seuusuario;Password=suasenha;"
}
````

4. **Rode as migrações:**

Execute o seguinte comando para aplicar as migrações e configurar o banco de dados:

````bash
dotnet ef database update
````

5. **Execute a aplicação:**

Com o banco de dados configurado e as dependências instaladas, você pode rodar a aplicação com o seguinte comando:

````bash
dotnet run
````

_(05/10/2024)_ 
_João Veasey Pedro_