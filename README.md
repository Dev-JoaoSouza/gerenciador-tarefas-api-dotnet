# 🚀 Projeto - API de Gerenciamento de Tarefas com .NET e Entity Framework

Este é um projeto desenvolvido durante a **Trilha .NET da DIO**, no módulo de **API e Entity Framework**.
O objetivo foi colocar em prática os conceitos aprendidos e construir uma aplicação funcional do zero.

## 🎯 Desafio

O desafio consistiu em criar um **sistema de gerenciamento de tarefas**, onde fosse possível organizar a rotina por meio de uma lista de tarefas.
Para isso, implementei um CRUD completo, permitindo:

* Criar novas tarefas
* Consultar tarefas já cadastradas
* Atualizar registros
* Deletar registros

A aplicação foi desenvolvida no formato **Web API** utilizando **.NET** e **Entity Framework**, garantindo persistência de dados e flexibilidade nas consultas.

## 🛠️ Estrutura do Projeto

A classe principal do sistema é a **Tarefa**, que segue o seguinte diagrama:

![Diagrama da classe Tarefa](diagrama.png)

Além disso, foi gerada a migration necessária para atualização do banco de dados e persistência correta das informações.

## Métodos
Foi criao os métodos conforme a seguir:

**Swagger**

![Métodos Swagger](swagger.png)


## 📌 Endpoints Implementados

Os métodos foram construídos e documentados no **Swagger**, permitindo fácil visualização e testes:

| Verbo  | Endpoint               | Parâmetro | Body          |
| ------ | ---------------------- | --------- | ------------- |
| GET    | /Tarefa/{id}           | id        | N/A           |
| PUT    | /Tarefa/{id}           | id        | Schema Tarefa |
| DELETE | /Tarefa/{id}           | id        | N/A           |
| GET    | /Tarefa/ObterTodos     | N/A       | N/A           |
| GET    | /Tarefa/ObterPorTitulo | titulo    | N/A           |
| GET    | /Tarefa/ObterPorData   | data      | N/A           |
| GET    | /Tarefa/ObterPorStatus | status    | N/A           |
| POST   | /Tarefa                | N/A       | Schema Tarefa |

### 📄 Exemplo de Schema (Model de Tarefa)

```json
{
  "id": 0,
  "titulo": "string",
  "descricao": "string",
  "data": "2022-06-08T01:31:07.056Z",
  "status": "Pendente"
}
```
