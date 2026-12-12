# 02. Quadro Legale, Etica e OPSEC (Italia / UE)

Quando si inizia a studiare l'OSINT, una delle prime domande riguarda i limiti della legge: *"Se un'informazione è pubblicamente visibile su internet, posso farne ciò che voglio?"*. La risposta, soprattutto in Europa e in Italia, è **no**. Il confine tra un'attività di ricerca legittima e un illecito penale o amministrativo è sottile ma ben definito.

## ⚖️ Il Perimetro Normativo (Focus Italia & Europa)

### 1. Il muro dell'Accesso Abusivo (Art. 615-ter c.p.)
La regola d'oro dell'OSINT è semplice: **l'analista osserva solo ciò che è già esposto al pubblico senza forzare alcuna serratura**. Nel momento in cui si prova a indovinare una password, si usa una credenziale trovata online per entrare in un'area riservata, o si sfrutta una vulnerabilità tecnica per leggere file non destinati al pubblico, si esce dall'OSINT e si entra nel reato di *accesso abusivo a sistema informatico* (Art. 615-ter del Codice Penale).

### 2. La tutela dei dati personali (GDPR — Reg. UE 2016/679)
In Europa, il fatto che un dato personale (come un numero di telefono, un'email o una foto su un social network) sia visibile a tutti non significa che sia "terra di nessuno". Chi raccoglie e organizza dati riferiti a persone fisiche diventa a tutti gli effetti un titolare del trattamento. Per operare legalmente in ambito aziendale servono:
* **Una base giuridica valida:** Ad esempio il *legittimo interesse* legato alla sicurezza delle reti e delle informazioni (espressamente riconosciuto dal Considerando 49 del GDPR).
* **Il principio di minimizzazione:** Raccogliere solo i dati strettamente necessari allo scopo dell'indagine, evitando di accumulare informazioni private irrilevanti.

### 3. Scraping automatizzato e Data Breach
* **Scraping vs Ricerca:** Consultare pagine pubbliche o usare API ufficiali è lecito; lanciare bot aggressivi che scaricano milioni di pagine violando i Termini di Servizio (ToS) o rallentando i server altrui può portare a blocchi legali e richieste di risarcimento.
* **Gestione dei Data Leak:** Verificare tramite servizi leciti (come *Have I Been Pwned*) se le email aziendali sono finite in una violazione dati per avvisare i dipendenti è una pratica difensiva standard. Scaricare, conservare o rivendere archivi rubati contenenti password in chiaro è invece un reato.

```mermaid
flowchart TD
    Q1{Il dato è accessibile<br/>senza login o bypass?} -->|No| STOP1[❌ NON È OSINT<br/>Rischio Art. 615-ter c.p.]
    Q1 -->|Sì| Q2{Richiede scansioni attive<br/>o invio pacchetti al target?}
    Q2 -->|Sì| ROE[⚠️ OSINT ATTIVO / RECON<br/>Serve autorizzazione scritta RoE]
    Q2 -->|No| Q3{Contiene dati personali<br/>soggetti a GDPR?}
    Q3 -->|No| OK1[✅ OSINT PASSIVO LECITO<br/>Dati tecnici / societari pubblici]
    Q3 -->|Sì| OK2[✅ LECITO CON CAUTELE<br/>Finalità legittime + minimizzazione]
    style STOP1 fill:#b91c1c,color:#fff
    style ROE fill:#b45309,color:#fff
    style OK1 fill:#15803d,color:#fff
    style OK2 fill:#0369a1,color:#fff
```

---

## 🛡️ OPSEC (Operational Security): Come si protegge l'analista
Mentre osserva, anche l'analista OSINT viene osservato. Ogni visita a un sito web, ogni richiesta DNS o visualizzazione su un social network lascia una scia digitale (indirizzo IP, lingua del browser, risoluzione dello schermo, fuso orario). Se un analista investigasse un gruppo criminale o un dominio sospetto dal proprio PC d'ufficio, rivelerebbe subito chi sta indagando.

Per questo motivo, nei team aziendali si applicano regole ferree di **OPSEC**:
* **Ambienti virtuali isolati:** Si lavora su macchine virtuali dedicate (es. *Kali Linux*, *Parrot OS* o *Trace Labs VM*) che vengono ripristinate a uno stato pulito al termine di ogni indagine.
* **Mascheramento della rete:** Il traffico viene instradato attraverso VPN aziendali dedicate o proxy geograficamente coerenti con l'indagine.
* **Sock Puppets (Profili di ricerca):** Per consultare social network che richiedono l'accesso, si utilizzano account di servizio creati ad hoc, completamente slegati dall'identità reale dell'analista.
* **Rules of Engagement (RoE):** Prima di iniziare qualsiasi incarico, l'azienda cliente firma un documento che delimita esattamente quali domini e asset possono essere analizzati.
