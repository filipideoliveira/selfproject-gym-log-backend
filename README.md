# Gym Log

API para registrar treinos de academia, feita em Java com Spring Boot. Cada pessoa cria a conta, monta as rotinas e anota a carga e as repetições de cada exercício.

É um projeto pessoal, feito para praticar backend fora das atividades da faculdade.

## O que o projeto mostra

- **Autenticação com JWT:** sem sessão no servidor e com as senhas guardadas em hash (BCrypt).
- **Cada usuário só acessa o que é seu:** a API confere se a rotina pertence a quem está logado antes de ler ou alterar um exercício.
- **Camadas separadas:** controller, service, repository e DTOs.
- **Validação e erros padronizados:** as entradas são validadas e os erros saem sempre no mesmo formato.
- **Segredos fora do código:** banco e chave do JWT vêm de variáveis de ambiente.

## Endpoints

| Método | Rota | O que faz |
| --- | --- | --- |
| POST | `/auth/register` | Cria a conta |
| POST | `/auth/login` | Faz login e devolve o token |
| GET | `/users/me` | Mostra o usuário logado |
| POST | `/routines` | Cria uma rotina |
| GET | `/routines` | Lista as rotinas do usuário |
| POST | `/routines/{routineId}/exercises` | Adiciona um exercício |
| GET | `/routines/{routineId}/exercises` | Lista os exercícios da rotina |
| PUT | `/routines/{routineId}/exercises/{exerciseId}` | Atualiza carga e repetições |

Fora `/auth`, todas as rotas pedem o cabeçalho `Authorization: Bearer <token>`.

## Tecnologias

Java, Spring Boot, Spring Security, JPA/Hibernate, JWT e Oracle Database.

## Como rodar

Precisa de um banco Oracle e destas variáveis de ambiente:

| Variável | Conteúdo |
| --- | --- |
| `DB_URL` | URL JDBC do banco |
| `DB_USER` | Usuário do banco |
| `DB_PASSWORD` | Senha do banco |
| `JWT_SECRET` | Chave do JWT, com pelo menos 32 caracteres |

Depois, rodar `./mvnw spring-boot:run`.

A pasta `frontend` tem uma interface simples em React, só para ver a API funcionando. O foco do projeto é o backend.
