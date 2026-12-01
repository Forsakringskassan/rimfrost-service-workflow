# Plan: FKPOC-1553 — Stöd för handlaggningInstanceBaseUrl i service-workflow

## Background

`rimfrost-framework-handlaggning-adapter` har uppgraderats till version 2.0.0 (FKPOC-1509) och kräver nu att bas-URL:en till handläggnings-API:et skickas som ett explicit argument per anrop, istället för att läsas från konfigurationen internt i adaptern. `rimfrost-service-workflow` använder adaptern på två ställen (`readHandlaggning` och `updateHandlaggning`) och måste uppdateras för att använda det nya API:et. Inga ändringar i databas, Kafka-meddelanden eller OpenAPI-spec krävs.

---

## Approach

Steg-för-steg: börja med beroendebumpet, justera sedan produktionskoden och slutligen testerna. Kör `mvn clean test` efter varje steg.

---

## Steps

- [x] **1. Bumpa rimfrost-framework-handlaggning-adapter till 2.0.0**

  Fil: `pom.xml`

  Ändra:
  ```xml
  <artifactId>rimfrost-framework-handlaggning-adapter</artifactId>
  <version>1.2.9</version>
  ```
  till:
  ```xml
  <artifactId>rimfrost-framework-handlaggning-adapter</artifactId>
  <version>2.0.0</version>
  ```

- [x] **2. Injicera bas-URL och uppdatera adaptananrop i WorkflowServiceImpl**

  Fil: `src/main/java/se/fk/github/rimfrost/workflow/logic/service/impl/WorkflowServiceImpl.java`

  - Lägg till `@ConfigProperty(name = "handlaggning.api.base-url") String handlaggningApiBaseUrl`
  - Uppdatera `readHandlaggning(handlaggningId)` → `readHandlaggning(handlaggningApiBaseUrl, handlaggningId)`
  - Uppdatera `updateHandlaggning(handlaggningUpdate)` → `updateHandlaggning(handlaggningApiBaseUrl, handlaggningUpdate)`

---

## Execution order

1 → 2
