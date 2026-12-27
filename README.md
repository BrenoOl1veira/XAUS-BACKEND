# XAUS API

API REST de vendas feita em um projeto da faculdade: clientes, produtos, estoque, pedidos e um painel de relatórios, com acesso por perfil.

**Tecnologias:** Java 17, Spring Boot 2.7, Spring Security com JWT, JPA e PostgreSQL.

## Recursos

| Rota | O que oferece |
|---|---|
| `/auth` | Login, cadastro de usuários e validação de token |
| `/clients` | Cadastro de clientes e busca por CPF |
| `/products` | Produtos e reposição de estoque |
| `/orders` | Pedidos por usuário ou cliente e confirmação de pagamento |
| `/payments` | Formas de pagamento |
| `/reports/dashboard` | Resumo para o painel |

Perfis: `ADMIN`, `SALES` e `PACKAGER`. Alterar produtos exige `ADMIN`; criar pedidos e clientes exige `SALES`.

## Como executar

Requer Java 17 e um PostgreSQL com o banco `xaus` criado. As tabelas são geradas na primeira execução.

| Variável | Padrão |
|---|---|
| `DB_URL` | `jdbc:postgresql://localhost:5432/xaus` |
| `DB_USERNAME` | `postgres` |
| `DB_PASSWORD` | obrigatória |
| `JWT_SECRET` | obrigatória |

```bash
DB_PASSWORD=sua-senha JWT_SECRET=um-texto-longo-e-aleatorio ./mvnw spring-boot:run
```

## Limite conhecido

O cadastro de usuários exige um `ADMIN`, e o projeto não cria o primeiro. Ele precisa ser inserido direto no banco.
