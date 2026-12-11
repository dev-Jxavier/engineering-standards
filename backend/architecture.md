# Arquitetura

## ARCH-01 — Três camadas por módulo

**Regra:** cada módulo de negócio é dividido em `domain`, `application` e `infra`, e as dependências só apontam para dentro: `infra → application → domain`.

**Por quê:** as regras de negócio ficam isoladas de banco, protocolo e bibliotecas, e a infraestrutura pode mudar sem tocar nelas.

**Exemplo:**

```
users/
  domain/        # entidades
  application/   # casos de uso, contratos, erros
  infra/         # implementações dos contratos e borda
```

## ARCH-02 — Domínio sem dependências externas

**Regra:** as entidades da camada `domain` não importam nada de `application`, `infra` nem de bibliotecas externas.

**Por quê:** o domínio é o centro do sistema; se ele depender de algo de fora, a inversão de dependência deixa de existir.

**Exemplo:**

```
entity User
  id
  name
  email
  password
```

## ARCH-03 — Contratos na aplicação, implementações na infra

**Regra:** a camada `application` define contratos (interfaces ou classes abstratas). A camada `infra` os implementa.

**Por quê:** quem define o contrato é quem precisa dele; a implementação se adapta à aplicação, e não o contrário.

**Exemplo:**

```
// application/repositories/users.repository
contract UsersRepository
  create(data): User
  findById(id): User | null
  findByEmail(email): User | null
  update(id, data)
  delete(id)

// infra/database/<tecnologia>-users.repository
class <Tecnologia>UsersRepository implements UsersRepository
```

## ARCH-04 — Repository para persistência, gateway para serviços externos

**Regra:** use **repository** para o contrato de persistência das entidades do módulo e **gateway** para o contrato de qualquer serviço externo (hash, e-mail, etc.).

**Por quê:** o nome deixa claro o papel da dependência e onde procurar sua implementação.

**Exemplo:**

```
contract UsersRepository    // persistência de User
contract HashGateway        // serviço externo de hash
  hash(data): string
  compare(data, hashed): boolean
```

## ARCH-05 — Caso de uso depende do contrato

**Regra:** o caso de uso recebe suas dependências pelo tipo do contrato, nunca pela implementação.

**Por quê:** trocar a tecnologia de persistência ou de um serviço externo não muda o caso de uso.

**Exemplo:**

```
✅ CreateUserUseCase(usersRepository: UsersRepository, hashGateway: HashGateway)
❌ CreateUserUseCase(usersRepository: <Tecnologia>UsersRepository)
```

## ARCH-06 — Um caso de uso por classe, com `execute`

**Regra:** cada caso de uso é uma unidade própria com um único método público, `execute`.

**Por quê:** cada operação fica pequena, fácil de encontrar e de testar, e todas têm a mesma forma de chamar.

**Exemplo:**

```
class CreateUserUseCase
  execute(input): output

class DeleteUserUseCase
  execute(id)
```

## ARCH-07 — Entrada e saída próprias do caso de uso

**Regra:** o caso de uso declara seus próprios tipos de entrada e saída (`<CasoDeUso>Input`, `<CasoDeUso>Output`) e não usa os DTOs da borda.

**Por quê:** a aplicação não fica presa ao formato do protocolo; a mesma operação pode ser chamada por outra borda.

**Exemplo:**

```
type CreateUserInput  = User without id
type CreateUserOutput = User without password

class CreateUserUseCase
  execute(data: CreateUserInput): CreateUserOutput
```

## ARCH-08 — Saída sem dados sensíveis

**Regra:** a saída de um caso de uso nunca expõe dados sensíveis, como a senha.

**Por quê:** o que sai do caso de uso pode chegar ao cliente; a proteção fica no lugar que monta a resposta, não na borda.

**Exemplo:**

```
✅ return { id: user.id, name: user.name, email: user.email }
❌ return user
```

## ARCH-09 — Regra de negócio no caso de uso, borda só delega

**Regra:** as regras de negócio ficam no caso de uso. A borda (controller) só recebe a requisição e chama o caso de uso.

**Por quê:** a regra fica num único lugar e vale para qualquer borda.

**Exemplo:**

```
// borda
create(body)
  return createUserUseCase.execute(body)

// caso de uso
execute(data)
  if usersRepository.findByEmail(data.email) exists
    throw EmailAlreadyInUseError(data.email)
  ...
```

## ARCH-10 — Operações sensíveis em casos de uso separados

**Regra:** operações sensíveis ficam em casos de uso próprios, fora das operações genéricas.

**Por quê:** cada uma tem regras e permissões diferentes; separar evita que uma atualização comum altere dados sensíveis.

**Exemplo:**

```
UpdateUserUseCase           // não aceita senha
ChangeUserPasswordUseCase   // gera o hash da nova senha via HashGateway
```

## ARCH-11 — Ligação no composition root

**Regra:** cada contrato é ligado à sua implementação num composition root por módulo. Cada pacote de infra expõe só o contrato que implementa, e o módulo apenas importa esses pacotes.

**Por quê:** trocar uma implementação muda um único ponto, e o resto do sistema só conhece o contrato.

**Exemplo:**

```
// infra/database/<tecnologia>-users-repository.module
provide UsersRepository using <Tecnologia>UsersRepository
export UsersRepository

// infra/gateways/hash-gateway.module (em shared)
provide HashGateway using <Tecnologia>HashGateway
export HashGateway

// users.module
import <Tecnologia>UsersRepositoryModule, HashGatewayModule
register CreateUserUseCase, UpdateUserUseCase, ...
```
