# Estrutura de pastas

## FOLD-01 — Árvore padrão

**Regra:** o código segue esta árvore:

```
src/
├── shared/
│   ├── application/
│   │   ├── errors/          # erro base da aplicação
│   │   └── gateways/        # contratos de serviços externos
│   └── infra/
│       └── gateways/        # implementações dos gateways + pacote que as liga
└── <modulo>/
    ├── domain/              # entidades
    ├── application/
    │   ├── errors/          # erros do módulo
    │   ├── repositories/    # contratos de persistência
    │   └── use-cases/       # um arquivo por caso de uso
    ├── infra/
    │   ├── database/        # implementação do repository + pacote que a liga
    │   └── http/            # controller
    │       └── dto/         # formatos de entrada da borda
    └── <modulo>.module      # composition root do módulo
```

**Por quê:** todo módulo tem a mesma forma, então qualquer arquivo é encontrado pelo seu papel.

## FOLD-02 — `shared` só para o que é comum

**Regra:** `shared/` guarda só o que é usado por todos os módulos: o erro base e os contratos (e implementações) de serviços externos. O que pertence a um módulo fica dentro dele.

**Por quê:** `shared` não vira depósito, e cada módulo concentra o que é seu.

**Exemplo:**

```
✅ shared/application/errors/app.error
✅ users/application/errors/user-not-found.error
❌ shared/application/errors/user-not-found.error
```

## FOLD-03 — Pastas da infra pelo papel, não pela tecnologia

**Regra:** as pastas dentro de `infra/` têm o nome do papel (`database`, `http`, `gateways`), nunca da tecnologia usada.

**Por quê:** trocar a tecnologia não muda a estrutura; a tecnologia aparece só no nome do arquivo da implementação.

**Exemplo:**

```
✅ infra/database/<tecnologia>-users.repository
❌ infra/<tecnologia>/users.repository
```

## FOLD-04 — DTOs junto da borda

**Regra:** os DTOs ficam dentro da pasta da borda que os usa (`infra/http/dto/`).

**Por quê:** o DTO descreve o formato de um protocolo; ele pertence à borda, não à aplicação.

**Exemplo:**

```
users/infra/http/dto/create-user.dto
users/infra/http/dto/update-user.dto
users/infra/http/dto/change-user-password.dto
```
