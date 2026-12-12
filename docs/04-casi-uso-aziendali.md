# 04. Casi d'Uso Aziendali (Esempi di Massima)

Come integrano concretamente le aziende l'OSINT nei loro processi di sicurezza e business? Ecco i 4 flussi principali:

## 1. Attack Surface Management (ASM)
* **Obiettivo:** Vedere l'azienda con gli occhi di un attaccante esterno.
* **Flusso operativo:** Partendo dal dominio principale (`azienda.it`), l'analista enumera sottodomini tramite **Certificate Transparency (`crt.sh`)**, controlla gli IP su **Shodan/Censys** e scopre un vecchio server di marketing (`promo2022.azienda.it`) rimasto acceso con un CMS non aggiornato. Il team IT lo spegne prima che venga compromesso.

## 2. Brand Protection & Anti-Phishing
* **Obiettivo:** Bloccare truffe ai danni dei clienti prima che si diffondano.
* **Flusso operativo:** Monitoraggio continuo dei nuovi domini simili al marchio (*typosquatting*, es. `az1enda.it`) e ricerca di loghi aziendali su siti non autorizzati. Appena viene rilevato un dominio sospetto con record MX (mail) attivi, parte la richiesta di *takedown* al registrar.

## 3. Cyber Threat Intelligence (CTI) & Prevenzione Account Takeover
* **Obiettivo:** Evitare che password rubate altrove vengano usate per entrare in azienda.
* **Flusso operativo:** Verifica periodica dei domini email aziendali (`@azienda.it`) su piattaforme di breach monitoring. Se emerge che 15 dipendenti hanno usato la loro email aziendale su un sito esterno violato, il SOC forza immediatamente il **reset della password** e verifica che l'autenticazione a due fattori (**MFA**) sia attiva.

## 4. Third-Party Risk & Due Diligence
* **Obiettivo:** Valutare l'affidabilità tecnologica e reputazionale di un fornitore prima di collegarlo alla rete aziendale.
* **Flusso operativo:** Analisi passiva della postura di sicurezza esterna del fornitore (certificati scaduti, servizi esposti critici, storico incidenti pubblici) per decidere se approvare la partnership o richiedere prima interventi di messa in sicurezza.

---

> ➡️ **Prossimo step:** Nella **Parte 2** di questo laboratorio passeremo dalla teoria alla pratica, testando step-by-step i principali strumenti Open Source su target controllati e pubblici.
