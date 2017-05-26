Nella seguente _`Wait`_ si possono trovare i concetti relativi al necessario per svolgere l'esercizio 3 riguardo il problema dei _filosofi a cena_ e la loro implementazione nel codice che si può trovare all'indirizzo:                                                     
 https://github.com/Prof-Matteo-Palitto-JCMaxwell/MultiThreading/blob/master/FilosofiACena.java
## WAIT
Il metodo **_`Wait`_** ha 3 variabili:
1. La prima variante fa aspettare il thread per un tempo indefinito fino a che non viene chiamato il metodo _`Notify`_ oppure _`NotifyALL`_ per permettere al thread di sveglarsi.
2. Le altre due varianti mettono il thread in uno stato di _`Wait`_ per un tempo definito prima di essere svegliato.

Nel codice il metodo _`Wait`_ è stato utilizzato nella funzione _`aspettaFORCHETTE()`_ in cui facevamo si che i Filosofi aspettassero che uno degli altri Filosofi avesse finito di mangiare per poter utilizzare le forchette:

![Immagine del codice](http://i.imgur.com/g0hxVY1.png)

## NOTIFY
Il metodo **_`Notify`_** sveglia solo un thread in stato di _`Wait`_ e ne inizia l'esecuzione.
Se sono presenti più Thread in stato di _`Wait`_, questo metodo ne sveglierà solo uno. La scelta del thread da svegliare differisce da OS ad OS, in quanto hanno diverse implementazioni della gestione dei Thread.

## NOTIFYALL
Il medoto **_`NotifyALL`_** sveglia tutti i thread in stato di _`Wait`_, in ogni caso la scelta di quale Thread viene avviato prima dipende sempre dalla gestione dell'OS.

Nel codice, il metodo _`NotifyALL`_ è stato utilizzato nella funzione _`posaFORCHETTE()`_ in cui viene notificato a tutti i Filosofi in attesa che si sono liberate delle forchette:

![Immagine del codice](http://i.imgur.com/G1Qiel4.png)
## ENUM
In java, **_`Enum`_** è un tipo di dato che contiene un set di costanti. Può essere usato ad esempio per i giorni della settimana, per le direzioni, per un elenco di materie etc. Le costanti degli _`Enum`_ sono inizializzate come _`static`_ e _`final`_ e sono disponibili dalla versione 1.5 del JDK (JavaSE Development Kit).

Nel codice i dati di tipo _`Enum`_ sono stati utilizzati per definire quello che i Filosofi possono fare:

![Immagine del codice](http://i.imgur.com/3qXOSRR.png)
                                                                  