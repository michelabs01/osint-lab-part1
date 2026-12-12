# 03. Ecosistema Tools Aziendali: Open Source vs Commerciali

Nelle aziende e nei SOC (Security Operations Center) non esiste un singolo strumento "magico": si combinano **tool Open Source** (flessibili, trasparenti, ottimi per indagini mirate) e **piattaforme Commerciali Enterprise** (database storici enormi, API veloci, monitoraggio continuo e reportistica).

## 📊 Tabella Comparativa per Ambito Operativo

| Categoria | Strumenti Open Source / Gratuiti | Strumenti Commerciali / Enterprise | Cosa permettono di scoprire |
| :--- | :--- | :--- | :--- |
| **Infrastruttura, DNS & Sottodomini** | **Amass**, **Subfinder**, **crt.sh**, **DNSDumpster** | **SecurityTrails**, **Silent Push**, **WhoisXML API** | Sottodomini dimenticati, record DNS storici, certificati SSL/TLS emessi. |
| **Dispositivi & Servizi Esposti** | **Shodan** (Free), **Censys** (Free), **ZoomEye** | **Shodan Enterprise**, **Censys ASM**, **BinaryEdge** | Server, webcam, database, router e porte aperte indicizzate a livello globale. |
| **Framework & Automazione** | **SpiderFoot**, **Recon-ng**, **theHarvester** | **Maltego Pro / Enterprise**, **Palantir** | Raccolta automatizzata multi-fonte e grafi visivi di correlazione tra entità. |
| **Email, Credenziali & Leak** | **Have I Been Pwned (HIBP)**, **Holehe**, **h8mail** | **SpyCloud**, **Recorded Future**, **Dehashed Pro** | Email aziendali esposte in vecchie violazioni dati per prevenire *Credential Stuffing*. |
| **Metadati & Documenti** | **ExifTool**, **FOCA**, **Metagoofil** | **Maltego Transforms (Commercial)** | Autori, software, date e percorsi interni nascosti nei file pubblici (PDF, DOCX, JPG). |
| **Brand, Dark Web & Social** | **Sherlock**, **Maigret**, **Wayback Machine** | **Flashpoint**, **ZeroFox**, **Babel Street** | Domini clone (typosquatting), menzioni del brand su forum underground e profili falsi. |

---

## 🏢 Come scelgono le aziende?

```mermaid
graph LR
    A[Esigenza Aziendale] --> B{Tipo di Attività}
    B -->|Audit puntuale /<br/>Analisi mirata| C[Stack Open Source<br/>Costo zero, alto controllo<br/>Es. Amass + ExifTool + crt.sh]
    B -->|Monitoraggio 24/7 /<br/>Grandi perimetri| D[Piattaforme Commerciali<br/>Alert automatici + Storico<br/>Es. Shodan Ent. + Recorded Future]
    style C fill:#0f766e,color:#fff
    style D fill:#1e3a8a,color:#fff
```

* **Open Source:** Ideale per **Red Team, Penetration Tester e analisti** durante verifiche mirate (*assessment* puntuali) o per validare manualmente un dato. Richiede più competenza tecnica e tempo di correlazione.
* **Commerciale:** Indispensabile per **grandi aziende, banche e SOC** che devono monitorare migliaia di asset ogni giorno, ricevere allarmi automatici su nuovi domini clone o verificare lo storico DNS di anni fa senza limiti di richieste (*rate limit*).
