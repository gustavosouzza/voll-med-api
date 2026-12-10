# Voll Med API

API REST para a gestão de uma clínica médica: cadastro de médicos e pacientes, agendamento e cancelamento de consultas, com autenticação via token JWT.

O agendamento segue as regras de negócio da clínica, como horário de funcionamento, antecedência mínima e conflitos de agenda. Cada regra é um validador separado, e novas regras entram sem alterar o código existente.

## Tecnologias

- **Java 17** e **Spring Boot 3.5**
- **Spring Web**: endpoints REST
- **Spring Data JPA** e **MySQL**: persistência
- **Flyway**: versionamento do banco de dados (8 migrações)
- **Spring Security** e **JWT** (java-jwt da Auth0): autenticação stateless
- **Bean Validation**: validação dos dados de entrada
- **Lombok**
- **Maven**

## Funcionalidades

- CRUD de **médicos** e **pacientes**, com listagem paginada e ordenada por nome
- **Exclusão lógica**: registros excluídos ficam inativos, sem ser apagados do banco
- **Agendamento de consultas**, com escolha de um médico específico ou de um médico livre aleatório da especialidade informada
- **Cancelamento de consultas**, com motivo obrigatório
- **Login com JWT**: todas as rotas, exceto `/login`, exigem token
- **Tratamento de erros** padronizado, com respostas claras para 400 e 404

## Regras de negócio do agendamento

| Regra | Descrição |
|---|---|
| Horário de funcionamento | De segunda a sábado, das 07:00 às 19:00 |
| Antecedência mínima | A consulta deve ser marcada com pelo menos 30 minutos de antecedência |
| Paciente ativo | Não é possível agendar para paciente excluído |
| Médico ativo | Não é possível agendar com médico excluído |
| Agenda do médico | O médico não pode ter outra consulta no mesmo horário |
| Agenda do paciente | O paciente só pode ter uma consulta por dia |
| Médico automático | Sem médico informado, a especialidade é obrigatória e o sistema escolhe um médico livre |
| Cancelamento | Só com pelo menos 24 horas de antecedência |

Cada regra é uma classe que implementa `ValidadorAgendamentoDeConsulta` ou `ValidadorCancelamentoDeConsulta`. O Spring injeta todas elas numa lista, e o serviço `AgendaDeConsultas` executa uma a uma. É a aplicação dos princípios **Open/Closed** e **Single Responsibility** do SOLID.

## Estrutura do projeto

```
src/main/java/med/voll
├── controller/            → endpoints REST
├── domain/
│   ├── consulta/          → agendamento, cancelamento e validadores
│   ├── medico/
│   ├── paciente/
│   ├── endereco/
│   └── usuario/           → autenticação
└── infra/
    ├── exception/         → tratamento global de erros
    └── security/          → filtro JWT, geração de token e configurações
src/main/resources/db/migration → migrações do Flyway
```

## Como rodar

### Pré-requisitos
- Java 17 ou superior
- MySQL 8

### 1. Crie o banco

```sql
CREATE DATABASE volmed;
```

### 2. Configure as credenciais

O projeto usa o perfil `dev`. Crie o arquivo `src/main/resources/application-dev.properties` (ele fica fora do Git, pelo `.gitignore`):

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/vollmed_api
spring.datasource.username=root
spring.datasource.password=sua_senha
```

O segredo do JWT vem da variável de ambiente `jwt_secret`. Sem ela, a API usa um valor padrão, que só serve para desenvolvimento.

### 3. Execute

```bash
./mvnw spring-boot:run
```

O Flyway cria as tabelas automaticamente na primeira execução. A API fica em `http://localhost:8080`.

### 4. Crie um usuário para fazer login

A API não tem rota de cadastro de usuário. Insira um direto no banco, com a senha criptografada em BCrypt (este hash corresponde à senha `123456`):

```sql
INSERT INTO usuarios (login, senha)
VALUES ('admin@voll.med', '$2a$10$nVnOz4sgP0iO1Q3qT1mm7OAHAoKpxkkJPsgU88lKxXHluT7G8//tC');
```

## Endpoints

Todas as rotas, exceto `POST /login`, exigem o header:

```
Authorization: Bearer <token>
```

| Método | Rota | Descrição |
|---|---|---|
| POST | `/login` | Autentica e devolve o token JWT |
| POST | `/medicos` | Cadastra um médico |
| GET | `/medicos` | Lista os médicos ativos (paginado: `?page=0&size=10&sort=nome`) |
| GET | `/medicos/{id}` | Detalha um médico |
| PUT | `/medicos` | Atualiza os dados de um médico |
| DELETE | `/medicos/{id}` | Inativa um médico |
| POST | `/pacientes` | Cadastra um paciente |
| GET | `/pacientes` | Lista os pacientes ativos (paginado) |
| GET | `/pacientes/{id}` | Detalha um paciente |
| PUT | `/pacientes` | Atualiza os dados de um paciente |
| DELETE | `/pacientes/{id}` | Inativa um paciente |
| POST | `/consultas` | Agenda uma consulta |
| DELETE | `/consultas` | Cancela uma consulta |

## Exemplos de requisição

**Login**
```json
POST /login
{
  "login": "admin@voll.med",
  "senha": "123456"
}
```

**Cadastro de médico**
```json
POST /medicos
{
  "nome": "Ana Souza",
  "email": "ana.souza@voll.med",
  "telefone": "62999990000",
  "crm": "123456",
  "especialidade": "CARDIOLOGIA",
  "endereco": {
    "logradouro": "Rua 10",
    "bairro": "Setor Oeste",
    "cep": "74000000",
    "cidade": "Goiânia",
    "uf": "GO",
    "numero": "100",
    "complemento": "Sala 2"
  }
}
```

Especialidades aceitas: `ORTOPEDIA`, `CARDIOLOGIA`, `GINECOLOGIA`, `DERMATOLOGIA`.

**Agendamento de consulta**
```json
POST /consultas
{
  "idPaciente": 1,
  "idMedico": 1,
  "data": "2027-03-15T10:00:00"
}
```

Para o sistema escolher o médico, envie `especialidade` no lugar de `idMedico`.

**Cancelamento de consulta**
```json
DELETE /consultas
{
  "idConsulta": 1,
  "motivo": "PACIENTE_DESISTIU"
}
```

Motivos aceitos: `PACIENTE_DESISTIU`, `MEDICO_CANCELOU`, `OUTROS`.

## Próximos passos

- [ ] Documentação interativa com Swagger (springdoc-openapi)
- [ ] Testes unitários dos validadores e testes de integração dos controllers
- [ ] Rota para cadastro de usuários
- [ ] Docker e docker-compose para subir a API e o MySQL

## Autor

**Gustavo Souza**: [LinkedIn](https://www.linkedin.com/in/gustavosouzza) · [GitHub](https://github.com/gustavosouzza)

Projeto desenvolvido durante os cursos de Spring Boot 3 da Alura.
