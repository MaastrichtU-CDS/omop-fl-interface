# Functioneel Ontwerp & Requirements — [Naam van de tool]

> **Template-basis:** ISO/IEC/IEEE 29148:2018 (Software Requirements Specification), aangevuld met
> ISO/IEC 25010 (kwaliteitskenmerken), arc42 §3 (context & koppelingen) en Gherkin-acceptatiecriteria.
>
> **Instructie bij gebruik:** vervang alles tussen `[blokhaken]`, verwijder secties die niet van toepassing zijn
> (schrijf dan "n.v.t." met reden) en verwijder deze instructieblokken (`>`) als het document af is.
> Geef elke requirement een uniek ID — Claude Code en reviewers verwijzen daarnaar.

---

## 0. Documentbeheer

| Veld | Waarde |
|---|---|
| Documentversie | [0.1] |
| Status | [Concept / In review / Vastgesteld] |
| Auteur(s) | [naam] |
| Reviewers | [naam, rol] |
| Opdrachtgever / product owner | [naam] |
| Laatst bijgewerkt | [JJJJ-MM-DD] |

### 0.1 Wijzigingshistorie

| Versie | Datum | Auteur | Wijziging |
|---|---|---|---|
| 0.1 | [datum] | [naam] | Eerste opzet |

### 0.2 Gerelateerde documenten

| ID | Document | Locatie / link |
|---|---|---|
| DOC-01 | [bijv. projectplan, DPIA, bestaande API-specificatie] | [link] |

---

## 1. Inleiding

### 1.1 Doel van dit document
[Wat beschrijft dit document en voor wie is het bedoeld (ontwikkelaars, Claude Code, testers, opdrachtgever)?]

### 1.2 Doel van de tool (probleemstelling)
[Welk probleem lost de tool op? Wat gaat er nu mis of kost nu te veel tijd? 3–6 zinnen.]

### 1.3 Scope
**Binnen scope:**
- [functionaliteit / proces]

**Buiten scope (expliciet):**
- [wat de tool níet doet — voorkomt dat Claude Code dit gaat bouwen]

### 1.4 Begrippenlijst

| Term / afkorting | Betekenis |
|---|---|
| [term] | [definitie] |

---

## 2. Algemene beschrijving

### 2.1 Productcontext
[Is het een nieuwe standalone tool, een uitbreiding, of vervanging van een bestaand systeem? Waar staat het in het landschap?]

### 2.2 Gebruikersrollen (stakeholders & actoren)

| Rol-ID | Rol | Beschrijving | Rechten (globaal) | Geschat aantal |
|---|---|---|---|---|
| ROL-01 | [bijv. Onderzoeker] | [wat doet deze gebruiker] | [lezen / schrijven / beheren] | [n] |
| ROL-02 | [bijv. Beheerder] | | | |
| ROL-SYS-01 | [extern systeem als actor] | | | n.v.t. |

### 2.3 Bedrijfsprocessen / werkstromen
> Beschrijf het proces stap voor stap, eventueel met een Mermaid-diagram.

```mermaid
flowchart LR
    A[Start] --> B[Stap 1]
    B --> C{Beslissing}
    C -->|ja| D[Stap 2a]
    C -->|nee| E[Stap 2b]
```

### 2.4 Randvoorwaarden en beperkingen (constraints)

| ID | Beperking | Toelichting |
|---|---|---|
| CON-01 | [bijv. moet draaien op Azure / on-premise] | |
| CON-02 | [bijv. verplichte programmeertaal, framework, licentie: open source] | |
| CON-03 | [bijv. wet- en regelgeving: AVG, NEN 7510, MDR] | |

### 2.5 Aannames en afhankelijkheden

| ID | Aanname / afhankelijkheid | Gevolg als die niet klopt |
|---|---|---|
| ASM-01 | [bijv. systeem X levert data via REST-API] | |

---

## 3. Functionele requirements

> **Formaat per requirement:** één requirement per blok, uniek ID, prioriteit volgens MoSCoW
> (Must / Should / Could / Won't), een user story en toetsbare acceptatiecriteria in Given/When/Then.
> Groepeer requirements per functioneel gebied (module/feature).
> Gebruik "moet" voor verplichte en "zou moeten" voor gewenste eisen.

### 3.1 [Functioneel gebied A, bijv. Gebruikersbeheer]

#### FR-001 — [Korte titel]

| Veld | Waarde |
|---|---|
| Prioriteit | [Must / Should / Could / Won't] |
| Rol(len) | [ROL-01] |
| Bron | [wie vroeg dit / welk document] |
| Afhankelijk van | [FR-xxx, INT-xxx] |
| Status | [Voorgesteld / Akkoord / Gebouwd / Getest] |

**User story**
Als [rol] wil ik [functionaliteit], zodat [waarde/doel].

**Beschrijving**
[Gedetailleerde beschrijving van het gedrag, inclusief bedrijfsregels.]

**Bedrijfsregels**
- BR-001: [bijv. een project heeft altijd precies één eigenaar]

**Acceptatiecriteria**
```gherkin
Scenario: [naam van het scenario]
  Given [beginsituatie]
  When  [actie van de gebruiker of het systeem]
  Then  [verwacht resultaat]

Scenario: [foutsituatie / randgeval]
  Given [beginsituatie]
  When  [ongeldige actie]
  Then  [foutmelding / gedrag]
```

**UI-notities (optioneel)**
[Verwijzing naar wireframe/mockup, of korte beschrijving van schermen en velden.]

---

#### FR-002 — [Korte titel]
[Herhaal blok]

### 3.2 [Functioneel gebied B]
[...]

---

## 4. Gegevens (data requirements)

### 4.1 Gegevensmodel (logisch)
> Beschrijf de belangrijkste entiteiten en relaties. Mermaid ER-diagram werkt goed voor Claude Code.

```mermaid
erDiagram
    ENTITEIT_A ||--o{ ENTITEIT_B : "heeft"
    ENTITEIT_A {
        uuid id PK
        string naam
        datetime aangemaakt_op
    }
```

### 4.2 Entiteitbeschrijvingen

| Entiteit | Attribuut | Type | Verplicht | Validatie / bereik | Gevoelig (persoonsgegeven?) |
|---|---|---|---|---|---|
| [ENTITEIT_A] | [naam] | [string(255)] | [ja] | [uniek binnen project] | [nee] |

### 4.3 Gegevensbeheer

| ID | Requirement |
|---|---|
| DR-001 | [Bewaartermijn: bijv. logdata 1 jaar, daarna verwijderen] |
| DR-002 | [Herkomst/eigenaarschap van de data: welk systeem is "bron van waarheid"?] |
| DR-003 | [Back-up / herstel: RPO / RTO] |
| DR-004 | [Migratie van bestaande data, indien van toepassing] |

---

## 5. Externe koppelingen (interfaces)

> Gebaseerd op ISO/IEC/IEEE 29148 "external interface requirements" en arc42 §3 (context & scope).
> Elke koppeling krijgt een eigen INT-ID. Verwijs naar een formele specificatie
> (OpenAPI, AsyncAPI, FHIR-profiel, JSON Schema) waar die bestaat — leg die in de repo onder `/specs`.

### 5.1 Contextdiagram

```mermaid
flowchart LR
    U[Gebruiker] --> T((Nieuwe tool))
    T <-->|INT-001 REST| S1[Systeem 1]
    T -->|INT-002 SFTP export| S2[Systeem 2]
    S3[Identity provider] -->|INT-003 OIDC| T
```

### 5.2 Overzicht koppelingen

| ID | Extern systeem | Richting | Doel | Protocol / formaat | Frequentie | Eigenaar extern systeem |
|---|---|---|---|---|---|---|
| INT-001 | [naam] | [in / uit / beide] | [wat wordt uitgewisseld] | [REST/JSON, FHIR, HL7v2, SFTP/CSV, webhook, DB] | [real-time / dagelijks / on demand] | [contactpersoon] |

### 5.3 Koppelingsdetails

#### INT-001 — [Tool] ↔ [Extern systeem]

| Veld | Waarde |
|---|---|
| Doel | [waarom deze koppeling] |
| Richting / initiatief | [wie start de uitwisseling: push of pull] |
| Protocol & transport | [HTTPS REST, gRPC, message queue, SFTP …] |
| Dataformaat & schema | [JSON volgens `specs/int-001.openapi.yaml`, FHIR R4 Patient …] |
| Endpoint(s) | [URL per omgeving: test / acceptatie / productie] |
| Authenticatie & autorisatie | [OAuth2 client credentials, API-key, mTLS, OIDC] |
| Gegevensvelden (mapping) | zie tabel hieronder |
| Frequentie / volume | [bijv. 500 berichten per dag, piek 50/min] |
| Latency-eis | [bijv. < 2 s] |
| Foutafhandeling | [retry-beleid, backoff, dead-letter, melding aan beheerder] |
| Idempotentie | [hoe voorkomen we dubbele verwerking] |
| Versiebeheer | [API-versie, hoe gaan we om met wijzigingen] |
| Rate limits / quota | [door extern systeem opgelegd] |
| Test-/mockmogelijkheden | [sandbox beschikbaar? mockserver nodig?] |
| Gerelateerde FR's | [FR-001, FR-004] |

**Veldmapping**

| Veld in tool | Veld extern systeem | Transformatie | Verplicht |
|---|---|---|---|
| [project.naam] | [study.title] | [trim, max 200 tekens] | [ja] |

**Voorbeeldbericht**
```json
{
  "voorbeeld": "request of response"
}
```

**Acceptatiecriteria**
```gherkin
Scenario: Extern systeem niet bereikbaar
  Given [Extern systeem] geeft een timeout
  When  de tool [actie] uitvoert
  Then  wordt het bericht maximaal [3] keer opnieuw verstuurd
  And   krijgt de beheerder een melding na de laatste mislukte poging
```

### 5.4 Gebruikersinterface (algemeen)
[Platform (web, desktop, CLI), ondersteunde browsers, taal(en), huisstijl, toegankelijkheid (bijv. WCAG 2.1 AA).]

### 5.5 Overige interfaces
[Hardware, bestandsimport/-export, e-mail/notificaties, rapportages.]

---

## 6. Niet-functionele requirements (kwaliteitseisen)

> Ingedeeld volgens ISO/IEC 25010. Maak elke eis meetbaar (getal + meetmethode).

| ID | Kenmerk (ISO 25010) | Requirement | Meetbaar criterium | Prioriteit |
|---|---|---|---|---|
| NFR-001 | Prestatie-efficiëntie | [Pagina's laden snel] | [95% van requests < 1 s bij 50 gelijktijdige gebruikers] | [Must] |
| NFR-002 | Betrouwbaarheid / beschikbaarheid | | [99,5% tijdens kantooruren] | |
| NFR-003 | Beveiliging | [Authenticatie via SSO] | [OIDC via [IdP], MFA verplicht] | |
| NFR-004 | Beveiliging | [Autorisatie] | [rolgebaseerd conform §2.2] | |
| NFR-005 | Beveiliging | [Audit logging] | [wie, wat, wanneer voor alle wijzigingen; 1 jaar bewaard] | |
| NFR-006 | Onderhoudbaarheid | [Testdekking] | [≥ 80% unit-testdekking op domeinlogica] | |
| NFR-007 | Onderhoudbaarheid | [Documentatie] | [README, API-docs gegenereerd uit code] | |
| NFR-008 | Overdraagbaarheid (portability) | [Deployment] | [Docker-container, configuratie via env-variabelen] | |
| NFR-009 | Bruikbaarheid | [Toegankelijkheid] | [WCAG 2.1 AA] | |
| NFR-010 | Compatibiliteit | [Interoperabiliteit] | [bijv. FHIR R4 / OMOP CDM] | |
| NFR-011 | Schaalbaarheid | | [bijv. 10× huidig volume zonder herontwerp] | |

---

## 7. Privacy, informatiebeveiliging en compliance

| ID | Onderwerp | Requirement / status |
|---|---|---|
| SEC-001 | Verwerking persoonsgegevens | [Ja/nee; welke categorieën; bijzondere persoonsgegevens (gezondheid)?] |
| SEC-002 | Grondslag & DPIA | [AVG-grondslag; DPIA nodig / uitgevoerd (verwijs DOC-xx)] |
| SEC-003 | Pseudonimisering / anonimisering | [waar en hoe] |
| SEC-004 | Dataopslaglocatie | [bijv. alleen binnen EU] |
| SEC-005 | Normenkader | [bijv. NEN 7510, ISO 27001, BIO] |
| SEC-006 | Verwerkersovereenkomsten | [met welke partijen] |
| SEC-007 | Medisch hulpmiddel? | [Valt de tool onder de MDR/IVDR? Zo ja: classificatie] |
| SEC-008 | Geheimenbeheer | [geen secrets in code; gebruik [vault / env]] |

---

## 8. Technische richtlijnen voor de bouw (voor Claude Code)

> Deze sectie is geen onderdeel van ISO 29148, maar helpt een AI-codeerassistent consistent te bouwen.
> Neem de vaste afspraken hieruit ook over in `CLAUDE.md` in de repository.

| Onderwerp | Keuze |
|---|---|
| Programmeertaal & versie | [bijv. Python 3.12 / TypeScript 5] |
| Framework(s) | [bijv. FastAPI, React] |
| Database | [bijv. PostgreSQL 16] |
| Architectuurstijl | [bijv. modulaire monoliet, hexagonaal, microservices] |
| Mappenstructuur | [kort schetsen of verwijzen] |
| Codeconventies / linting | [bijv. ruff, black, eslint, prettier] |
| Teststrategie | [unit, integratie, e2e; tools: pytest, Playwright] |
| CI/CD | [bijv. GitHub Actions; welke checks verplicht] |
| Omgevingen | [dev / test / acceptatie / productie] |
| Licentie | [bijv. Apache-2.0] |
| Bibliotheken die níet gebruikt mogen worden | [..] |

### 8.1 Bouwvolgorde / releases

| Release | Inhoud (requirement-ID's) | Doel / mijlpaal |
|---|---|---|
| MVP (v0.1) | [FR-001, FR-002, INT-001] | [werkend prototype] |
| v1.0 | [...] | |

---

## 9. Verificatie en acceptatie

### 9.1 Teststrategie
[Hoe wordt aangetoond dat aan de requirements is voldaan: geautomatiseerde tests, review, demo, gebruikersacceptatietest.]

### 9.2 Traceerbaarheidsmatrix

| Requirement-ID | Ontwerp / component | Test-ID(s) | Status |
|---|---|---|---|
| FR-001 | [module/bestand] | [TC-001, TC-002] | [Open / Geslaagd] |
| INT-001 | | | |
| NFR-001 | | | |

### 9.3 Definition of Done
- [ ] Alle acceptatiecriteria van de requirement slagen als geautomatiseerde test
- [ ] Code is gereviewd
- [ ] Documentatie is bijgewerkt
- [ ] Geen openstaande kritieke beveiligingsbevindingen
- [ ] [aanvullen]

---

## 10. Open punten, risico's en besluiten

### 10.1 Open vragen

| ID | Vraag | Eigenaar | Deadline | Antwoord |
|---|---|---|---|---|
| Q-001 | [vraag] | [naam] | [datum] | |

### 10.2 Risico's

| ID | Risico | Kans (L/M/H) | Impact (L/M/H) | Maatregel |
|---|---|---|---|---|
| RSK-001 | [bijv. API van extern systeem nog niet beschikbaar] | | | |

### 10.3 Besluitenlog

| ID | Datum | Besluit | Reden | Genomen door |
|---|---|---|---|---|
| DEC-001 | [datum] | [besluit] | [motivatie] | [naam] |

---

## Bijlagen

- **A.** Wireframes / mockups
- **B.** API-specificaties (OpenAPI / AsyncAPI / FHIR-profielen) — in repo onder `/specs`
- **C.** Voorbeelddata / testdatasets
- **D.** Verwijzing naar DPIA en andere compliance-documenten
