L'Exercise Service interagisce con i seguenti gruppi di file: esercizi (sia di refactoring che di quiz), contenuto delle pagine educative, assignment, missioni, badge e levelConfig.

Ciascun gruppo è associato ad una precisa directory, la cui lista è riportata qui sotto:
- `ExerciseDB/RefactoringGame/`: directory contenente gli esercizi di refacotring;
- `ExerciseDB/CheckSmellGame/`: directory contenente gli esercizi di check-smell;
- `ExerciseDB/LearningContent/`: directory per il contenuto delle pagine di apprendimento;
- `/usr/src/app/assets/assignments/`: directory contenente gli assignment;
- `/usr/src/app/assets/missions/`: directory contenente le missioni;
- `/usr/src/app/assets/levelConfig/`: directory contenente il file `levelConfig.json`;
- `/usr/src/app/assets/badges/`: directory contenente i badge in formato `.png`.

## Esercizi di refactoring
Ogni esercizio di refactoring si compone di 3 file:
- `{nomeFile}.java`: file contente la classe Java dell'esercizio;
- `{nomeFile}Test.java`: file contenente la classe di test dell'esercizio;
- `{nomeFile}Config.json`: file di configurazione dell'esercizio.

I 3 file devono essere raggruppati all'interno della stessa directory. Non è necessario che `{nomeFile}` sia identico per entrambi, come non è necessario che la directory che li contiene abbia nome `{nomeFile}`, ma è consigliato seguire questo approccio. 

Il file di configurazione deve essere strutturato come segue:
```json
{
  "exerciseId": string,
  "class_name": string,
  "refactoring_game_configuration": {
    "dependencies": [
      string
    ],
    "refactoring_limit": number,
    "smells_allowed": number,
    "level": number,
    "ignored_smells": [
      string
    ]
  },
  "auto_valutative": boolean
}
```

dove:
- `exerciseId` rappresenta l'identificativo dell'esercizio. Questo deve essere unico all'interno della directory `ExerciseDB/RefactoringGame/`;
- `class_name` rappresenta il nome della classe Java oggetto dell'esercizio e deve essere identica al nome della classe riportata nel file `{nomeFile}.java`;
- `refactoring_game_configuration` contiene la configurazione dell'esercizio;
- `dependencies` rappresenta le dipendenze necessarie al Compiler Service per compilare l'esercizio;
- `refactoring_limit` rappresenta il limite di copertura del codice;
- `smells_allowed` rappresenta il numero massimo di smell ancora presenti nel codice accettabili per considerare superato l'esercizio;
 - `level` rappresenta il livello minimo che l'accout dell'utente deve possedere per poter affrontare l'esercizio;
 - `ignored_smells` rappresenta gli smell ignorati.

## Esercizi di check-game

Ogni esercizio di check-game si compone di 1 solo file:
- `{nomeFile}Config.json`: file di configurazione dell'esercizio.

Non è richiesto che il file di configurazione sia posizionato in una sottodirecotry di `ExerciseDB/CheckSmellGame/`, come non è richiesto che questa abbia nome `{nomeFile}`. Rimane comunque consigliato creare una settodirectory `{nomeFile}` con al suo interno `{nomeFile}Config.json`.

Il file di configurazione deve essere strutturato come segue:
```json
{
  "exerciseId": string,
  "check_game_configuration": {
    "questions": [
      {
        "questionTitle": string,
        "questionCode": string,
        "answers": [
          {
            "answerText": string,
            "isCorrect": boolean
          }
        ]
      }
    ],
    "level": 1
  },
  "auto_valutative": boolean
}
```

dove:
- `exerciseId` rappresenta l'identificativo dell'esercizio. Questo deve essere unico all'interno della directory `ExerciseDB/CheckSmellGame/`;
- `check_game_configuration` contiene la configurazione dell'esercizio. Nello specifico:
- `questions` rappresenta la lista di domande dell'esercizio;
- `questionTitle` rappresenta il titolo della domanda;
- 'questionCode' rappresenta il blocco di codice Java oggetto della domanda;
- `answers` rappresenta la lista di risposte a crocetta per la domanda; 
- `answerText` rappresenta il testo della risposta;
- `isCorrect` rappresenta la correttezza della risposta.
- `level` rappresenta il livello minimo che l'accout dell'utente deve possedere per poter affrontare l'esercizio;

