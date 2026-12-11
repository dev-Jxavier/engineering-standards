# Nomenclatura

## NAME-01 — Arquivos e tipos com sufixo do artefato

**Regra:** arquivos em kebab-case, com o tipo do artefato como sufixo. O nome do tipo (classe) usa o mesmo nome, com o tipo como sufixo.

**Por quê:** pelo nome do arquivo já se sabe o que ele contém e em qual camada está.

| Artefato | Arquivo | Tipo |
|---|---|---|
| Entidade | `user.entity` | `User` |
| Caso de uso | `create-user.use-case` | `CreateUserUseCase` |
| Repository (contrato) | `users.repository` | `UsersRepository` |
| Gateway (contrato) | `hash.gateway` | `HashGateway` |
| Erro | `user-not-found.error` | `UserNotFoundError` |
| DTO | `create-user.dto` | `CreateUserDto` |
| Controller | `users.controller` | `UsersController` |
| Módulo | `users.module` | `UsersModule` |

A entidade é a exceção: o tipo não leva o sufixo (`User`, não `UserEntity`).

## NAME-02 — Implementação leva a tecnologia como prefixo

**Regra:** o nome da implementação é a tecnologia seguida do nome do contrato.

**Por quê:** fica claro qual contrato está sendo implementado e com qual tecnologia, e várias implementações podem coexistir.

**Exemplo:**

```
<tecnologia>-users.repository  →  <Tecnologia>UsersRepository implements UsersRepository
<tecnologia>-hash.gateway      →  <Tecnologia>HashGateway implements HashGateway
```

## NAME-03 — Pacote de infra com sufixo `Module`

**Regra:** o pacote que liga um contrato à sua implementação recebe o nome da implementação (ou do contrato, se for compartilhado) seguido de `Module`.

**Exemplo:**

```
<tecnologia>-users-repository.module  →  <Tecnologia>UsersRepositoryModule
hash-gateway.module                   →  HashGatewayModule
```

## NAME-04 — Singular e plural

**Regra:** entidade e caso de uso no singular; módulo, repository e controller no plural. Exceção: caso de uso que trata de vários itens vai no plural.

**Exemplo:**

```
User, CreateUserUseCase, UpdateUserUseCase     // singular
users/, UsersRepository, UsersController       // plural
FindAllUsersUseCase                            // exceção
```

## NAME-05 — Casos de uso como `<Verbo><Entidade>UseCase`

**Regra:** o nome do caso de uso é um verbo seguido da entidade. Verbos padrão: `Create`, `FindOne`, `FindAll`, `Update`, `Delete`. Operações específicas do negócio usam um verbo que as descreva.

**Exemplo:**

```
CreateUserUseCase
FindOneUserUseCase
FindAllUsersUseCase
UpdateUserUseCase
DeleteUserUseCase
ChangeUserPasswordUseCase
```

## NAME-06 — Tipos de entrada, saída e erro

**Regra:** os tipos de entrada e saída de um caso de uso se chamam `<CasoDeUso>Input` e `<CasoDeUso>Output`. Erros se chamam `<Motivo>Error`.

**Exemplo:**

```
CreateUserInput, CreateUserOutput
FindAllUsersOutput
UserNotFoundError, EmailAlreadyInUseError
```

## NAME-07 — Código e mensagens em inglês

**Regra:** nomes no código e mensagens de erro são escritos em inglês.

**Exemplo:**

```
✅ UserNotFoundError("User not found")
❌ UsuarioNaoEncontradoError("Usuário não encontrado")
```
