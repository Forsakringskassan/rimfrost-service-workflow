# rimfrost-service-workflow changelog

Changelog of rimfrost-service-workflow.

## 0.4.1 (2026-12-30)

### Bug Fixes

-  bump rimfrost-service-handlaggning-asyncapi, rimfrost-framework-erbjudande-topic-adapter, rimfrost-framework-handlaggning-adapter ([0d1dd](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/0d1dded3eed8619) Ulf Slunga)  

## 0.4.0 (2026-12-28)

### Features

-  lägg till dep-check workflow för interna beroenden ([f757f](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/f757f5a76bb3fda) Ulf Slunga)  

### Dependency updates

- update dependency org.wiremock:wiremock to v3.13.3 ([877ff](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/877ff1f9286a32d) renovate[bot])  
- update forsakringskassan/.github digest to 28e041c ([a8aad](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/a8aad1b4709882c) renovate[bot])  
## 0.3.1 (2026-12-04)

### Bug Fixes

-  Bump rimfrost-process-asyncapi to 2.0.0 ([6f8f0](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/6f8f054db41dd5c) Lars Persson)  

## 0.3.0 (2026-12-01)

### Features

-  pass handlaggningApiBaseUrl per call to HandlaggningAdapter ([f241e](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/f241ef3641274df) Ulf Slunga)  
-  document handlaggningInstanceBaseUrl requirement in krav.md ([360b9](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/360b9fff323cbfa) Ulf Slunga)  
-  add reverse-engineered requirements document ([d3148](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/d3148551708f9f2) Ulf Slunga)  

### Dependency updates

- update forsakringskassan/.github digest to 1c8b290 ([8efc2](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/8efc251ff166d4f) renovate[bot])  
## rimfrost-1_3 (2026-11-19)

## 0.2.7 (2026-11-19)

### Bug Fixes

-  bump rimfrost-framework-handlaggning-adapter to 1.2.9 ([67e2b](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/67e2bdd62e58042) Ulf Slunga)  
-  **deps**  update dependency se.fk.rimfrost.framework.erbjudande.topic:rimfrost-framework-erbjudande-topic-adapter to v0.0.4 ([e9177](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/e91770ef9ab36a9) renovate[bot])  

## 0.2.6 (2026-11-09)

### Bug Fixes

-  vänta på kvittens från Kafka för processtart och avslutningsmeddelanden (FKPOC-1320) ([e6eb7](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/e6eb78f7159f072) julolsso)  

## 0.2.5 (2026-11-09)

### Bug Fixes

-  update to updated ersattning object ([9672d](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/9672d5da527ae02) Nils Elveros)  
-  update to use new object model ([b804b](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/b804baa5df4e9f9) Nils Elveros)  
-  **deps**  update dependency se.fk.rimfrost.framework.erbjudande.topic:rimfrost-framework-erbjudande-topic-adapter to v0.0.3 ([842a9](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/842a9b26d231c46) renovate[bot])  
-  **deps**  update dependency se.fk.rimfrost:rimfrost-process-asyncapi to v1.2.4 ([071ad](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/071add11ce747de) renovate[bot])  

### Dependency updates

- update forsakringskassan/.github digest to cbc0db8 ([e7f4e](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/e7f4ebd316910e6) renovate[bot])  
- update forsakringskassan/.github digest to 625efb1 ([6ccc6](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/6ccc6a1af714c64) renovate[bot])  
- update forsakringskassan/.github digest to cbd74f1 ([e4f98](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/e4f980a7843df5a) renovate[bot])  
- update forsakringskassan/.github digest to bfb01f7 ([27d91](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/27d91a6da080e5d) renovate[bot])  
## rimfrost-1_2 (2026-09-22)

## 0.2.4 (2026-09-22)

### Bug Fixes

-  Bump dependency versions in preparation for 1.2 ([f3a3f](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/f3a3f45e8317069) Lars Persson)  
-  **deps**  update dependency se.fk.rimfrost.framework.handlaggning:rimfrost-framework-handlaggning-adapter to v1.2.3 ([3ce4c](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/3ce4cd7e946e2c9) renovate[bot])  

### Dependency updates

- pin forsakringskassan/.github action to d1349e6 ([859a7](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/859a78f557b3d36) renovate[bot])  
## 0.2.3 (2026-06-29)

### Bug Fixes

-  Improve ValidationException handling ([1d49c](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/1d49c46a0b8732d) Lars Persson)  
-  Fix hibernate-validator not considering all validation constraints ([ef74e](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/ef74ea77e33d9c9) Lars Persson)  

## 0.2.2 (2026-06-25)

### Bug Fixes

-  Replace requireReplyTo with quarkus-hibernation-validator validation ([aa7d3](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/aa7d3020726015d) Lars Persson)  

## 0.2.1 (2026-06-24)

### Bug Fixes

-  Use empty string instead of blank in replyTo validation tests ([78d58](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/78d58242c808032) Ulf Slunga)  
-  Extract sendRestartProcessRequest helper to align process test style with yrkande ([96ebb](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/96ebbb92ca9bd6a) Ulf Slunga)  
-  Add blank replyTo tests, document requireReplyTo limitation, update AC3 traceability ([47aad](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/47aad75595f84cf) Ulf Slunga)  
-  make replyTo mandatory in POST /yrkande and POST /handlaggning/{id}/process ([bee94](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/bee94139bae5d22) Ulf Slunga)  

## 0.2.0 (2026-06-23)

### Features

-  Return 500 on Kafka process-start failure instead of swallowing ([55fe2](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/55fe289de725a4c) Ulf Slunga)  
-  Implement postHandlaggningProcess in controller and mapper ([31de5](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/31de5e6f2ab5ff8) Ulf Slunga)  

## 0.1.1 (2026-06-23)

### Bug Fixes

-  Set missing id attribute on handlaggning request kafka message ([ffc2e](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/ffc2eb18e228185) Lars Persson)  

## 0.1.0 (2026-06-22)

### Features

-  Add initial version of rimfrost-service-workflow ([b74ce](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/b74ce30045dfe20) Lars Persson)  

## 0.0.1 (2026-06-16)

### Bug Fixes

-  initial files ([fb457](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/fb4577c78aeb59c) Ulf Slunga)  

### Other changes

**initial files**


[4732d](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/4732d03faac0e1d) Ulf Slunga *2026-06-16 12:38:27*

**Create maven-release.yaml**


[f307f](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/f307f67f6d2a1d8) Ulf Slunga *2026-06-16 12:33:21*

**Create maven-ci.yaml**


[72c96](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/72c96d7358777a0) Ulf Slunga *2026-06-16 12:32:46*

**Create CODEOWNERS**


[13538](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/1353806adefac80) Ulf Slunga *2026-06-16 12:31:39*

**Initial commit**


[4677d](https://github.com/Forsakringskassan/rimfrost-service-workflow/commit/4677da5e4ad4ea9) Ulf Slunga *2026-06-16 12:29:44*


