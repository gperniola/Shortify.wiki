<h1 align="center">Shortify URL shortener</h1>
<h6 align="center">Creato da Giuseppe Perniola (mat. 542844)</h6>
<h6 align="center">Esame di Progettazione di basi di dati con modelli di nuova generazione (Prof. F. Fumarola)</h6>
<h6 align="center"> Corso di Informatica, Università degli studi di Bari Aldo Moro</h6>

***

### 1. Introduzione
>L'abbreviazione degli URL o abbreviazione degli indirizzi web (in inglese: URL shortening) è una tecnica utilizzata nell'ambito del Web per abbreviare lunghi indirizzi web (URL) in link di pochi caratteri. Questa possibilità è offerta gratuitamente da numerosi servizi web, tra cui i più popolari sono bit.ly, goo.gl, ... , tinyurl.com.
Tali siti convertono i link di partenza in indirizzi che riportano il dominio del servizio, ed una sequenza di caratteri che codifica il link.
*(fonte: [Wikipedia](https://it.wikipedia.org/wiki/Abbreviazione_degli_URL))*

<br><br>
###2. Analisi dei requisiti
**R1. Funzione di redirect:** Se l'utente inserisce un URL abbreviato (es. shortify.com/aa42d) il sistema deve reindirizzare immediatamente l'utente alla pagina associata all'url abbreviato (es. www.google.it).<br>
**R1.1.** Se l'URL abbreviato non è associato ad alcuna pagina allora l'utente deve essere reindirizzato alla pagina principale di Shortify.<br>
**R1.2.** La funzione di redirect deve essere eseguita in tempi estremamente stretti per garantire una navigazione fluida all'utente.

**R2. Funzione di inserimento di un nuovo URL da abbreviare:** L'utente, dalla pagina principale di Shortify, deve poter inserire un URL che il sistema dovrà abbreviare automaticamente e dovrà presentare l'URL abbreviato all'utente.

**R3. Funzione di inserimento di un nuovo URL da abbreviare con un alias personalizzato:** L'utente, dalla pagina principale di Shortify, deve poter inserire un URL da abbreviare e un alias personalizzato da poter usare come URL abbreviato.<br>
**R3.1** All'utente non è concesso inserire profanità come alias.

**R4. Funzione di preview per un URL abbreviato:** L'utente, dalla pagina principale di Shortify, deve poter visualizzare l'URL reale associato ad un URL abbreviato senza essere reindirizzato.

**R5. Funzione di calcolo e visualizzazione di statistiche relative all'URL:** L'utente, dalla pagina principale di Shortify, deve poter visualizzare alcune statistiche relative all'URL come ad esempio: data di creazione dell'URL abbreviato, numero, località e browser utilizzato degli utenti che hanno cliccato sul link, data dell'ultimo click.

**Vincolo1:** Il client deve essere progettato come Single Page Application (SPA). L'interfaccia utente deve risultare semplice, essenziale e intuitiva da utilizzare.

<br><br>
###3. Architettura del sistema e componenti utilizzati
![Architettura e componenti](http://s7.postimg.org/ldnl7mx8r/Architecture.png)
Il sistema è stato costruito seguendo l'architettura three-tiers. Il web client è stato progettato come una Single Page Application scritta in [AngularJS](https://angularjs.org/). L'applicazione è stata montata su un [docker container](https://hub.docker.com/_/nginx/) contenente l'immagine di [NGINX](http://nginx.org/en/). L'application servere le API sono state progettate in Java8 e, per questo, ho utilizzato il framework [Spark](http://sparkjava.com/) per la costruzione di un servizio RESTful. L'application server è stato montato su un [docker container](https://hub.docker.com/_/java/) contenente un immagine di Java8 Ho scelto di utilizzare [Redis](http://redis.io/) come database key-value per la memorizzazione degli URL e delle statistiche, la connessione tra database e application server viene gestita utilizzando [Jedis](https://github.com/xetorthio/jedis). Anche il database è contenuto in un [docker container](https://hub.docker.com/_/redis/). I tre container vengono installati ed eseguiti utilizzando [Docker compose](https://docs.docker.com/compose/).<br><br>
**ATTENZIONE:** Per il client non è possibile conoscere a priori l'indirizzo dell'application server (essendo scritto in AngularJS e quindi eseguito sulla macchina dell'utente che richiede il servizio tramite il proprio browser), quindi, il client è programmato per cercare l'application server su localhost:4567. Per questo motivo, è indispensabile che l'application server sia in esecuzione sulla stessa macchina dell'utente.

<br><br>
###4. Database e modello dei dati
####4.1. Dati da modellare####
**URL originale** (es. *https://www.youtube.com/watch?v=dQw4w9WgXcQ*)<br>
**URL abbreviato** (es. *[http://shortify.com/af43b](https://github.com/GruppoPBDMNG-8/Shortify/wiki#41-dati-da-modellare)*)<br>
**URL con alias personalizzato** (es. *[http://shortify.com/alias](https://github.com/GruppoPBDMNG-8/Shortify/wiki#41-dati-da-modellare)*)<br><br>

Notiamo che un URL abbreviato o un alias può essere associato ad un solo URL originale, quindi possiamo modellare questi tre dati come coppie di stringhe chiave-valore, dove la chiave è rappresentata dall'abbreviazione o dall'alias.<br>
Esempio:<br>
```<af43b,http://www.facebook.com>
    <alias,http://www.google.it>```