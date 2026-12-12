# 01. Fondamenti OSINT ed Esempi Pratici per Tutti

## Che cos'è davvero l'OSINT?
L'**OSINT (Open Source Intelligence)** non significa "hackerare" o entrare di nascosto nei computer altrui. Significa **raccogliere, incrociare e interpretare informazioni già pubblicamente accessibili** (siti web, social network, registri pubblici, mappe, metadati di file, certificati tecnici) per rispondere a una domanda precisa.

### La differenza tra Dato, Informazione e Intelligence
* **Dato grezzo:** Un indirizzo IP (`93.184.216.34`) o una foto pubblicata su Instagram. Da solo dice poco.
* **Informazione:** Quel server appartiene all'azienda *Alfa Srl* e la foto è stata scattata a Milano alle 14:30.
* **Intelligence:** L'azienda *Alfa Srl* ha lasciato esposto su internet un vecchio portale di test non aggiornato proprio mentre sta lanciando un nuovo prodotto: **serve metterlo subito in sicurezza prima che lo trovi un attaccante**.

---

## 💡 3 Esempi Pratici (Spiegati senza gergo tecnico)

### Esempio 1: "Il falso sito della banca" (Brand Protection)
* **Lo scenario:** Una banca vuole proteggere i propri clienti dalle truffe online (phishing).
* **Cosa fa l'analista OSINT:** Controlla i registri pubblici mondiali dei nuovi nomi a dominio appena registrati. Nota che qualcuno ha appena registrato `banca-esempio-sicurezza[.]com` e ha richiesto un certificato HTTPS gratuito.
* **Il risultato:** Prima ancora che parta una sola email truffa verso i clienti, la banca segnala il dominio clone e lo fa oscurare. **Nessun sistema è stato violato: erano tutti registri pubblici.**

### Esempio 2: "Il PDF dimenticato online" (Data Exposure)
* **Lo scenario:** Un'azienda pubblica sul proprio sito una brochure commerciale in formato PDF.
* **Cosa fa l'analista OSINT:** Scarica il PDF pubblico e legge i suoi **metadati** (le informazioni nascoste dentro il file, come autore, software usato e percorsi delle cartelle). Scopre il nome utente interno del dipendente, la versione esatta del software gestionale e persino un link a un'area riservata di test indicizzata per errore da Google.
* **Il risultato:** L'azienda rimuove il file, pulisce i metadati dei documenti futuri e chiude l'area di test.

### Esempio 3: "La verifica prima della firma" (Due Diligence Aziendale)
* **Lo scenario:** Un'azienda italiana sta per firmare un contratto importante con un nuovo fornitore estero.
* **Cosa fa l'analista OSINT:** Incrocia visure camerali pubbliche, storico dei siti web (Wayback Machine), recensioni, partecipazioni societarie e menzioni sui media locali. Scopre che il fornitore ha cambiato tre nomi negli ultimi due anni ed è coinvolto in cause legali per mancati pagamenti.
* **Il risultato:** L'azienda evita una perdita economica prima ancora di firmare il contratto.
