# Greenhouse Data – README

> Guia prático pra entender e modelar os dados do **Greenhouse (Harvest API)** em BI/Power BI.

---

## Sumário

* [Visão Geral](#visão-geral)
* [Entidades Centrais](#entidades-centrais)
* [Chaves & Boas Práticas](#chaves--boas-práticas)
* [Relacionamentos (ERD)](#relacionamentos-erd)
* [Custom Fields](#custom-fields)
* [Coleta via API (ETL)](#coleta-via-api-etl)

  * [Paginação & Incremental](#paginação--incremental)
  * [Exemplos de Requisições](#exemplos-de-requisições)
* [Modelagem em Star Schema (Power BI)](#modelagem-em-star-schema-power-bi)
* [Dicionário de Campos (essenciais)](#dicionário-de-campos-essenciais)
* [Governança, LGPD & Segurança](#governança-lgpd--segurança)
* [FAQ Rápido](#faq-rápido)
* [Licença](#licença)

---

## Visão Geral

O Greenhouse organiza o funil de recrutamento em torno de **Candidates** e **Applications** conectados a **Jobs**. Um **Job** pode ter várias **Openings** (vagas individuais) e cada **Application** pode gerar **Offers**. Há metadados de **Departments**, **Offices** e **Users** (recruiters, hiring managers, coordinators), além de **Tags** e **Sources**.

> Objetivo: puxar esses dados da **Harvest API**, normalizar e modelar num **star schema** limpo, performático e pronto pra DAX.

---

## Entidades Centrais

* **Candidates**: pessoas no pipeline.
* **Applications**: a candidatura do candidate a um **Job** (estado, etapas, origem, etc.).
* **Jobs**: “cargo”/posição macro; contém times, offices, hiring team e **Openings**.
* **Openings**: “slots” contratáveis dentro de um Job. Possui `opening_id` (legível) e custom fields próprios.
* **Offers**: propostas enviadas/aceitas/rejeitadas; podem referenciar a **Opening**.
* **Users**: recrutadores, coordinators, hiring managers etc.
* **Departments / Offices**: estrutura organizacional e localização.
* **Tags & Sources**: metadados de origem e marcação (especialmente para **Candidates**/**Applications**).

---

## Chaves & Boas Práticas

* **PKs nativas** (use como chaves técnicas):

  * `candidate_id`, `application_id`, `job_id`, `offer_id`, `user_id`, `department_id`, `office_id`.
* **`opening_id`**: string legível da Opening (ex.: `"2040-100"`). Trate como **código de negócio** (dimensão), não como ID numérico técnico.
* **Surrogate Keys**: crie quando precisar (ex.: concat de `job_id|opening_id`).
* **SCD leve**: para entidades “lentas” (Jobs, Users), use `updated_at` pra snapshots ou auditoria; evite reprocessar o mundo.
* **Timezones**: normalize datas/timestamps pra UTC e materialize uma **Dim Calendário**.

---

## Relacionamentos (ERD)

```mermaid
erDiagram
  CANDIDATES ||--o{ APPLICATIONS : has
  JOBS ||--o{ OPENINGS : contains
  JOBS ||--o{ APPLICATIONS : receives
  APPLICATIONS ||--o{ OFFERS : may_have
  APPLICATIONS }o--|| CANDIDATES : belongs_to
  JOBS }o--o{ DEPARTMENTS : tagged_with
  JOBS }o--o{ OFFICES : located_at
  USERS }o--o{ JOBS : hiring_team
  USERS }o--o{ APPLICATIONS : coordinator_recruiter
```

Cardinalidade prática:

* **Candidate 1\:N Application**
* **Job 1\:N Opening**
* **Application 0\:N Offer**
* **Job N\:M Department / Office** (normalizar via tabelas ponte)
* **Users** aparecem como atributos (recruiter/coordinator/hiring manager) em **Jobs** e **Applications**.

---

## Custom Fields

Quase tudo no GH pode ter **custom fields**. No Harvest, cada custom field tem:

* `id` (técnico)
* `name_key` (estável p/ integrações)
* tipo (`single_select`, `boolean`, `number`, `text`, `date`, etc.)

**Boas práticas**

* Sempre resolva `name_key → id` em tempo de execução.
* Mantenha um **glossário** interno (dicionário de `name_key`) no seu repo.
* Para Power BI, **exploda** custom fields em colunas (tipadas) por entidade.

---

## Coleta via API (ETL)

### Paginação & Incremental

* Endpoints Harvest são paginados (`page`, `per_page`). Busque em **lotes**.
* Use parâmetros de **filtro temporal** quando disponíveis (ex.: `updated_after` ou similar); quando não houver, filtre client-side pelo campo `updated_at`.
* Registre **checkpoints**: a última janela de `updated_at` processada (com **overlap** de alguns minutos pra evitar perdas).

**Pseudocódigo incremental**

```text
t0 = read_checkpoint()            # último cursor processado (UTC)
t1 = now_utc()

for page in 1..N:
  data = GET /v1/applications?per_page=100&page=page
  keep only rows where updated_at in [t0 - overlap, t1]
  if data.count < per_page: break

write_rows(data)
write_checkpoint(t1)
```

### Exemplos de Requisições

> Use sempre **variáveis de ambiente**. Não commite tokens.
> Autenticação: **Basic** com a API Key como usuário (senha vazia).

**cURL**

```bash
# Applications (paginado)
curl -u "$GH_API_KEY:" "https://harvest.greenhouse.io/v1/applications?per_page=100&page=1"

# Job detail
curl -u "$GH_API_KEY:" "https://harvest.greenhouse.io/v1/jobs/{JOB_ID}"

# Job openings
curl -u "$GH_API_KEY:" "https://harvest.greenhouse.io/v1/jobs/{JOB_ID}/openings"

# Offers (paginado)
curl -u "$GH_API_KEY:" "https://harvest.greenhouse.io/v1/offers?per_page=100&page=1"

# Custom fields de Opening
curl -u "$GH_API_KEY:" "https://harvest.greenhouse.io/v1/custom_fields/opening"
```

**Python (requests) – sessão segura**

```python
import os, requests
BASE = "https://harvest.greenhouse.io/v1"
session = requests.Session()
session.auth = (os.getenv("GH_API_KEY"), "")
session.headers.update({"Content-Type": "application/json"})

def gh_get(path, **params):
    r = session.get(f"{BASE}{path}", params=params)
    r.raise_for_status()
    return r.json()

apps = gh_get("/applications", per_page=100, page=1)
jobs = gh_get(f"/jobs/{os.getenv('GH_JOB_ID')}")
opens = gh_get(f"/jobs/{os.getenv('GH_JOB_ID')}/openings")
```

**Power Query (M) – template paginado**

```powerquery
/*
Resumo:
- Faz GET paginado no Harvest
- Concatena páginas até < per_page
- Retorna tabela tipada
*/
(let
    BaseUrl   as text,
    Path      as text,
    PerPage   as number
) =>
let
    GetPage = (p as number) =>
        let
            Url  = BaseUrl & Path & "?per_page=" & Number.ToText(PerPage) & "&page=" & Number.ToText(p),
            Src  = Json.Document(Web.Contents(Url, [Headers=[Authorization="Basic " & Binary.ToText(Text.ToBinary(Environment.GetEnvironmentVariable("GH_API_KEY") & ":"), BinaryEncoding.Base64)]])),
            Tbl  = Table.FromList(Src, Splitter.SplitByNothing(), {"row"}, null, ExtraValues.Error),
            Exp  = Table.ExpandRecordColumn(Tbl, "row", Record.FieldNames(Tbl{0}[row]), Record.FieldNames(Tbl{0}[row]))
        in
            Exp,

    Pages = List.Generate(
        ()=> [p=1, t=GetPage(1)],
        each Table.RowCount([t]) > 0,
        each [p=[p]+1, t=GetPage([p]+1)],
        each [t]
    ),
    Out   = Table.Combine(Pages)
in
    Out)
```

> **Dica:** na service do Power BI, configure **Incremental Refresh** usando `updated_at`/`created_at` e partições por data.

---

## Modelagem em Star Schema (Power BI)

**Fato principal**

* **F\_Applications**: 1 linha por `application_id`.

  * Métricas: tempo de ciclo, conversões por stage, origem, **status**, oferta enviada/aceita, etc.

**Dimensões**

* **D\_Candidates** (`candidate_id`)
* **D\_Jobs** (`job_id`)
* **D\_Openings** (surrogate `job_id|opening_id` + `opening_id` legível)
* **D\_Offers** (ou tratar Offers como fato satélite se precisar granularidade de oferta)
* **D\_Users** (`user_id`, roles como recruiter/coordinator/hiring\_manager)
* **D\_Departments** (`department_id`), **D\_Offices** (`office_id`)
* **D\_Calendar** (datas; relacione a `created_at`, `updated_at`, `sent_at`, `resolved_at`, `start_date`, etc.)
* **D\_Tags / D\_Sources** (normalizar N\:M via ponte)

**Regras de ouro**

* Relacionamento **1\:N** das dimensões para a fato.
* `Openings`: crie dimensão própria (útil para capacity planning/HC).
* **Users**: mantenha papel por coluna na fato (`recruiter_id`, `coordinator_id`, etc.) e relacione todos à **D\_Users**.
* **Custom fields**: materialize colunas na dimensão correspondente (ex.: custom de Opening → `D_Openings`).

---

## Dicionário de Campos (essenciais)

* **Candidates**: `id`, `first_name`, `last_name`, `email_addresses[]`, `created_at`, `last_activity_at`, `tags[]`.
* **Applications**: `id`, `candidate_id`, `job_id`, `status`, `source`, `rejected_at`, `hired_at`, `current_stage`, `recruiter`, `coordinator`, `created_at`, `updated_at`.
* **Jobs**: `id`, `name`, `status`, `departments[]`, `offices[]`, `hiring_team.{recruiters, coordinators, hiring_managers}`, `openings[]`, `created_at`, `opened_at`, `closed_at`, `updated_at`, `custom_fields{...}`.
* **Openings**: `opening_id` (string), `status`, `open_date`, `close_date`, `close_reason`, `application_id(hired)`, `custom_fields{...}`.
* **Offers**: `id`, `application_id`, `job_id`, `opening{opening_id,...}`, `status`, `created_at`, `sent_at`, `resolved_at`, `starts_at`, `custom_fields{...}`.
* **Users**: `id`, `name`, `emails[]`, `primary_office`, `primary_department`, `disabled`, `updated_at`.
* **Departments/Offices**: `id`, `name`, `parent_id` (dept), `location` (office).

> Campos podem variar por tenant/feature flag. Trate ausências com tolerância.

---

## Governança, LGPD & Segurança

* **PII** (nome, email, telefone) = dado pessoal. Minimize campos, **mascare** onde possível, aplique **RLS** no BI e controle acesso por função.
* **Token/API Key** nunca vai pro repositório. Use **variáveis de ambiente/secret manager**.
* **Logs** sem PII. Se precisar rastreabilidade, guarde apenas IDs técnicos.

---

## FAQ Rápido

**Q:** Quantas Offers uma Application pode ter?
**A:** Pode haver múltiplas (revisões/reenvio). Use a mais recente por `resolved_at` quando a pergunta for “a oferta final”.

**Q:** `opening_id` é PK?
**A:** É **código de negócio** (string), único **dentro de um Job**. Use surrogate `job_id|opening_id` se precisar chave única global.

**Q:** Como saber o coordenador/recruiter da Application?
**A:** A própria **Application** costuma expor `coordinator`/`recruiter`. Quando vier só `*_id`, resolva em **D\_Users**.

**Q:** E Requisition?
**A:** Em tenants com requisitions, o `requisition_id` aparece no **Job**; trate como atributo/dimensão adicional.


> Curtiu? Me manda uma mensagem no Linkedin https://www.linkedin.com/in/luiza-vg vamos conversar sobre a estrutura de dados e casos de uso (capacity/HC, SLA por etapa, offer acceptance, etc.). 🚀
