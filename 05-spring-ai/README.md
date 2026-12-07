# DIO Spring Boot - Projeto Final 05: Spring AI (Budgeting)

API de controle financeiro pessoal construída com Spring Boot e **Spring AI**, capaz de processar comandos de voz para registrar e consultar transações financeiras, mantendo uma arquitetura em camadas bem definida.

## O que o projeto faz

A aplicação permite gerenciar transações financeiras (receitas e despesas por categoria) tanto por endpoints REST tradicionais quanto por comandos de áudio processados por Inteligência Artificial:

- **Cadastro e consulta de transações via REST** (`POST /transactions`, `GET /transactions`, `GET /transactions/{category}`).
- **Listagem de categorias disponíveis** (`GET /transactions/categories`).
- **Assistente financeiro por voz** (`POST /transactions/ai`), que recebe um arquivo de áudio, transcreve a fala do usuário, interpreta a intenção utilizando LLM com *Tool Calling* para executar casos de uso da aplicação e devolve a resposta sintetizada em áudio (`audio/mp3`).

## Arquitetura em Camadas

O código está organizado sob `src/main/java/dio/budgeting` em três camadas principais:

- **`domain`**: Entidades de domínio (`Transaction`, `Category`) e contratos de repositório (`TransactionRepository`), isolando as regras centrais do negócio de detalhes de infraestrutura.
- **`application`**: Casos de uso da aplicação (`CreateTransaction`, `ReadTransactions`, etc.) e ferramentas expostas ao modelo de IA (`TransactionTools`), compartilhadas entre os adaptadores REST e o fluxo de IA.
- **`infrastructure`**: Adaptadores de entrada e saída — controladores HTTP (`TransactionController`), persistência JPA e configurações de integração com os modelos da OpenAI via Spring AI.

## Fluxo Principal (Voz -> IA -> Voz)

No endpoint `POST /transactions/ai`, o processamento segue o pipeline:

```text
Áudio (MultipartFile)
  -> TranscriptionModel (Speech-to-Text: transcreve o áudio em texto)
  -> ChatClient + Tool Calling (interpreta a solicitação e invoca os casos de uso via TransactionTools)
  -> TextToSpeechModel (Text-to-Speech: converte a resposta textual em áudio MP3)
```

## Como Executar

### Pré-requisitos
- Java 21+
- Docker e Docker Compose (para o banco de dados PostgreSQL)
- Chave de API da OpenAI (`OPENAI_API_KEY`)

### Passo a passo

1. Defina a variável de ambiente com a sua chave da OpenAI:
   ```bash
   export OPENAI_API_KEY="sua-chave-aqui"
   ```

2. Suba os serviços de infraestrutura com Docker Compose (na pasta `05-spring-ai`):
   ```bash
   docker compose up -d
   ```

3. Execute a aplicação com o Gradle Wrapper:
   ```bash
   ./gradlew bootRun
   ```

A API ficará disponível em `http://localhost:8080`.

## Melhorias Implementadas no Fork

Além da base original da trilha, foram adicionadas as seguintes melhorias em `TransactionController`:

1. **Validação de arquivo de áudio em `POST /transactions/ai`**:
   - Verifica se o parâmetro `file` é nulo ou está vazio (`file == null || file.isEmpty()`), retornando `400 Bad Request` (`ResponseEntity.badRequest().build()`) antes de acionar os modelos de IA.
2. **Novo endpoint `GET /transactions/categories`**:
   - Retorna `200 OK` com todas as categorias suportadas pelo domínio (`Category.values()`), facilitando a descoberta das categorias válidas pelos clientes da API.

## Exemplos de Teste via `curl`

### Listar categorias disponíveis
```bash
curl -X GET http://localhost:8080/transactions/categories
```

### Criar uma transação via REST
```bash
curl -X POST http://localhost:8080/transactions \
  -H "Content-Type: application/json" \
  -d '{"description": "Supermercado", "amount": 150.00, "category": "FOOD"}'
```

### Listar todas as transações
```bash
curl -X GET http://localhost:8080/transactions
```

### Enviar comando de áudio para o endpoint de IA
```bash
curl -X POST http://localhost:8080/transactions/ai \
  -F "file=@comando.mp3" \
  --output resposta.mp3
```

### Testar validação de áudio vazio (deve retornar HTTP 400)
```bash
touch vazio.mp3
curl -i -X POST http://localhost:8080/transactions/ai \
  -F "file=@vazio.mp3"
```

## Aprendizados com Spring AI

- **Abstração unificada de modelos**: O Spring AI fornece interfaces padronizadas (`TranscriptionModel`, `ChatClient`, `TextToSpeechModel`) que simplificam a integração com provedores como a OpenAI sem acoplar a lógica de negócio.
- **Tool Calling desacoplado**: Expor os casos de uso da camada `application` como ferramentas permite que o LLM execute ações reais (criar e consultar transações) respeitando as mesmas regras e contratos da API REST.
- **Boas práticas na borda HTTP**: Validar entradas (como arquivos de áudio vazios ou nulos) no controller evita chamadas desnecessárias e custosas às APIs externas de IA.
