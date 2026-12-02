# framefrog-video-service

Serviço central do FrameFrog. Gerencia o ciclo de vida dos vídeos: inicia o upload multipart
no S3, confirma o recebimento, publica os eventos de processamento, mantém o status, avisa a
SPA em tempo real e libera o download do zip apenas para o dono.

> **Status:** esqueleto Spring Boot criado. Código será gerado na Construction (AI-DLC).
> Endpoints e eventos abaixo são *proposta*; o contrato final sai no OpenAPI da Inception.
> Documentação geral: [framefrog-docs](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-docs).

## Responsabilidades

- Iniciar uploads multipart e gerar URLs pré-assinadas por parte (o binário nunca passa pela API).
- Confirmar o upload a partir do evento do S3 e mudar o vídeo para `RECEIVED`.
- Publicar eventos de forma confiável com **outbox transacional**.
- Consumir os eventos do processor e atualizar o status (`PROCESSING`, `COMPLETED`, `FAILED`).
- Enviar mudanças de status à SPA pelo **API Gateway WebSocket** (`@connections`).
- Listar os vídeos do usuário autenticado (cache no Valkey) e gerar a URL de download do zip.
- Aplicar o teto técnico de 50 GB por arquivo e as cotas por usuário.
- Área **admin**: metadados de todos os vídeos, reprocessar itens da DLQ, ver cotas, com auditoria.

## Arquitetura

```mermaid
flowchart LR
  subgraph adapters_in [adapter.in]
    WEB[web<br/>REST controllers]
    MSGIN[messaging<br/>consumidores SQS]
  end
  subgraph app [application]
    PIN[port.in<br/>casos de uso]
    UC[usecase<br/>1 classe por caso de uso]
    POUT[port.out]
  end
  DOM[domain<br/>Video, VideoStatus, regras]
  subgraph adapters_out [adapter.out]
    PERS[persistence<br/>JPA + Flyway]
    CACHE[cache<br/>Valkey]
    STO[storage<br/>S3 multipart e presign]
    PUB[messaging<br/>outbox → SNS]
    WS[websocket<br/>@connections]
  end
  WEB --> PIN
  MSGIN --> PIN
  PIN --> UC --> DOM
  UC --> POUT
  POUT -.implementado por.-> PERS & CACHE & STO & PUB & WS
```

### Estrutura de pacotes (hexagonal, obrigatória)

```text
com.fiap.soat.framefrog.video
├── domain/              # Video, VideoStatus, UploadSession, Quota, eventos de domínio, exceções (Java puro)
├── application/
│   ├── port/in/         # RequestUploadUseCase, ConfirmUploadUseCase, ListVideosUseCase, ...
│   ├── port/out/        # VideoRepositoryPort, StoragePort, EventPublisherPort, StatusNotifierPort, CachePort
│   └── usecase/         # Implementações, uma por caso de uso
├── adapter/
│   ├── in/web/          # Controllers, DTOs, tratamento de erros (RFC 9457 Problem Details)
│   ├── in/messaging/    # Consumidores: upload concluído (S3), eventos do processor
│   ├── out/persistence/ # Entidades JPA, Spring Data, mapeadores
│   ├── out/cache/       # Valkey
│   ├── out/storage/     # AWS SDK S3
│   ├── out/messaging/   # Tabela outbox + relay para SNS
│   └── out/websocket/   # API Gateway Management API
└── config/              # Wiring do Spring, Spring Security (resource server)
```

Regras verificadas por **ArchUnit**: `domain` e `application` não dependem de Spring, JPA,
AWS SDK nem de adapters.

## Interfaces (proposta)

### REST (via API Gateway REST + Lambda authorizer)

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/videos` | Inicia upload (nome, tamanho, tipo) → ID do vídeo e `uploadId` |
| `POST` | `/videos/{id}/parts` | URLs pré-assinadas para um lote de partes |
| `POST` | `/videos/{id}/complete` | Conclui o multipart |
| `DELETE` | `/videos/{id}/upload` | Aborta um upload em andamento |
| `GET` | `/videos` | Lista paginada dos vídeos do usuário |
| `GET` | `/videos/{id}` | Detalhe e histórico de status |
| `GET` | `/videos/{id}/download` | URL pré-assinada do zip (só dono e só `COMPLETED`) |
| `GET` | `/admin/videos` | Admin: metadados de todos os vídeos |
| `POST` | `/admin/videos/{id}/reprocess` | Admin: reprocessa vídeo com falha |

### WebSocket (`wss://ws.framefrog.com.br`)

Rotas `$connect` / `$disconnect` integradas a este serviço; conexões registradas no Valkey por
usuário. Mensagem enviada a cada mudança de status.

### Eventos

| Direção | Evento | Canal |
|---|---|---|
| Consome | Upload concluído (S3 `ObjectCreated`) | EventBridge → SQS |
| Publica | `VideoReceived` | Outbox → SNS |
| Consome | `VideoProcessingStarted`, `VideoProcessingCompleted`, `VideoProcessingFailed` | SNS → SQS `video-status` (+ DLQ) |

## Dados

- **RDS PostgreSQL** (instância dedicada): vídeos, histórico de status, cotas, outbox, auditoria admin.
  Migrations versionadas com **Flyway** (`src/main/resources/db/migration`).
- **ElastiCache Serverless (Valkey)**: cache da listagem e registro de conexões WebSocket.
- **S3** (KMS): o vídeo original é apagado após o processamento; o zip expira em 7 dias.

## Segurança

- Valida o JWT do Keycloak também no serviço (defesa em profundidade) e filtra **todas** as
  consultas pelo dono (`sub` do token); papel `admin` para as rotas `/admin`.
- URLs pré-assinadas de curta duração, escopo de um único objeto.
- Credenciais via Secrets Manager + External Secrets; acesso AWS por IRSA/Pod Identity com
  privilégio mínimo; pod sem root.
- Logs estruturados sem dados pessoais (e-mail mascarado), com correlation id.

## Stack

Java 21, Spring Boot 4 (Web, Data JPA, Flyway, Security, Actuator), Gradle, PostgreSQL,
Valkey, AWS SDK v2 (S3, SNS, SQS, API Gateway Management), OpenTelemetry, Micrometer/Prometheus.

## Testes

Cobertura ≥ 80% (JaCoCo, o build falha abaixo disso). Unitários (JUnit 5 + Mockito),
integração (Testcontainers: PostgreSQL, Valkey, LocalStack, Keycloak), BDD (Cucumber),
contrato (Spring Cloud Contract, como produtor da API e dos eventos), ArchUnit e PIT.

## CI/CD

- **PR**: build, testes, cobertura, SonarCloud, CodeQL, Dependency-Check, Gitleaks.
- **Push na `master`**: imagem multi-stage → Trivy → SBOM → Cosign → ECR → sobe a camada
  efêmera se necessário → deploy no EKS → OWASP ZAP.

## Como rodar localmente (Onda 1)

```bash
./gradlew test          # testes
./gradlew bootRun       # requer a plataforma do docker-compose em framefrog-docs
```
