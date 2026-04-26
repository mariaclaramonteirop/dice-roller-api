# RPG Dice Roller (Vue + Slim + PHP + MySQL 8 + Docker + Phinx)
Aplicação web para configurar e executar rolagens de dados estilo RPG (ex.: `2d6 + 1d20`), com múltiplas execuções e visualização de resultados individuais e totais.

**Stack definida**
- **Front-end:** Vue 3 + Vite
- **Back-end:** **PHP** + Slim (API REST)
- **Banco:** MySQL 8
- **Migrations/seed:** **Phinx**
- **Infra de desenvolvimento:** Docker / Docker Compose

---

## Objetivo
Entregar um sistema **organizado, testável e escalável**, com:
- domínio (motor de rolagem) isolado do framework e da infra
- API com contrato consistente e erros padronizados
- banco versionado via migrations (Phinx)
- UI simples e funcional para configurar e executar rolagens

---

## Funcionalidades (MVP)
- Configurar rolagem via UI:
  - múltiplos grupos de dados (`sides`, `quantity`)
  - múltiplas execuções (`rolls`)
  - opções (`showOnlyTotal`, `showDetails`)
- Executar rolagem via API (`POST /roll`)
- Visualizar resultados por execução:
  - totais sempre
  - detalhes por dado quando habilitado
- Validação e limites anti-abuso no back-end
- (Se persistência entrar no MVP) salvar histórico com migrations via Phinx
- Testes unitários do núcleo de rolagem (determinísticos via RNG injetável)

---

## Contrato da API (MVP)

### Endpoint principal
`POST /roll`

#### Request
```json
{
  "dice": [
    { "sides": 6, "quantity": 2 },
    { "sides": 20, "quantity": 1 }
  ],
  "rolls": 2,
  "options": {
    "showOnlyTotal": false,
    "showDetails": true
  }
}
```

#### Response (exemplo)
```json
{
  "success": true,
  "data": {
    "rolls": [
      {
        "dice": [
          { "sides": 6, "values": [2, 5] },
          { "sides": 20, "values": [17] }
        ],
        "total": 24
      }
    ]
  }
}
```

### Convenção de erro (recomendação)
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request",
    "details": [
      { "field": "dice[0].sides", "issue": "must be >= 2" }
    ]
  }
}
```

HTTP status sugeridos:
- **400**: JSON inválido / formato inválido
- **422**: regras de negócio inválidas / limites excedidos
- **500**: erro inesperado

---

## Arquitetura (camadas)
Mesmo usando Slim, o projeto deve manter separação por camadas:

- **Controller** (HTTP)
  - parsing do JSON, validação de forma, mapeamento DTO
  - chama o Service e retorna resposta
- **Service (Aplicação)**
  - orquestra o caso de uso `ExecuteRoll`
  - aplica validações de negócio e chama o domínio
  - (opcional) chama persistência
- **Model (Domínio)**
  - DiceSpec, RollConfig, RollResult, etc.
  - não depende de Slim, HTTP ou MySQL
- **DAO (Persistência)**
  - MySQL
  - sem regra de negócio
- **Infrastructure**
  - config, DB connection, logger, middlewares

**Regra de ouro:** o motor de rolagem deve ser testável sem subir API nem banco.

---

## PHP (back-end)
- A API será implementada em **PHP** usando **Slim Framework**
- Versão de PHP: **a definir** (recomendação: **PHP 8.3**; PHP 8.2 também serve)
- Dependências via **Composer**
- Migrations/seed via **Phinx**

> A versão final do PHP deve ser refletida no `Dockerfile` e no `composer.json` (platform).

---

## Banco (MySQL 8) + Phinx (migrations)
Usaremos **Phinx** para versionar o esquema do banco.

### Conceitos
- **Migrations**: evoluções incrementais do schema (criação/alteração de tabelas, índices etc.)
- **Seeds** (opcional): carga de dados de exemplo para dev/test

### Estrutura esperada (planejada)
- `backend/db/migrations/`
- `backend/db/seeds/`
- `backend/phinx.php` (config por ambiente)

### Comandos Phinx (dentro do container da API)
> Os comandos exatos dependem do nome do serviço no `docker-compose.yml` (ex.: `api`).
Exemplo:

**Criar migration**
```bash
docker compose exec api php vendor/bin/phinx create CreateRollHistoryTable
```

**Rodar migrations**
```bash
docker compose exec api php vendor/bin/phinx migrate
```

**Rollback**
```bash
docker compose exec api php vendor/bin/phinx rollback
```

**Rodar seeds (se aplicável)**
```bash
docker compose exec api php vendor/bin/phinx seed:run
```

---

## Limites e validações (anti-abuso)
Sugestão de limites (ajustáveis):
- `maxRolls`: 100
- `maxDiceGroups`: 20
- `maxQuantityPerGroup`: 100
- `maxSides`: 1000

Validações mínimas:
- `sides >= 2`
- `quantity >= 1`
- `rolls >= 1`
- Precedência de opções: `showOnlyTotal=true` domina e ignora detalhes.

---

## Repositório (estrutura sugerida)
- `backend/`
  - `public/` (entrada Slim)
  - `src/` (Controller/Service/Model/DAO/Infrastructure)
  - `tests/`
  - `db/`
    - `migrations/` (Phinx)
    - `seeds/` (Phinx, opcional)
  - `phinx.php` (config do Phinx)
- `frontend/` (Vue 3 + Vite)
- `docker/` (opcional)

---

## Requisitos (dev)
- Docker e Docker Compose
- Node.js (para o front, versão a definir)
- (Opcional) Make

---

## Rodando localmente (Docker)
> Os comandos abaixo assumem que haverá um `docker-compose.yml` na raiz.

### Subir serviços
```bash
docker compose up -d --build
```

### Ver logs
```bash
docker compose logs -f
```

### Derrubar ambiente
```bash
docker compose down -v
```

### Serviços esperados (planejado)
- `api` (PHP + Slim + Composer deps + Phinx)
- `db` (MySQL 8)
- `frontend` (Vue 3 + Vite)

---

## Qualidade e testes
- Unit tests do core (determinístico via RNG fake)
- Integração do endpoint `/roll`
- (Se DB estiver no escopo) testes de integração com MySQL + migrations em ambiente de teste
- CI: rodar testes e checks em todo PR

---

## Roadmap (alto nível)
- **MVP**
  - POST `/roll`
  - core + validação + limites
  - UI (Vue) de configuração e resultado
- **V1+**
  - persistência/histórico com MySQL + Phinx
  - endpoints de histórico
- **V2**
  - parser de expressão (`2d6 + 1d20`)
  - autenticação (se necessário)

---

## Convenções de contribuição
- Branch curta por feature (ex.: `feat/roll-engine`, `feat/roll-endpoint`, `feat/vue-ui`, `chore/migrations`)
- PR pequeno, revisado por 1 pessoa
- Checklist do PR:
  - testes passando
  - contrato respeitado
  - migrations (quando aplicável) + rollback válido
  - docs atualizadas

---

## Licença
A definir.
