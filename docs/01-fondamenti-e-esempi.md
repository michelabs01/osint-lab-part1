# 01. Fondamenti OSINT ed Esempi Pratici per Tutti

## Dalle origini militari alla Cyber Intelligence moderna
L'**Open Source Intelligence (OSINT)** nasce ben prima di internet: durante la Seconda Guerra Mondiale, i servizi di intelligence scoprirono che oltre l'80% delle informazioni strategiche su movimenti di truppe, produzione industriale ed economia di un Paese poteva essere ricavato semplicemente leggendo giornali locali, ascoltando trasmissioni radio pubbliche e analizzando elenchi telefonici o orari ferroviari.

Con l'avvento del web, dei social network e della digitalizzazione globale, la quantità di tracce lasciate pubblicamente online è esplosa. Oggi l'OSINT non è più un'attività riservata ai governi, ma una disciplina fondamentale per **aziende, analisti di sicurezza, giornalisti investigativi e studi legali**. L'obiettivo resta lo stesso: trasformare il rumore di fondo di milioni di dati pubblici in conoscenza utile per prendere decisioni.

## Il percorso dal Dato grezzo all'Intelligence
Uno degli errori più comuni tra chi si avvicina a questo mondo è confondere la semplice raccolta di dati (il "googlare") con l'intelligence vera e propria. Il valore di un analista sta nel saper collegare i puntini.

* **Il Dato grezzo:** È un frammento isolato, privo di significato autonomo. Può essere un indirizzo IP (`93.184.216.34`), il nome di un amministratore su una visura o una fotografia pubblicata su un profilo aziendale.
* **L'Informazione:** Nasce quando diamo un'etichetta al dato. Scopriamo che quell'IP appartiene a un server web dell'azienda *Alfa Srl* e che quella foto ritrae l'inaugurazione di un nuovo magazzino logistico.
* **L'Intelligence:** È il risultato del ragionamento incrociato che porta a un'azione concreta. Incrociando l'IP con i certificati di sicurezza pubblici e la foto del magazzino, l'analista capisce che *Alfa Srl* ha appena attivato un nuovo portale fornitori su un server obsoleto e vulnerabile: **questa è un'informazione azionabile** che permette al team IT di intervenire prima di subire un attacco.

---

## 💡 Esempi Pratici: L'OSINT nella vita reale (spiegato senza gergo)

Per capire davvero come lavora un analista OSINT senza entrare nei tecnicismi informatici, immaginiamo tre situazioni quotidiane in cui le fonti aperte risolvono un problema concreto.

### 1. Il caso del "Falso Sito della Banca" (Protezione dei clienti)
Immagina una banca regionale con migliaia di correntisti. I truffatori informatici (phisher) non attaccano quasi mai i server blindati della banca: preferiscono ingannare i clienti creando un sito identico a quello vero e inviando SMS falsi (*"Il tuo conto è stato bloccato, clicca qui"*).

Un analista OSINT che lavora per la banca non aspetta che i clienti vengano truffati. Ogni mattina consulta i **registri pubblici mondiali dei nuovi domini internet** (che sono accessibili a chiunque) e i registri pubblici dei certificati di sicurezza HTTPS. Nota che alle 03:00 di notte qualcuno ha registrato il dominio `banca-regionale-verifica[.]com`. Anche se il sito non è ancora attivo, la scelta del nome e il momento della registrazione sono un campanello d'allarme chiarissimo. L'analista segnala il dominio ai provider internazionali e lo fa oscurare **prima ancora che parta il primo SMS truffa**.

### 2. Il caso del "PDF Dimenticato Online" (Fuga involontaria di informazioni)
Un'azienda manifatturiera pubblica nella sezione *News* del proprio sito un comunicato stampa in formato PDF per annunciare un nuovo macchinario. Agli occhi di un normale lettore è un semplice documento di due pagine con il logo aziendale.

Un analista incaricato di verificare la sicurezza dell'azienda scarica quel PDF pubblico e lo esamina con uno strumento di lettura dei **metadati** (una sorta di "carta d'identità invisibile" che i programmi come Word o Adobe inseriscono automaticamente dentro i file). Dai metadati emerge il nome e cognome del dipendente che ha creato il file, il percorso interno delle cartelle del server aziendale (`\\SERVER-UFFICI\Amministrazione\Progetti_2026\...`) e persino il link a una bozza non definitiva rimasta su una cartella web pubblica. Senza aver mai forzato alcuna password, l'analista ha scoperto la struttura interna della rete aziendale e può consigliare all'azienda come "pulire" i documenti prima di pubblicarli.

### 3. Il caso della "Verifica prima della firma" (Due Diligence sui fornitori)
Prima di affidare una commessa da centinaia di migliaia di euro a un nuovo partner commerciale estero, un'azienda vuole essere certa di avere a che fare con una realtà solida e affidabile.

Invece di fidarsi solo della presentazione commerciale inviata dal fornitore, l'analista OSINT ricostruisce la storia digitale dell'azienda: consulta gli archivi storici del web (*Wayback Machine*) per vedere com'era il loro sito tre anni fa, incrocia i nomi dei soci nelle banche dati camerali aperte, verifica su mappe satellitari se l'indirizzo della sede corrisponde davvero a uno stabilimento produttivo o a una semplice casella postale, e cerca articoli di cronaca locale nella lingua del Paese d'origine. Se emerge che la società ha cambiato ragione sociale tre volte in due anni dopo altrettanti contenziosi legali, l'azienda può bloccare l'accordo ed evitare una grave perdita finanziaria.
