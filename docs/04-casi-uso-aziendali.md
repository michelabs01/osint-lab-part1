# 04. Casi d'Uso Aziendali (Come le aziende usano l'OSINT ogni giorno)

Nelle organizzazioni moderne, l'OSINT non è un esercizio teorico ma un processo continuo integrato nei team di sicurezza informatica (SOC), gestione del rischio e tutela legale. Vediamo nel dettaglio i quattro ambiti principali in cui viene applicato.

## 1. Attack Surface Management (ASM — Gestione della Superficie d'Attacco)
Con il passare degli anni, qualsiasi azienda attiva nuovi siti web, portali per campagne marketing temporanee, server cloud o ambienti di test. Spesso, quando un progetto finisce, questi server restano accesi e dimenticati su internet senza più ricevere aggiornamenti di sicurezza.

* **Come interviene l'OSINT:** L'analista osserva l'azienda dall'esterno esattamente come farebbe un attaccante. Partendo dal dominio principale (`azienda.it`), ricostruisce l'intera mappa dei sottodomini tramite i registri pubblici dei certificati SSL (`crt.sh`) e i database DNS storici. Incrociando gli indirizzi IP su motori come *Shodan* o *Censys*, individua un vecchio portale (`promo2022.azienda.it`) con un software obsoleto e porte di amministrazione esposte.
* **Il beneficio concreto:** Il team IT chiude o aggiorna il server prima che qualcuno lo sfrutti come porta d'ingresso verso la rete interna.

## 2. Brand Protection e Contrasto al Phishing
I gruppi criminali clonano quotidianamente siti web e loghi di aziende note per ingannare clienti e fornitori, rubare numeri di carta di credito o diffondere fatture false.

* **Come interviene l'OSINT:** Attraverso il monitoraggio passivo dei nuovi domini registrati nel mondo (*typosquatting*, come `az1enda.it` o `azienda-supporto[.]com`) e la ricerca di loghi o testi aziendali su siti non autorizzati, l'analista individua le trappole in fase di allestimento.
* **Il beneficio concreto:** L'azienda può richiedere la rimozione (*takedown*) del dominio fraudolento ai provider internazionali e avvisare tempestivamente i propri clienti.

## 3. Cyber Threat Intelligence (CTI) e Prevenzione Account Takeover
Molti dipendenti utilizzano, per abitudine, la propria email aziendale (`nome.cognome@azienda.it`) per iscriversi a forum, newsletter o servizi esterni. Quando uno di questi siti esterni subisce una violazione dei dati (*data breach*), le combinazioni di email e password finiscono in rete.

* **Come interviene l'OSINT:** L'analista interroga regolarmente piattaforme legittime di monitoraggio delle violazioni per verificare se gli indirizzi email del dominio aziendale compaiono in nuovi incidenti pubblici.
* **Il beneficio concreto:** Appena emerge un'esposizione, il team di sicurezza forza il cambio password per gli account coinvolti e verifica che l'autenticazione a due fattori (MFA) sia attiva, impedendo agli attaccanti di entrare nella posta aziendale con le vecchie credenziali (*Credential Stuffing*).

## 4. Third-Party Risk Management e Due Diligence
Oggi un'azienda è sicura tanto quanto il più debole dei suoi fornitori. Prima di avviare una partnership commerciale o collegare i sistemi informatici con un nuovo fornitore, è fondamentale valutarne l'affidabilità reale.

* **Come interviene l'OSINT:** Senza inviare alcun pacchetto invasivo ai sistemi del partner, l'analista valuta la sua postura di sicurezza esterna (certificati scaduti, servizi esposti critici, eventuali incidenti passati riportati dalla stampa) e verifica la solidità societaria tramite visure e fonti aperte.
* **Il beneficio concreto:** Il management dispone di un quadro oggettivo per decidere se approvare il contratto o richiedere prima al fornitore specifiche garanzie di sicurezza.

---

> ➡️ **Prossimo step:** Nella **Parte 2** di questo laboratorio passeremo dalla teoria alla pratica operativa, testando step-by-step i principali strumenti Open Source su target controllati e pubblici.
