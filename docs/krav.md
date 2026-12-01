# Krav – rimfrost-service-workflow

---

## 1. Bakgrund och syfte

`rimfrost-service-workflow` är en orkestreringstjänst i Rimfrost-plattformen. Tjänsten tar emot nya ärendebegäran (yrkanden) via REST, skapar tillhörande handläggningsposter och startar asynkrona BPMN-processer via Kafka. När en process är klar tar tjänsten emot resultatet och vidarebefordrar det till anroparens svarstopic. Syftet är att vara den centrala bryggan mellan synkrona REST-klienter och de asynkrona, topic-drivna processerna i systemet.

---

## 2. Intressenter och aktörer

| Aktör | Protokoll | Roll |
|---|---|---|
| Klientsystem | HTTP/REST | Skapar yrkanden och initierar omstarter av processer |
| Handläggningssystem | HTTP (via adapter) | Tar emot och lagrar handläggnings- och yrkandeposter |
| Erbjudandetopic-tjänst | HTTP (via adapter) | Mappar ingangtypId till rätt Kafka-topic för processstart |
| BPMN-processmotor | Kafka | Tar emot processförfrågningar och publicerar processresultat |
| PostgreSQL | JDBC | Lagrar svarstopic per handläggning för asynkron resultatstyrning |

---

## 3. Funktionella krav

### RFSW-FR-01 — Skapa yrkande och handläggning

- **RFSW-FR-01.1** Tjänsten ska exponera ett endpoint `POST /yrkande` för att ta emot en ny ärendebegäran.
- **RFSW-FR-01.2** Varje begäran ska innehålla `ingangtypId`, `yrkandeFrom`, `yrkandeTom`, `handlaggningspecifikationId`, `avsiktsId`, `replyTo` samt minst en roll i `rollerIYrkande`.
- **RFSW-FR-01.3** Fältet `replyTo` är obligatoriskt och får inte vara tomt; en begäran utan giltigt `replyTo` ska avvisas med 400.
- **RFSW-FR-01.4** Tjänsten ska generera unika UUID:n för handläggning, yrkande, roller och sakfrågor.
- **RFSW-FR-01.5** Tjänsten ska persistent lagra `replyTo`-topic kopplat till handläggnings-ID i databasen innan handläggningsposten skickas till handläggningssystemet.
- **RFSW-FR-01.6** Om lagring av `replyTo`-topic misslyckas ska skapad post rullas tillbaka och 500 returneras.
- **RFSW-FR-01.7** Tjänsten ska skicka handläggnings- och yrkandeposter till handläggningssystemet via adaptern.
- **RFSW-FR-01.12** Tjänsten ska skicka med bas-URL:en till handläggningssystemet (`handlaggning.api.base-url`) som ett explicit argument vid varje anrop till adaptern.
- **RFSW-FR-01.8** Om uppdatering av handläggning misslyckas ska lagrat `replyTo`-topic tas bort och 500 returneras.
- **RFSW-FR-01.9** Vid lyckat skapande ska tjänsten publicera ett processstart-meddelande på rätt Kafka-topic, härledd från `ingangtypId` via erbjudandetopic-adaptern.
- **RFSW-FR-01.10** Om publicering av processstart-meddelande misslyckas ska felet loggas men 200 ändå returneras, så att anroparen kan försöka igen via omstartsendpointet.
- **RFSW-FR-01.11** Svaret ska innehålla den skapade handläggningsposten i sin helhet.

### RFSW-FR-02 — Starta om process för befintlig handläggning

- **RFSW-FR-02.1** Tjänsten ska exponera ett endpoint `POST /handlaggning/{handlaggningId}/process` för att starta om en process utan att påverka befintlig ärendehistorik.
- **RFSW-FR-02.2** Fältet `replyTo` är obligatoriskt i omstartsbegäran och får inte vara tomt; en begäran utan giltigt `replyTo` ska avvisas med 400.
- **RFSW-FR-02.3** Om handläggnings-ID inte finns i handläggningssystemet ska 404 returneras.
- **RFSW-FR-02.8** Tjänsten ska skicka med bas-URL:en till handläggningssystemet (`handlaggning.api.base-url`) som ett explicit argument vid varje anrop till adaptern.
- **RFSW-FR-02.4** Det lagrade `replyTo`-topic ska uppdateras med det nya värdet från omstartsbegäran.
- **RFSW-FR-02.5** Om uppdatering av `replyTo`-topic misslyckas ska 500 returneras.
- **RFSW-FR-02.6** Tjänsten ska publicera ett processstart-meddelande på rätt Kafka-topic; om publiceringen misslyckas ska 500 returneras.
- **RFSW-FR-02.7** Svaret ska innehålla den hämtade handläggningsposten i sin helhet.

### RFSW-FR-03 — Ta emot och vidarebefordra processresultat

- **RFSW-FR-03.1** Tjänsten ska konsumera `HandlaggningResponseMessagePayload`-meddelanden från Kafka-topic `handlaggning-responses`.
- **RFSW-FR-03.2** Vid mottagning ska tjänsten slå upp lagrat `replyTo`-topic för aktuellt handläggnings-ID.
- **RFSW-FR-03.3** Tjänsten ska publicera ett `HandlaggningDoneMessage` med handläggnings-ID på det upphämtade `replyTo`-topic.
- **RFSW-FR-03.4** Efter lyckad publicering ska det lagrade `replyTo`-topic tas bort från databasen.
- **RFSW-FR-03.5** Fel under resultathantering ska loggas utan att blockera Kafka-konsumenten.

### RFSW-FR-04 — Topic-styrning per erbjudande

- **RFSW-FR-04.1** Tjänsten ska härleda rätt Kafka-processstart-topic genom att anropa erbjudandetopic-adaptern med `ingangtypId` som nyckel.
- **RFSW-FR-04.2** Om erbjudandetopic-adaptern inte kan returnera ett topic ska 500 returneras.

### RFSW-FR-05 — Persistent lagring av svarstopic

- **RFSW-FR-05.1** Varje handläggnings `replyTo`-topic ska lagras i databasen med handläggnings-ID som primärnyckel.
- **RFSW-FR-05.2** Lagrat `replyTo`-topic ska kunna uppdateras vid omstart av process.
- **RFSW-FR-05.3** Lagrat `replyTo`-topic ska raderas när processresultatet har vidarebefordrats till anroparen.

---

## 4. Statusmodell

Handläggningens livscykel i detta system styrs av processflödet:

| Fas | Beskrivning |
|---|---|
| Skapad | Handläggning och yrkande skapade; processstart-meddelande publicerat (eller misslyckat) |
| Pågående | BPMN-processen bearbetar handläggningen; `replyTo`-topic finns lagrat |
| Avslutad | Processresultat mottaget och vidarebefordrat; `replyTo`-topic raderat |

`avslutadTS` på handläggningsposten sätts av handläggningssystemet, inte av denna tjänst.

---

## 5. Icke-funktionella krav

### RFSW-NFR-01 — Feltolerans och återförsök

- **RFSW-NFR-01.1** Tjänsten ska vara utformad så att en misslyckad processstart vid `POST /yrkande` inte förhindrar anroparen från att försöka igen via `POST /handlaggning/{id}/process`.
- **RFSW-NFR-01.2** Kafka-konsumenten ska inte blockeras av fel i resultathanteringen; fel ska loggas och meddelandet ska kvitteras.

### RFSW-NFR-02 — Dataintegritet

- **RFSW-NFR-02.1** `replyTo`-topic ska alltid lagras i databasen innan handläggningsposten skickas till handläggningssystemet, för att förhindra att svar inte kan levereras.
- **RFSW-NFR-02.2** Om lagring av handläggningspost misslyckas ska `replyTo`-topic tas bort för att undvika föräldralösa poster i databasen.

### RFSW-NFR-03 — Tidsgränser

- **RFSW-NFR-03.1** Publicering av Kafka-meddelanden ska ha en konfigurerbar tidsgräns (standard: 10 sekunder) och returnera fel om tidsgränsen överskrids.

### RFSW-NFR-04 — Spårbarhet

- **RFSW-NFR-04.1** Tjänsten ska logga fel med tillräcklig kontext (handläggnings-ID, topic, feltyp) för att möjliggöra felsökning av misslyckade process- och leveransförsök.

### RFSW-NFR-05 — Databasmigration

- **RFSW-NFR-05.1** Databasschema ska hanteras via versionerade migreringar som körs automatiskt vid uppstart.

---

## 6. API-gränssnitt (översikt)

| Gränssnitt | Konsument | Producent | Spec-artefakt |
|---|---|---|---|
| `POST /yrkande` (REST) | Klientsystem | rimfrost-service-workflow | `rimfrost-service-workflow-openapi` |
| `POST /handlaggning/{id}/process` (REST) | Klientsystem | rimfrost-service-workflow | `rimfrost-service-workflow-openapi` |
| `handlaggning-requests` (Kafka-topic, dynamisk) | BPMN-processmotor | rimfrost-service-workflow | `rimfrost-process-asyncapi` |
| `handlaggning-responses` (Kafka-topic) | rimfrost-service-workflow | BPMN-processmotor | `rimfrost-service-handlaggning-asyncapi` |
| `handlaggning-done` (Kafka-topic, dynamisk) | Klientsystem | rimfrost-service-workflow | (internt kontrakt) |

---

## 7. Integration med omgivande system

**Handläggningssystem:** Tjänsten är beroende av handläggningssystemets API för att skapa och läsa handläggnings- och yrkandeposter. Bas-URL konfigureras via `handlaggning.api.base-url` och skickas med som ett explicit argument per anrop till adaptern.

**Erbjudandetopic-tjänst:** Tjänsten anropar erbjudandetopic-tjänsten för att mappa `ingangtypId` till rätt Kafka-processstart-topic. Bas-URL konfigureras via `erbjudande.topic.api.base-url`.

**BPMN-processmotor (Kogito):** Processstart-meddelanden omges av ett Kogito CloudEvent-kuvert (`specversion: "1"`, `kogitoproctype: "BPMN"`) och publiceras på det topic som erbjudandetopic-tjänsten returnerar. Svarsmeddelanden konsumeras från `handlaggning-responses`.
