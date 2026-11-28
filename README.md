# Fast Splash — Full Stack

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow?style=flat-square)
![Java](https://img.shields.io/badge/Java-B07219?style=flat-square&logo=openjdk&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-027DFD?style=flat-square&logo=flutter&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1875BA?style=flat-square&logo=docker&logoColor=white)

Projeto pessoal Full Stack originado de uma atividade acadêmica, voltado à gestão de um lava-rápido. Integra sistema Web, aplicativo mobile, backend Java e banco de dados relacional.

**Status:** em desenvolvimento, com reestruturação progressiva do backend e ampliação da cobertura de testes.

## Funcionalidades

### Aplicativo mobile

- Cadastro e autenticação de clientes.
- Gerenciamento de veículos.
- Consulta de serviços.
- Realização e cancelamento de agendamentos.
- Acompanhamento de serviços, histórico e pagamentos simulados.

### Sistema Web

- Gerenciamento de clientes, veículos, serviços e colaboradores.
- Controle de agendamentos e atendimentos.
- Controle de pagamentos simulados.
- Controle de acesso conforme o perfil do colaborador.

## Tecnologias e arquitetura

| Camada | Tecnologias |
|---|---|
| Mobile | Flutter, Dart |
| Web e backend | Java, JSP, Jakarta Servlets, JDBC, Apache Tomcat |
| Banco de dados | MySQL |
| Infraestrutura e versionamento | Docker, Git, GitHub Actions |
| Reestruturação em andamento | Maven, HikariCP, SLF4J |

```text
Flutter / Navegador
        |
Java / Servlets / JSP
        |
       JDBC
        |
      MySQL
```

A comunicação com o banco ocorre pelo backend. A reestruturação introduz pool de conexões e gerenciamento centralizado de transações, preparando a evolução das camadas de serviço.

## Banco de dados

O schema atual utiliza o banco `fast_splash`, com nove tabelas para clientes, veículos, serviços, agendamentos, atendimentos, colaboradores, pagamentos e relacionamentos.

Os arquivos `database/schema.sql`, `database/seed.sql` e `database/migrations/` concentram a estrutura, os dados fictícios e as migrações. Execute o seed apenas em ambiente de desenvolvimento apropriado.

## Execução local

- Configure MySQL e execute os scripts de estrutura e dados iniciais conforme a branch utilizada.
- Configure o backend Java/Tomcat usando as variáveis de ambiente `FASTSPLASH_DB_URL`, `FASTSPLASH_DB_USER` e `FASTSPLASH_DB_PASSWORD`.
- Não armazene credenciais reais no repositório.
- Configure o endereço da API para o ambiente utilizado antes de executar o aplicativo.

```bash
git clone https://github.com/euKelsey/Projeto-Academico-FullStack.git
cd Projeto-Academico-FullStack
flutter pub get
flutter run --dart-define=API_BASE_URL=<URL_DO_BACKEND>
```

Substitua o marcador pela URL acessível ao dispositivo. A implantação online em Render/Aiven será revisitada posteriormente; não há garantia de disponibilidade do ambiente hospedado nesta fase.

## Branches e evolução

- `main`: versão de referência disponível no repositório.
- [`desenvolvimento/reestruturacao-fullstack`](https://github.com/euKelsey/Projeto-Academico-FullStack/tree/desenvolvimento/reestruturacao-fullstack): modernização ativa, com infraestrutura de testes, pool de conexões HikariCP e gerenciamento de transações.

As melhorias da branch de desenvolvimento ainda não foram incorporadas à main.

## Qualidade e testes

Regressão geral registrada em 27/11/2026 na branch de reestruturação (Bloco A):

| Suite | Testes aprovados |
|---|---:|
| Java unitários e MySQL | 456 |
| API HTTP Java | 197 |
| Playwright Web | 534 |
| Flutter unitários e widgets | 316 |
| Flutter HTTP real | 12 |
| Total | 1.515 |

[Documentação da arquitetura e dos resultados](https://github.com/euKelsey/Projeto-Academico-FullStack/blob/desenvolvimento/reestruturacao-fullstack/docs/arquitetura-backend.md)

## Próximos passos

- Evoluir a camada de serviços e centralizar validações.
- Padronizar DTOs e tratamento de exceções.
- Aprimorar autenticação, autorização e logging.
- Preservar as funcionalidades existentes com testes de regressão.

O projeto utiliza dados fictícios e pagamentos simulados, sem integração financeira real.

---

*Projeto pessoal em evolução, com foco em arquitetura, qualidade de software e integração entre Web e Mobile.*
