# API de publicações com Spring Boot e MongoDB

![Java 25](https://img.shields.io/badge/Java-25-E76F00?logo=openjdk) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0.0-6DB33F?logo=springboot) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)

Workshop de persistência NoSQL para usuários e publicações. Explora modelagem documental, DTOs de autores e comentários, consultas e separação entre recursos HTTP, serviços e repositórios.

## Executar localmente

Requisitos: JDK 25, MongoDB local e Maven Wrapper. Configure uma instância **descartável**, exclusiva do exercício. A classe de inicialização deve ser revisada antes de conectar a um banco com dados reais.

```bash
./mvnw spring-boot:run
```

A conexão é configurada em `src/main/resources/application.properties`; ajuste a URI local conforme necessário, sem versionar credenciais. No Windows, use `mvnw.cmd`.

## API

| Método | Rota | Operação |
| --- | --- | --- |
| GET | /users | Listar usuários |
| POST | /users | Criar usuário |
| GET, PUT, DELETE | /users/{id} | Consultar, atualizar, excluir |
| GET | /users/{id}/posts | Publicações de um usuário |
| GET | /posts/{id} | Consultar publicação |
| GET | /posts/titlesearch?text=java | Busca por título |
| GET | /posts/fullsearch?text=java | Busca textual, com filtros opcionais de data |

```bash
curl http://localhost:8080/users
```

[Código-fonte](src/main/java/com/raphalsalles/workshopmongo) · [Configuração](src/main/resources)

Projeto educacional, sem garantia de segurança ou disponibilidade de produção. A execução não foi revalidada nesta revisão.

**Autor:** [Raphael Feijó Salles](https://github.com/RaphaelFeijoSalles).
