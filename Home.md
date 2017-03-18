# 1.	Introduzione
Il Requirement Analysis Document è un tipo di documento utile alla descrizione dei requisiti del sistema in analisi.
## 1.1	Scopo del sistema
TeleTaxi è un sistema che garantisce una migliore allocazione delle corse effettuate dai taxi e una diminuzione dei tempi di risposta alle richieste dei clienti. L’obiettivo del documento è quello di fornire le funzionalità di base relative al sistema TeleTaxi e le estensioni possibili. 

## 1.2	Ambito di applicazione del sistema
Il sistema si prefigge di gestire in modo dinamico una flotta di taxi sulla base della coda delle richieste provenienti dagli utenti. Per chiedere un taxi, il cliente può interagire con TeleTaxi in varie modalità fornendo il punto di partenza della corsa e ottenendo in tempi rapidi e certi il numero di un taxi libero e il tempo stimato d’attesa. Il sistema consente al cliente di richiedere servizi speciali (colli ingombranti, animali, disabili, destinazione extraurbana) che sono gestiti con taxi opportunamente attrezzati.

## 1.3	Funzionalità principali del sistema
### Il sistema è in grado di:
* •	Mettere a disposizione le funzionalità di richiesta taxi mediante alcuni supporti elencati di seguito:
     * o	Chiamata tramite operatore
     * o	Applicazione mobile
     * o	Telegram
     * o	Sito web
* •	Interagire con un sistema GPS per localizzare ogni componente della flotta in qualsiasi istante temporale.
* •	Tenere traccia dello stato di ogni taxi, impostando quest'ultimo automaticamente quando l'automobile raggiunge posizioni rilevanti.
* •	Selezionare i taxi interessati ad una richiesta sulla base dei servizi speciali scelti dall'utente e su una stima temporale effettuata tramite l'analisi dei dati provenienti dai sistemi GPS sui taxi liberi.
* •	Selezionare le automobili potenzialmente interessate e inviare loro la dalla ricezione della domanda presentata dal cliente.
* •	Rispondere alle esigenze del cliente portando a termine la selezione del taxi.
* •	Eliminare la richiesta di disponibilità sia ai taxi selezionati che hanno provveduto ad accettarla ma sono stati scartati per via dell'euristica utilizzata (inviando loro un avviso in merito) sia alle automobili che non hanno risposto in tempo utile.
* •	Impostare automaticamente lo stato “assegnato” del taxi qualora lo stesso abbia accettato tramite la console una richiesta di prenotazione.
* •	Selezionare un taxi nonostante non ve ne sia alcuno disponibile, in base alle informazioni fornite dai sistemi GPS sul tempo di arrivo alla destinazione corrente e sul tempo per raggiungere la posizione del nuovo cliente.
* •	Impostare lo stato del taxi su “libero” qualora l’utente che lo aveva prenotato annulla il ticket di richiesta oppure l’autista decide di eliminare la corsa attraverso il computer di bordo per cause esterne.

## 1.4	Obiettivi e criteri di successo per il progetto
Il successo del sistema dipende dal raggiungimento di determinati obiettivi:
•	La corretta progettazione di un sistema distribuito che garantisca la gestione della concorrenza e della consistenza dei dati in tempo reale.
•	La progettazione di una interfaccia grafica in grado di consentire la corretta fruizione del servizio.
•	La soglia dell’80% di coverage dei casi di test costituisce un requisito minimo per il successo del progetto.
## 1.5	Definizioni, acronimi e abbreviazioni
Bot Telegram: chat automatiche il cui scopo è quello di rispondere alle richieste poste in essere dall’utente facilitando operazioni che senza di essi sarebbero macchinose. Esistono, infatti, bot che su richiesta possono inviare determinate immagini, gif o bot che rintracciano una spedizione inviando notifiche ad ogni suo spostamento.
## 1.6	Riferimenti
