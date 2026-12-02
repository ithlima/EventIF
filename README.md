# EventIF — Sistema de Gestão de Eventos Acadêmicos

Aplicação web **server-side** (Spring Boot 3 + Thymeleaf + Spring Security 6 + MySQL 8.4) construída para a disciplina **Tópicos em Java para a Web** (IFCE – Campus Maracanaú, Prof. Corneli Gomes Furtado Júnior) com foco na divulgação de eventos acadêmicos (semanas de curso, congressos e jornadas), controle transacional de vagas, lista de espera automática, registro de presença e emissão de certificados imprimíveis e em PDF.

---

## Integrante(s)

Trabalho desenvolvido na modalidade **individual**:

- **Nome:** `João Íthalo de Almeida Lima`
- **Matrícula:** `20241045050596`
- **Repositório GitHub:** https://github.com/ithlima/EventIF

## Vídeo Explicativo

- **Link do vídeo:** [Video explicativo](https://drive.google.com/file/d/1psuc30cUmLu6Jphdbf1kBBOXHdq0u-2o/view?usp=sharing)

---

## Início Rápido com Docker (Recomendado — 1 Comando)

> **Não é preciso instalar Java, Maven nem MySQL localmente**, nem criar arquivo `.env`. Todos os valores padrão de demonstração já estão prontos no [docker-compose.yml](docker-compose.yml) e no [application.properties](src/main/resources/application.properties).

### Passo 1: Pré-requisitos
- **Git** (para clonar o repositório)
- **Docker Desktop** aberto e em execução (Windows / macOS) **ou** **Docker Engine + Compose v2** ativo (Linux).
  - Confira no terminal se o Docker responde sem erros:
    ```bash
    docker --version
    docker compose version
    ```

### Passo 2: Clonar o repositório e subir a aplicação
Execute os comandos abaixo no terminal (PowerShell, CMD ou Bash):

```bash
git clone https://github.com/ithlima/EventIF.git
cd EventIF
docker compose up --build
```

*(Caso prefira rodar em segundo plano liberando o terminal, use `docker compose up --build -d` e acompanhe os logs com `docker compose logs -f app`).*

### Passo 3: O que acontece automaticamente
1. O Docker baixa/inicia o banco **MySQL 8.4** (`eventif-db-1`) com volume persistente (`eventif_mysql_data`) na porta **`3307`** do host (evitando conflito caso já exista um MySQL local na `3306`).
2. O Compose aguarda o `healthcheck` (`mysqladmin ping`) ficar `healthy`.
3. O Dockerfile compila o projeto com **JDK 21** e sobe a aplicação **Spring Boot** (`eventif-app-1`) na porta **`8080`**.
4. O inicializador Java (`DataInitializer`) popula automaticamente (de forma idempotente, sem duplicar ao reiniciar) os perfis, 2 categorias, 4 usuários de teste, 3 eventos, 6 atividades e 3 inscrições iniciais.

### Passo 4: Acessar no navegador
Quando aparecer nos logs a linha **`Started EventifApplication in ... seconds`**, abra no navegador:

- **Sistema Web:** **http://localhost:8080**

### Comandos úteis do Docker no dia a dia
- **Ver status dos contêineres:**
  ```bash
  docker compose ps
  ```
- **Parar mantendo os dados salvos no MySQL:**
  ```bash
  docker compose down
  ```
- **Zerar completamente o banco de dados e restaurar os dados originais de fábrica:**
  ```bash
  docker compose down -v
  docker compose up -d
  ```

---

## Usuários de Teste e Roteiro Rápido de Avaliação (`RS07` / `RT04`)

Todas as senhas são armazenadas com `BCryptPasswordEncoder` e os perfis funcionais são exclusivos por conta, conforme a Matriz de Acesso oficial:

| Perfil | E-mail | Senha | Dados pré-carregados no banco limpo |
|---|---|---|---|
| **Administrador** (`ROLE_ADMIN`) | `admin@eventif.edu.br` | `AdminDemo@123` | Acessa gestão de categorias (`/admin/categorias`) e gestão de organizadores (`/admin/usuarios`). |
| **Organizador 1** (`ROLE_ORGANIZADOR`) | `organizador@eventif.edu.br` | `OrgDemo@123` | Dono do evento `1` (`PUBLICADO`: *Semana Acadêmica de Computação e Inovação*) e do evento `3` (`ENCERRADO`: *Jornada de Engenharia de Software do IFCE*). |
| **Organizador 2** (`ROLE_ORGANIZADOR`) | `organizador2@eventif.edu.br` | `Org2Demo@123` | Dono do evento `2` (`PUBLICADO`: *Simpósio de Pesquisa Aplicada e Extensão Tecnológica*). |
| **Participante** (`ROLE_PARTICIPANTE`) | `participante@eventif.edu.br` | `PartDemo@123` | Inscrito na atividade `1` (evento `1` em aberto) e em 2 atividades do evento encerrado `3` (`4h` com presença confirmada + `3h` ausente). |

> Novas contas criadas em **http://localhost:8080/cadastro** recebem automaticamente `ROLE_PARTICIPANTE`.

### Roteiro prático para testar todos os fluxos e seguranças (`http://localhost:8080`)
1. **Visitante (sem login):** visualize os 2 eventos publicados na página inicial, filtre por categoria (`Computação e Tecnologia` / `Pesquisa e Extensão`) e abra os detalhes de um evento (`/eventos/1`).
2. **Participante (`participante@eventif.edu.br`):**
   - Entre em `/eventos/1` e inscreva-se na atividade *Minicurso Prático de APIs e Segurança Web*.
   - Em **Minhas inscrições** (`/inscricoes`), cancele uma inscrição futura, veja a diferença entre `Presença confirmada` (`4h`) e `Ausente` (`3h`) no evento encerrado `3`, e clique em **Emitir certificado** (`/certificados/eventos/3`) ou **Baixar PDF** (`/certificados/eventos/3/pdf`) — apenas a atividade com presença (`4h`) é contabilizada.
   - **Teste de bloqueio por perfil (`HTTP 403`):** tente abrir `/organizador/eventos` ou `/admin/usuarios` logado como participante para verificar a tela **403 Acesso negado**.
3. **Organizador 1 (`organizador@eventif.edu.br`):**
   - Em **Meus eventos** (`/organizador/eventos`), crie um novo evento (nasce em `Rascunho`), adicione uma atividade (aceita horas inteiras ou decimais, ex.: `1,5`), publique o evento e acesse **Inscritos / Presença** para fazer a chamada.
4. **Organizador 2 — Teste de proteção contra IDOR (`organizador2@eventif.edu.br`):**
   - Em **Meus eventos**, vê apenas o evento `2`.
   - **Teste obrigatório de segurança (`RS05`):** troque o ID na barra de endereço para **`http://localhost:8080/organizador/eventos/1/editar`** (ou `/organizador/eventos/1/atividades`). O servidor bloqueia a tentativa de alterar evento de outro organizador retornando **HTTP 403**.
5. **Administrador (`admin@eventif.edu.br`):**
   - Gerencie categorias em `/admin/categorias` e conceda/remova o perfil de organizador em `/admin/usuarios` (contas administrativas permanecem protegidas).

---

## Solução Rápida de Problemas Comuns (Troubleshooting)

1. **Erro `Bind for 0.0.0.0:8080 failed: port is already allocated` (porta 8080 ocupada):**
   - Suba a aplicação diretamente em outra porta (ex.: `8081`) e acesse `http://localhost:8081`:
   - **Linux / macOS:**
     ```bash
     SERVER_PORT=8081 docker compose up --build
     ```
   - **Windows PowerShell:**
     ```powershell
     $env:SERVER_PORT="8081"; docker compose up --build
     ```
   - **Windows CMD:**
     ```cmd
     set SERVER_PORT=8081 && docker compose up --build
     ```

2. **Porta `3307` do MySQL ocupada no host:**
   - O Compose já usa `3307` no host por padrão para **não conflitar** com um MySQL local instalado na `3306`. Se a `3307` também estiver em uso, altere `MYSQL_HOST_PORT` (ex.: `MYSQL_HOST_PORT=3308 docker compose up --build`).

3. **Erro `Cannot connect to the Docker daemon` ou `open //./pipe/dockerDesktopLinuxEngine`:**
   - No Windows/macOS, abra o aplicativo **Docker Desktop** e aguarde o ícone indicar *"Engine running"* antes de rodar `docker compose up --build`.
   - No Linux, inicie o daemon com `sudo systemctl start docker`.

4. **Erro `Permission denied` ao rodar `./mvnw` (Linux/macOS):**
   - Conceda permissão de execução ao script wrapper uma única vez:
     ```bash
     chmod +x mvnw
     ```

5. **Erro de versão do Java ao rodar manualmente fora do Docker:**
   - O projeto exige **JDK 21**. Se tiver outro JDK padrão no sistema, aponte `JAVA_HOME` antes de chamar o Maven Wrapper:
   - **Linux / macOS:** `export JAVA_HOME=/caminho/do/jdk-21`
   - **Windows PowerShell:** `$env:JAVA_HOME = "C:\caminho\do\jdk-21"`

---

## Execução Manual (Alternativa sem Docker)

### Pré-requisitos (sem Docker)
- **Java JDK 21** (`java -version` deve indicar `21.x`)
- **MySQL Server 8.4** (ou `8.0+`) rodando localmente na porta `3306`
- **Maven:** **não** precisa estar instalado globalmente — utilize o Maven Wrapper (`./mvnw` ou `.\mvnw.cmd`) incluso na raiz.

### Passo 1: Criar banco e usuário no MySQL local
Conecte-se ao seu MySQL local (`localhost:3306`) e execute:

```sql
CREATE DATABASE IF NOT EXISTS eventif
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

CREATE USER IF NOT EXISTS 'eventif_user'@'localhost' IDENTIFIED BY 'eventif_dev_pass';
GRANT ALL PRIVILEGES ON eventif.* TO 'eventif_user'@'localhost';
FLUSH PRIVILEGES;
```

### Passo 2: Configurar variáveis de ambiente e subir o servidor

- **Linux / macOS (Bash/Zsh):**
  ```bash
  export SPRING_DATASOURCE_URL="jdbc:mysql://localhost:3306/eventif?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=America/Fortaleza&characterEncoding=UTF-8"
  export SPRING_DATASOURCE_USERNAME="eventif_user"
  export SPRING_DATASOURCE_PASSWORD="eventif_dev_pass"
  ./mvnw spring-boot:run
  ```

- **Windows PowerShell:**
  ```powershell
  $env:SPRING_DATASOURCE_URL = "jdbc:mysql://localhost:3306/eventif?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=America/Fortaleza&characterEncoding=UTF-8"
  $env:SPRING_DATASOURCE_USERNAME = "eventif_user"
  $env:SPRING_DATASOURCE_PASSWORD = "eventif_dev_pass"
  .\mvnw.cmd spring-boot:run
  ```

- **Ou gerando e executando o JAR diretamente:**
  ```bash
  ./mvnw clean package -DskipTests
  java -jar target/eventif-0.0.1-SNAPSHOT.jar
  ```

Após a mensagem `Started EventifApplication`, acesse **`http://localhost:8080`**.

---

## Como Executar os Testes Automatizados e Inspecionar o Banco

### Suíte de testes (`48` testes JUnit)
A suíte automatizada usa **H2 em memória** no perfil `test` (`MODE=MySQL`), portanto **funciona mesmo sem Docker ou MySQL rodando**:

- **Linux / macOS:**
  ```bash
  ./mvnw clean test
  ```
- **Windows PowerShell:**
  ```powershell
  .\mvnw.cmd clean test
  ```

### Inspecionar o banco MySQL rodando no Docker
Para abrir no DBeaver, MySQL Workbench ou IntelliJ Database usando a stack Docker ativa:
- **Host:** `localhost`
- **Porta:** `3307`
- **Database:** `eventif`
- **Usuário:** `eventif_user`
- **Senha:** `eventif_dev_pass`

Ou consultar direto pelo terminal dentro do contêiner:
```bash
docker exec -it eventif-db-1 mysql -u eventif_user -peventif_dev_pass -D eventif -e "SHOW TABLES; SELECT id, nome, email FROM usuarios;"
```

---

## Variáveis de Ambiente Suportadas

Caso queira personalizar alguma configuração via ambiente ou criando um `.env` a partir do [.env.example](.env.example):

| Variável | Finalidade | Valor padrão (fictício) |
|---|---|---|
| `SERVER_PORT` | Porta HTTP exposta pela aplicação | `8080` |
| `MYSQL_HOST_PORT` | Porta externa do MySQL no Docker Compose | `3307` |
| `MYSQL_DATABASE` | Nome do schema no MySQL | `eventif` |
| `MYSQL_USER` | Usuário da aplicação no MySQL | `eventif_user` |
| `MYSQL_PASSWORD` | Senha do usuário da aplicação no MySQL | `eventif_dev_pass` |
| `MYSQL_ROOT_PASSWORD` | Senha root do contêiner MySQL (`db`) | `eventif_root_dev_pass` |
| `SPRING_DATASOURCE_URL` | URL JDBC do MySQL (no Compose aponta para `db:3306`) | `jdbc:mysql://localhost:3306/eventif?...` |
| `SPRING_DATASOURCE_USERNAME` | Usuário JDBC usado pelo Spring | `eventif_user` |
| `SPRING_DATASOURCE_PASSWORD` | Senha JDBC usada pelo Spring | `eventif_dev_pass` |
| `SPRING_JPA_DDL_AUTO` | Estratégia de schema Hibernate (`update`, `validate`, etc.) | `update` |
| `EVENTIF_ADMIN_NOME` | Nome da conta inicial `ROLE_ADMIN` | `Administrador EventIF` |
| `EVENTIF_ADMIN_EMAIL` | E-mail da conta inicial `ROLE_ADMIN` | `admin@eventif.edu.br` |
| `EVENTIF_ADMIN_SENHA` | Senha da conta inicial `ROLE_ADMIN` | `AdminDemo@123` |
| `EVENTIF_SEED_DEMO_ENABLED` | Ativa (`true`) ou desativa (`false`) os dados de demonstração | `true` |
| `EVENTIF_DEMO_ORG_NOME` / `_EMAIL` / `_SENHA` | Credenciais do Organizador 1 de demonstração | `organizador@eventif.edu.br` / `OrgDemo@123` |
| `EVENTIF_DEMO_ORG2_NOME` / `_EMAIL` / `_SENHA` | Credenciais do Organizador 2 de demonstração | `organizador2@eventif.edu.br` / `Org2Demo@123` |
| `EVENTIF_DEMO_PART_NOME` / `_EMAIL` / `_SENHA` | Credenciais do Participante de demonstração | `participante@eventif.edu.br` / `PartDemo@123` |

---

## Tecnologias, Arquitetura e Pacotes

- **Stack:** Java 21, Spring Boot 3.4.5, Spring MVC, Thymeleaf (Bootstrap 5 + CSS próprio com `@media print`), Spring Data JPA / Hibernate, Spring Security 6, Jakarta Bean Validation e OpenPDF (`1.3.43`).
- **Arquitetura:** separação estrita **`controller → service → repository`**, com regras de negócio (`RN01`–`RN07`) e verificação de propriedade/IDOR (`RS05`–`RS06`) exclusivamente na camada `service`.

```text
src/main/java/br/edu/ifce/eventif/
├── EventifApplication.java   # Ponto de entrada Spring Boot
├── config/                   # SecurityConfig, TimeConfig (Clock injetável), WebConfig, DataInitializer
├── controller/               # HomeController, AuthController, ParticipanteController,
│                             # OrganizadorEventoController, OrganizadorAtividadeController,
│                             # AdminCategoriaController, AdminUsuarioController
├── dto/                      # Form DTOs (Bean Validation) e View DTOs (inclui MinhaListaEsperaView)
├── entity/                   # Entidades JPA: Usuario, Perfil, Categoria, Evento, Atividade,
│                             # Inscricao e ListaEspera (EX01; Certificado sem entidade JPA)
├── enums/                    # StatusEvento (RASCUNHO, PUBLICADO, ENCERRADO) e TipoAtividade
├── exception/                # RegraNegocioException, AcessoNegadoPropriedadeException,
│                             # RecursoNaoEncontradoException e GlobalExceptionHandler (400/403/404/409)
├── repository/               # Repositórios Spring Data JPA (inclui paginação, PESSIMISTIC_WRITE e ListaEsperaRepository)
├── security/                 # CustomUserDetails, CustomUserDetailsService, SecurityService, PerfilConstants
└── service/                  # UsuarioService, CategoriaService, EventoService, AtividadeService,
                              # InscricaoService (EX01/EX02), CertificadoService, CertificadoPdfService (EX03)
```

- **Templates e estáticos (`src/main/resources/`):** `templates/fragments/layout.html`, `publico/`, `auth/`, `participante/`, `organizador/`, `admin/`, `error/` (`403`, `404`, `500`, `regra-negocio`), `static/css/eventif.css` e `static/images/`.
- **Testes automatizados (`src/test/java/br/edu/ifce/eventif/`):** `48` testes em `14` classes cobrindo mapeamento JPA, compatibilidade de schema MySQL, consultas Spring Data, segurança e matriz de acesso, regras de negócio `RN01`–`RN07`, proteção contra IDOR (`403`), regressão HTTP com `Clock` controlável, concorrência real com lock pessimista, inspeção arquitetural e todas as funcionalidades extras (`EX01`–`EX04`).

---

## Funcionalidades Extras e Limitações Conhecidas

### Funcionalidades extras implementadas (`EX01`–`EX04`)
- **`EX01` — Lista de espera com promoção automática FIFO:** quando uma atividade atinge `0` vagas restantes em evento `PUBLICADO`, participantes podem entrar na fila (`POST /inscricoes/atividades/{id}/espera`) e acompanhar a posição em *Minhas inscrições*. Ao cancelar uma inscrição antes do início da atividade, o próximo candidato elegível (por ordem de chegada e sem conflito de horário) é promovido automaticamente sob lock pessimista.
- **`EX02` — Bloqueio de horários sobrepostos:** impede inscrição (ou entrada/promoção na lista de espera) em atividades cujo intervalo `[inicio, fim]` se sobreponha ao de outra atividade em que o participante já esteja inscrito (permitindo horários adjacentes, como `08:00–10:00` e `10:00–12:00`).
- **`EX03` — Certificado em PDF:** download dinâmico em PDF A4 paisagem gerado com OpenPDF (`GET /certificados/eventos/{eventoId}/pdf`) aplicando as mesmas regras de evento `ENCERRADO` e presença confirmada (`RN07`).
- **`EX04` — Testes automatizados JUnit:** suíte completa com `48` testes em `14` classes (`FuncionalidadesExtrasTest` e suítes de núcleo/segurança/concorrência).

### Limitações conhecidas
- Não realiza envio real de e-mails (confirmações e avisos são exibidos diretamente na interface via flash alerts).
- Certificados são gerados dinamicamente sob demanda a partir das inscrições com presença confirmada em eventos `ENCERRADO`, sem tabela própria no banco.
- Eventos marcados como `ENCERRADO` tornam-se imutáveis para edição/exclusão estrutural, preservando a integridade dos certificados emitidos.
