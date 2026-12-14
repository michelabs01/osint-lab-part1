# 🔍 OSINT Lab — Parte 1: Fondamenti, Quadro Legale & Ecosistema Tools

Guida teorico-pratica all'**Open Source Intelligence (OSINT)** progettata per offrire una panoramica chiara, visiva e rigorosa su metodologia, limiti legali, strumenti aziendali (Open Source e Commerciali) e scenari reali.

> **Nota:** Questo repository costituisce la **Parte 1 (Fondamenti & Architettura)** del percorso. Nella **Parte 2 (Hands-On Lab)** verranno analizzati nel dettaglio l'installazione e l'uso operativo dei singoli strumenti.

---

## 🔄 Il Ciclo dell'Intelligence (Schema Operativo)

```mermaid
flowchart LR
    A[1. Direzione<br/>Definizione obiettivo] --> B[2. Raccolta<br/>Fonti aperte passive]
    B --> C[3. Elaborazione<br/>Pulizia e normalizzazione]
    C --> D[4. Analisi<br/>Correlazione e contesto]
    D --> E[5. Diffusione<br/>Report decisionale]
    E -.->|Feedback| A
    style A fill:#1e3a8a,color:#fff
    style B fill:#0369a1,color:#fff
    style C fill:#0f766e,color:#fff
    style D fill:#b45309,color:#fff
    style E fill:#15803d,color:#fff
```

---

## 📚 Struttura del Laboratorio (Parte 1)

| Modulo | Argomento | Cosa imparerai |
| :--- | :--- | :--- |
| **[01. Fondamenti ed Esempi Pratici](docs/01-fondamenti-e-esempi.md)** | Cos'è l'OSINT spiegato semplice | Differenza tra dato e intelligence + **3 storie reali** comprensibili anche ai non addetti ai lavori. |
| **[02. Quadro Legale & OPSEC](docs/02-quadro-legale-e-opsec.md)** | Etica, GDPR e Sicurezza Operativa | Dove finisce l'OSINT lecito e inizia l'illecito (Art. 615-ter c.p., GDPR) + protezione dell'analista. |
| **[03. Ecosistema Tools Aziendali](docs/03-ecosistema-tools.md)** | Open Source vs Commerciali | Mappa completa degli strumenti usati nei SOC e nelle aziende per dominio, social, leak e infrastrutture. |
| **[04. Casi d'Uso Aziendali](docs/04-casi-uso-aziendali.md)** | Applicazioni nel mondo reale | Attack Surface Management, Brand Protection, Threat Intelligence e Due Diligence. |

---

## ⚖️ Confine Tecnico: OSINT Passivo vs Attivo

```mermaid
graph TD
    OSINT[Attività OSINT] --> P[OSINT Passivo<br/>Zero contatto col target]
    OSINT --> A[OSINT Attivo<br/>Interazione diretta col target]
    P --> P1[Motori di ricerca / Google Dorks]
    P --> P2[Archivi storici, DNS pubblici, Certificati SSL]
    P --> P3[Social Media & Registri Camerali]
    A --> A1[Port Scanning / Banner Grabbing diretto]
    A --> A2[Richieste HTTP dirette ai server aziendali]
    style P fill:#15803d,color:#fff
    style A fill:#b91c1c,color:#fff
```

---

## 🚀 Prosegui con la Parte 2 (Hands-On Lab)
Metti in pratica quanto appreso nel laboratorio pratico con Docker e simulazione aziendale: **[OSINT Lab — Parte 2](https://github.com/michelabs01/osint-lab-part2)**
