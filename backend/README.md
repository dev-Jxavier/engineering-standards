# Backend

Padrões para projetos de backend: arquitetura, estrutura de pastas, nomenclatura, importação e tratamento de erros.

As regras não dependem de linguagem nem de framework. Os exemplos usam pseudocódigo; adapte a sintaxe e a convenção de caixa à linguagem do projeto.

## Conteúdo

- [Arquitetura](./architecture.md) — `ARCH`
- [Estrutura de pastas](./folder-structure.md) — `FOLD`
- [Nomenclatura](./naming.md) — `NAME`
- [Importação](./imports.md) — `IMP`
- [Erros](./errors.md) — `ERR`

Cada regra tem um ID (ex.: `ARCH-05`) para ser citada em code review.

## Glossário

| Termo | Significado |
|---|---|
| **Módulo** | Agrupamento de uma área de negócio (ex.: `users`), com suas três camadas. |
| **Entidade** | Representação de um conceito do negócio, na camada `domain`. |
| **Caso de uso** | Uma operação do sistema (ex.: criar usuário), na camada `application`. |
| **Contrato** | Abstração (interface ou classe abstrata) que a `application` define e a `infra` implementa. |
| **Repository** | Contrato de persistência das entidades de um módulo. |
| **Gateway** | Contrato de acesso a um serviço externo (ex.: hash de senha, envio de e-mail). |
| **Borda** | Ponto de entrada do sistema (ex.: controller HTTP). |
| **DTO** | Formato dos dados que chegam pela borda. |
| **Composition root** | Lugar onde cada contrato é ligado à sua implementação. |
