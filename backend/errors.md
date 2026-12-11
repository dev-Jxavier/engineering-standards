# Erros

## ERR-01 — Erro base da aplicação

**Regra:** existe um único erro base abstrato em `shared/application/errors`. Ele recebe a mensagem e define o nome do erro a partir do nome do tipo concreto.

**Por quê:** todos os erros de negócio podem ser identificados pelo mesmo tipo, e o nome no log já diz qual erro aconteceu.

**Exemplo:**

```
abstract class AppError extends Error
  constructor(message)
    super(message)
    this.name = <nome do tipo concreto>
```

## ERR-02 — Erros de negócio no módulo dono

**Regra:** cada erro de negócio estende o erro base e fica em `<modulo>/application/errors/`.

**Por quê:** o erro pertence à regra que o lança; só o erro base é compartilhado.

**Exemplo:**

```
// users/application/errors/user-not-found.error
class UserNotFoundError extends AppError
```

## ERR-03 — Casos de uso lançam erros de negócio, não de protocolo

**Regra:** o caso de uso lança erros de negócio. Ele nunca lança erros de protocolo (ex.: um erro com status HTTP).

**Por quê:** a aplicação não conhece a borda; converter o erro em resposta é papel da camada de fora.

**Exemplo:**

```
✅ throw UserNotFoundError()
❌ throw HttpNotFound("User not found")
```

## ERR-04 — Mensagem montada no próprio erro

**Regra:** a mensagem é definida dentro do erro. Quando precisar de contexto, o erro o recebe no construtor.

**Por quê:** quem lança o erro não repete texto, e a mesma situação gera sempre a mesma mensagem.

**Exemplo:**

```
class EmailAlreadyInUseError extends AppError
  constructor(email)
    super("The email " + email + " is already in use.")

class UserNotFoundError extends AppError
  constructor()
    super("User not found")
```

## ERR-05 — Recurso inexistente lança `<Entidade>NotFoundError`

**Regra:** todo caso de uso que busca um recurso por id lança `<Entidade>NotFoundError` quando ele não existe, inclusive o `FindOne`. O caso de uso não devolve vazio nem nulo.

**Por quê:** a ausência é tratada sempre do mesmo jeito, e a borda não precisa decidir o que fazer com um nulo.

**Exemplo:**

```
execute(id)
  user = usersRepository.findById(id)
  if user is null
    throw UserNotFoundError()
  ...
```

## ERR-06 — Duplicidade verificada antes de criar

**Regra:** quando um dado precisa ser único, o caso de uso verifica antes de criar e lança um erro específico.

**Por quê:** a regra de unicidade é de negócio e precisa de uma mensagem clara, não de um erro genérico do banco.

**Exemplo:**

```
execute(data)
  if usersRepository.findByEmail(data.email) exists
    throw EmailAlreadyInUseError(data.email)
  ...
```
