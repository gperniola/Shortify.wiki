<h1 align="center">Shortify URL shortener</h1>
<h6 align="center">Creato da Giuseppe Perniola (mat. 542844)</h6>
<h6 align="center">Esame di Progettazione di basi di dati con modelli di nuova generazione</h6>

***

## Documentazione

### 1. Introduzione
>L'abbreviazione degli URL o abbreviazione degli indirizzi web (in inglese: URL shortening) è una tecnica utilizzata nell'ambito del Web per abbreviare lunghi indirizzi web (URL) in link di pochi caratteri. Questa possibilità è offerta gratuitamente da numerosi servizi web, tra cui i più popolari sono bit.ly, goo.gl, ... , tinyurl.com.
Tali siti convertono i link di partenza in indirizzi che riportano il dominio del servizio, ed una sequenza di caratteri che codifica il link.
*(fonte: [Wikipedia](https://it.wikipedia.org/wiki/Abbreviazione_degli_URL))*

<br><br>
###2. Analisi dei requisiti
**R1. Funzione di redirect:** Se l'utente inserisce un URL abbreviato (es. shortify.com/aa42d) il sistema deve reindirizzare immediatamente l'utente alla pagina associata all'url abbreviato (es. www.google.it).<br>
**R1.1.** Se l'URL abbreviato non è associato ad alcuna pagina allora l'utente deve essere reindirizzato alla pagina principale di Shortify.
**R1.2.** La funzione di redirect deve essere eseguita in tempi estremamente stretti per garantire una navigazione fluida all'utente.

**R2. Funzione di inserimento di un nuovo URL da abbreviare:** L'utente, dalla pagina principale di Shortify, deve poter inserire un URL che il sistema dovrà abbreviare automaticamente e dovrà presentare l'URL abbreviato all'utente.

**R3. Funzione di inserimento di un nuovo URL da abbreviare con un alias personalizzato:** L'utente, dalla pagina principale di Shortify, deve poter inserire un URL da abbreviare e un alias personalizzato da poter usare come URL abbreviato.<br>
**R3.1** All'utente non è concesso inserire profanità come alias.

**R4. Funzione di preview per un URL abbreviato:** L'utente, dalla pagina principale di Shortify, deve poter visualizzare l'URL reale associato ad un URL abbreviato senza essere reindirizzato.

**R5. Funzione di calcolo e visualizzazione di statistiche relative all'URL:** L'utente, dalla pagina principale di Shortify, deve poter visualizzare alcune statistiche relative all'URL come ad esempio: data di creazione dell'URL abbreviato, numero, località e browser utilizzato degli utenti che hanno cliccato sul link, data dell'ultimo click.

**Vincolo1:** Il client deve essere progettato come Single Page Application (SPA). L'interfaccia utente deve risultare semplice, essenziale e intuitiva da utilizzare