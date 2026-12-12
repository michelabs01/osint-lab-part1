# 02. Quadro Legale, Etica e OPSEC (Italia / UE)

Un professionista OSINT opera esclusivamente entro il perimetro della legge. Il fatto che un dato sia "online" non significa automaticamente che qualsiasi utilizzo o tecnica di acquisizione sia lecita.

## ⚖️ Il Perimetro Normativo (Focus Italia & Europa)

1. **Accesso abusivo a sistema informatico (Art. 615-ter c.p.):**
   * L'OSINT **non prevede mai** l'inserimento di credenziali altrui, l'aggiramento di autenticazioni, l'uso di exploit o l'accesso a cartelle protette. Appena si supera una barriera logica, non è più OSINT ma reato.
2. **GDPR — Regolamento (UE) 2016/679:**
   * Anche i dati personali pubblicamente visibili (es. profili social, email aziendali) restano soggetti al GDPR. Servono sempre una **base giuridica valida** (es. legittimo interesse nella sicurezza informatica / *Security Research*, Recital 49 GDPR) e il rispetto del principio di **minimizzazione**.
3. **Scraping massivo e Termini di Servizio (ToS):**
   * Raccogliere manualmente o tramite API pubbliche è diverso dallo *scraping* automatizzato aggressivo, che può violare i Termini di Servizio delle piattaforme o configurare accesso abusivo / interruzione di servizio.
4. **Dati da Data Breach / Leak:**
   * Cercare se un dominio aziendale compare in un leak tramite servizi leciti (es. *Have I Been Pwned*) per proteggere l'azienda è legale; scaricare, detenere o diffondere database rubati contenenti password o dati privati è illecito.

```mermaid
flowchart TD
    Q1{Il dato è accessibile<br/>senza login o bypass?} -->|No| STOP1[❌ NON È OSINT<br/>Rischio Art. 615-ter c.p.]
    Q1 -->|Sì| Q2{Richiede scansioni attive<br/>o invio pacchetti al target?}
    Q2 -->|Sì| ROE[⚠️ OSINT ATTIVO / RECON<br/>Serve autorizzazione scritta RoE]
    Q2 -->|No| Q3{Contiene dati personali<br/>soggetti a GDPR?}
    Q3 -->|No| OK1[✅ OSINT PASSIVO LECITO<br/>Dati tecnici / societari pubblici]
    Q3 -->|Sì| OK2[✅ LECITO CON CAUTELE<br/>Solo per finalità legittime + minimizzazione]
    style STOP1 fill:#b91c1c,color:#fff
    style ROE fill:#b45309,color:#fff
    style OK1 fill:#15803d,color:#fff
    style OK2 fill:#0369a1,color:#fff
```

---

## 🛡️ OPSEC (Sicurezza Operativa dell'Analista)
Durante un'indagine OSINT, anche l'analista lascia tracce (indirizzo IP, fuso orario, browser fingerprint, visualizzazioni profilo). Le aziende adottano protocolli **OPSEC** rigorosi:

* **Ambiente Isolato:** Uso di macchine virtuali dedicate (es. Kali Linux, Parrot OS, Trace Labs VM) separate dal PC aziendale quotidiano.
* **Protezione della Rete:** Utilizzo di VPN aziendali dedicate o proxy per non esporre l'IP reale della società di consulenza o del SOC.
* **Sock Puppets (Account di Ricerca):** Account dedicati esclusivamente all'analisi (mai collegati a numeri di telefono o email personali dell'analista) per consultare piattaforme che richiedono registrazione.
* **Rules of Engagement (RoE):** Documento firmato dal cliente prima di iniziare qualsiasi attività, che definisce esattamente domini in scope, limiti temporali e contatti di emergenza.
