Incompatibilità nota tra il plugin org.openjfx.javafxplugin (v0.1.0) e la Configuration Cache di Gradle (attiva di default o abilitata nel tuo progetto con Gradle 9.x).
In pratica, il plugin di JavaFX cerca di accedere a Task.extensions e al SourceSetContainer durante l'esecuzione del task :app:run, cosa che Gradle blocca quando la Configuration Cache è attiva.

Una delle possibili soluzioni:
Aprire il file gradle.properties nella cartella principale del progetto "org.gradle.configuration-cache=false".
