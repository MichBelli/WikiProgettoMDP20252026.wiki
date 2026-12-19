In questo progetto è stata utilizzata l'AI, in particolare Gemini, per i seguenti scopi:

* Comprendere e approfondire concetti teorici;
* Chiarire errori di compilazione;
* Suggerimenti sulla struttura del codice;
* Revisione e correzione del codice,
* Revisione e correzione del README e della Wiki.

Concetti appresi:
* Chaining dei costruttori
* 

### Chaining dei costruttori
Il **chaining dei costruttori** (**constructor chaining**) è una tecnica in cui un costruttore chiama un altro costruttore per riutilizzare il codice di inizializzazione ed evitare duplicazioni (Principio DRY: Don't Repeat Yourself).

In pratica come possiamo vedere dal seguente esempio il secondo costruttore Eroe chiama il primo costruttore e fornisce i propri parametri così da sfruttare il codice di controllo e di assegnamento già presente nel primo costruttore.

```java
    //Costruttore usato per creare l'istanza di test
    public Eroe(String nome, Livello livello, Attributi attributi) {

        if(nome == null) {
            throw new IllegalArgumentException("Il nome dell'eroe non può essere null!");
        }
        if(nome.isBlank()) { // Ritorna True se il nome contiene solo spazi
            throw new IllegalArgumentException("Il nome dell'eroe non può essere vuoto!");
        }
        if (!nome.matches("[a-zA-ZÀ-ÿ\\s]+")) {
            throw new IllegalArgumentException("Il nome può contenere solo lettere e spazi!");
        }

        if(livello == null) {
            throw new IllegalArgumentException("Il livello non può essere null!");
        }

        if(attributi == null) {
            throw new IllegalArgumentException("Gli attributi non possono essere null!");
        }

        this.nome = nome;
        this.livello = livello;
        this.attributi = attributi;
    }

    //Costruttore standard sfrutta il chaining dei costruttori
    public Eroe(String nome) {
        this(nome, new Livello(), new Attributi()); // <--- QUI: Chaining
    }
```