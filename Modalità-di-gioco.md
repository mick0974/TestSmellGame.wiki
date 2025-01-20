Attualmente, TestSmellGame prevede 3 modalità di gioco:
- Gioco libero, dove un utente può esercitarsi nel risolvere esercizi di tipo refactoring e check-smell scegliendo tra quelli resi disponibili, potendoli risolvere qunte volte vuole;
- Assignment/esperimenti, dove un utente ha un tempo massimo entro il quale completare gli esercizi di refacotoring e/o check-smell assegnati, con la possibilità di risolverli uan sola volta. Una volta che l'esercizio sarà stato consegnato, l'utente non potrà può accedervi;
- Missioni, dove un utente può cimentarsi nel risolvere una serie di esercizi, uno dopo l'altro, intervallati (se previsto) da contenuto educativo. Per accedere allo step successivo l'utente deve aver completato con successo lo step corrente. L'utente può ritentare qualsiasi step della missione indefinitamente finchè non riesce a superarlo. Una volta superato non potrà tornare indietro. Una volta che la missiona sarà stata completata, l'utente non potrà più accedervi.

## Calcolo di punteggi e punti esperienza
Un esercizio di refactoring è considerato come completato con successo se il numero di test smell rimanenti nella classe di test è minore o uguale al numero di smell consentiti (proprietà `smells_allowed`) e la code coverage del test rifattorizzato è pari a quella del test originale (meno un possibile scarto pari alla proprietà `refactoring_limit). Verificata questa condizione, all'utente verrà assegnato un punteggio pari a:

$$ Punteggio = smell\\_ammessi - smell\\_rimasti $$

Questo punteggio concorrerà a determinare la sua classifica per la modalità "refactoring" e per il singolo esercizio che ha completato. Riceverà inoltre un pari numero punti esperienza. Se dovesse nuovamente completare con successo l'esercizio, punteggio e punti esperienza verranno incrementati della differenza tra il punteggio ottenuto e quello precedente. 

Un eserizio di check-smell è considerato come completato con successo se il punteggio ottenuto è pari o superione al campo `answerPercentage` del file `levelConfig.json`. Il punteggio assegnato alla soluzione è calcolato come segue:

$$ Punteggio = \frac{\sum{risposte\\_corrette} - 0.5 \cdot \sum{risposte\\_errate}}{totale_risposte\\_corrette} \cdot 100 $$

Il completamento con successo di un esercizio farà ottenere all'utente 1 punto esperienza e incrementerà dello stesso valore il suo punteggio relativo alla classifica "check-game". Se dovesse nuovamente completare con successo l'esercizio, non otterrà alcun nuovo punto.

Una missione è considerata completata (con successo) quando l'utente ha completato con successo tutti i suoi step. Il punteggio assegnato alla soluzione è calcolato come segue: 

$$ Punteggio = \sum{step\\_refactoring} + \sum{step\\_check-smell} $$

Questo punteggio concorrerà a determinare la sua classifica per la modalità "missions". Inoltre, al termine di una missione, sbloccherà il badge associato, visibile nella sua pagina utente. 

## Punti esperienza e livello utente
Al raggiungimento di un certo numero di punti esperienza, l'utente salirà di livello, sbloccando nuovi esercizio di difficontà via via crescente. 