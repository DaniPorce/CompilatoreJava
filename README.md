# CompilatoreJava

Prototipo didattico in Java per le fasi di analisi lessicale e sintattica, costruzione di AST e controllo dei tipi di un piccolo linguaggio imperativo.

## Linguaggio accettato (esempi)

Il progetto riconosce tipi `int` e `float`, variabili, assegnazioni, operazioni aritmetiche (`+`, `-`, `*`, `/`) e `print` su un identificatore. Un esempio presente nella suite è:

```text
float num;
int id = 99/2;
num = 5;
num = id;
num *= id + 5.0;
id /= 5;
print num;
print id;
```

Le istruzioni terminano con `;`. Gli esempi di input sono in `src/test/data`; i test coprono token, scanner, parser e controllo dei tipi.

## Come esplorarlo

Apri la cartella come progetto Java in Eclipse e configura JDK e JUnit 5 per il source folder `src/test`. I test si trovano in `src/test` e sono eseguibili da Eclipse come test JUnit.

## Stato e limiti

Il repository non include `pom.xml`, Gradle wrapper o una classe `main`: non c'è ancora un comando CLI pronto per passare un file arbitrario e ottenere un eseguibile. Alcuni metodi dei visitor/code generator sono incompleti. Questo è quindi un progetto sorgente per studio e test, non un compilatore completo da installare.
