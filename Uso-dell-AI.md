In questo progetto è stata utilizzata l'AI solamente Gemini, per i seguenti scopi:

* Comprendere e approfondire concetti teorici;
* Chiarire errori di compilazione;
* Suggerimenti sulla struttura del codice;
* Revisione e correzione del codice;
* Revisione e correzione del README e della Wiki.

Ogni utilizzo dell'AI è stato utilizzato solamente come supporto e non come sostituto, con una revisione manuale ad ogni utilizzo.


# Concetti appresi:
* Chaining dei costruttori;
* Alcuni concetti per i test JUnit;
* Alcuni comandi git utilizzati.

## Chaining dei costruttori
Il **chaining dei costruttori** (**constructor chaining**) è una tecnica in cui un costruttore chiama un altro costruttore per riutilizzare il codice di inizializzazione ed evitare duplicazioni (Principio DRY: Don't Repeat Yourself).

Possiamo vedere dal seguente esempio come il secondo costruttore richiama il primo costruttore e fornisce i propri parametri così da sfruttare il codice di controllo e di assegnamento già presente nel primo costruttore.

```java
    //Costruttore usato per creare l'istanza di test
    public ClasseEsempio(String nome, int id) {

        if(nome == null) {
            throw new IllegalArgumentException("Il nome non può essere null!");
        }
        if(nome.isBlank()) { // Ritorna True se il nome contiene solo spazi
            throw new IllegalArgumentException("Il nome non può essere vuoto!");
        }
        if (!nome.matches("[a-zA-ZÀ-ÿ\\s]+")) {
            throw new IllegalArgumentException("Il nome può contenere solo lettere e spazi!");
        }

        this.nome = nome;
        this.id = id;
    }

    //Costruttore standard sfrutta il chaining dei costruttori
    public ClasseEsempio(String nome) {
        this(nome,1); // <--- QUI: Chaining
    }
```


## Annotations utili per JUnit

L'utilizzo di una classe "Stub" ovvero segnaposto per testare i metodi di una classe astratta.

```java
class EroeTest {

    private Eroe eroeTest;
    private Livello livello;
    private Attributi attributi;
    private Risorse risorse;

    // Sottoclasse minima solo per testare il contratto di Eroe
    private static class EroeStub extends Eroe {
        EroeStub(String nome) {
            super(nome);
        }

        EroeStub(String nome, Livello livello, Attributi attributi, Risorse risorse) {
            super(nome, livello, attributi, risorse);
        }

        @Override
        public int attacca(){return 0;};

        @Override
        public int bloccaAttacco(){return 0;};

        @Override
        public int riposa(){return 0;};
    }
```


La possibilità di raggruppare più test sullo stesso costruttore usando le annotations @ParameterizedTest e @ValueSource.

```java
        @ParameterizedTest
        @ValueSource(strings = {"Giòcatore", "8iocatore", "Gioca Tore", "Gioc@tore", "", "   "})
        @DisplayName("Se il nome non rispetta il formato genera un'eccezione")
        void creazioneEroeConNomeNonValido(String nomeNonValido) {
            assertThrows(IllegalArgumentException.class, () -> new EroeStub(nomeNonValido));
        }
```
Al posto di:
```java

 @Nested
    @DisplayName("Test del costruttore")
    class CostruttoreEroe {

        @Test
        @DisplayName("Se viene passato un nome null genera un'eccezione")
        public void creazioneEroeConNomeNull() {
            assertThrows(IllegalArgumentException.class, () -> new EroeStub(null));
        }

        @Test
        @DisplayName("Se viene passato un livello null genera un'eccezione")
        public void creazioneEroeConLivelloNull() {
            assertThrows(IllegalArgumentException.class, () -> new EroeStub("Giocatore",null,attributi,risorse));
        }

        @Test
        @DisplayName("Se vengono passati degli attributi null genera un'eccezione")
        public void creazioneEroeConAttributiNull() {
            assertThrows(IllegalArgumentException.class, () -> new EroeStub("Giocatore",livello,null,risorse));
        }

        @Test
        @DisplayName("Se vengono passati delle risorse null genera un'eccezione")
        public void creazioneEroeConRisorseNull() {
            assertThrows(IllegalArgumentException.class, () -> new EroeStub("Giocatore",livello,attributi,null));
        }

        @Test
        @DisplayName("Se viene passato un nome con lettere accentate genera un'eccezione")
        public void creazioneEroeConNomeAccentato() {
            assertThrows(IllegalArgumentException.class, () -> new EroeStub("Giòcatore"));
        }

        @Test
        @DisplayName("Se viene passato un nome che inizia con un numero genera un'eccezione")
        public void creazioneEroeConNomeNumeroIniziale() {
            assertThrows(IllegalArgumentException.class, () -> new EroeStub("8iocatore"));
        }

        @Test
        @DisplayName("Se viene passato un nome che contiene spazi genera un'eccezione")
        public void creazioneEroeConNomeContenenteSpazi() {
            assertThrows(IllegalArgumentException.class, () -> new EroeStub("Gioca Tore"));
        }

        @Test
        @DisplayName("Se viene passato un nome con caratteri speciali genera un'eccezione")
        public void creazioneEroeConNomeCaratteriSpeciali() {
            assertThrows(IllegalArgumentException.class, () -> new EroeStub("Gioc@tore"));
        }

        @Test
        @DisplayName("Se viene passato un nome con stringa vuota genera un'eccezione")
        public void creazioneEroeConNomeStringaVuota() {
            assertThrows(IllegalArgumentException.class, () -> new EroeStub(""));
        }

        @Test
        @DisplayName("Se viene passato un nome con solo spazi genera un'eccezione")
        public void creazioneEroeConNomeSoloSpazi() {
            assertThrows(IllegalArgumentException.class, () -> new EroeStub("   "));
        }
    }

```













## Comandi git

### git commit --amend
Il comando *`git commit --amend -m "Nuovo messaggio corretto"`* serve a modificare l'ultimo commit effettuato.

Git non "apre e ritocca" davvero il vecchio commit: ne crea uno completamente nuovo (con un nuovo hash/codice identificativo) che combina il contenuto dell'ultimo commit con le nuove modifiche che hai messo nell'area di staging (git add), e sostituisce il vecchio commit nella cronologia del tuo branch.

Lavora solo sull'ultimo commit (HEAD): non può modificare commit più vecchi (per quelli serve git rebase -i).

Attenzione ai commit già pushati: proprio perché sostituisce B con B' (due hash diversi), se avevi già fatto git push su un branch remoto, il push normale fallirà e dovrai usare git push --force-with-lease. È perfetto per sistemare errori sui propri branch o prima di condividere il lavoro, ma va evitato su branch usati contemporaneamente da più persone.

### git push --force-with-lease 
Il comando *`git push --force-with-lease`* è la versione sicura di git push --force: sovrascrive la cronologia del branch remoto, ma solo se nessuno ha modificato quel branch nel frattempo.

### git pull --rebase origin main
Il comando *`git pull --rebase origin main`* dice a Git di scaricare prima le novità da GitHub senza toccare i tuoi file (git fetch), trovare l'ultimo commit che il tuo PC e il repository remoto hanno in comune e mette temporaneamente da parte i tuoi commit locali.
A quel punto aggiorna il tuo branch locale per renderlo identico a quello su GitHub e, infine, riapplica i tuoi commit uno dopo l'altro in cima alla nuova versione: se le modifiche riguardano righe o file diversi, ottieni una cronologia lineare e pulita pronta per il git push; se invece hai modificato le stesse righe di uno stesso file, Git si mette in pausa per farti risolvere manualmente il conflitto prima di proseguire.




