# Importação

## IMP-01 — Matriz de dependências entre camadas

**Regra:** cada camada só importa o que esta tabela permite.

| De ↓ / Pode importar → | `domain` | `application` | `infra` | `shared/application` | `shared/infra` |
|---|---|---|---|---|---|
| `domain` | ✅ | ❌ | ❌ | ❌ | ❌ |
| `application` | ✅ | ✅ | ❌ | ✅ | ❌ |
| `infra` | ✅ | ✅ | ✅ | ✅ | ❌ |
| composition root (`<modulo>.module`) | ✅ | ✅ | ✅ | ✅ | ✅ |

**Por quê:** é a regra de dependência (`ARCH-01`) aplicada a cada import.

## IMP-02 — Implementações concretas só na infra e no composition root

**Regra:** só a camada `infra` e o composition root importam implementações concretas. Casos de uso importam apenas contratos.

**Exemplo:**

```
// application/use-cases/create-user.use-case
✅ import UsersRepository       from ../repositories/users.repository
❌ import <Tecnologia>UsersRepository from ../../infra/database/...
```

## IMP-03 — `shared` é usado pelo contrato

**Regra:** os módulos usam `shared` importando o contrato ou o erro base. A implementação compartilhada chega pelo composition root, que importa o pacote de `shared/infra`.

**Exemplo:**

```
// users/application/use-cases/create-user.use-case
import HashGateway from shared/application/gateways/hash.gateway

// users/users.module
import HashGatewayModule from shared/infra/gateways/hash-gateway.module
```

## IMP-04 — Caminho relativo dentro do módulo

**Regra:** imports entre arquivos do mesmo módulo usam caminho relativo.

**Exemplo:**

```
// users/application/use-cases/delete-user.use-case
import UsersRepository   from ../repositories/users.repository
import UserNotFoundError from ../errors/user-not-found.error
```
