# KnowledgeBase
La KB scritta in prolog è interrogata attraverso la libreria swi-prolog la quale ci permette di eseguire le query all'interno del java. Questa classe è l'unico punto di comunicazione con la KB.

La classe KnoledgeBase si occupa appunto di effettuare la query all'interno della KB consultata e interpretare i risultati sia per rispote booleane che per dati (stringhe e numeri). Le query possono essere scritte come nell'inteprete o attraverso classi opportune che definiscono atomi o variabili.

Questa classe risulta di elevata importanza dato l'utilizzo massiccio fatto da parte della classe NavigatorUtility, capace di recuperare e organizzare le informazioni acquisite dalla KB e passarle al Navigator.
Anche la classe Car utilizza questa classe per informare la KB della posizione dell'auto dopo lo spostamento effettuato.

Si è fatto utilizzo anche dei metodi di asserzione ed eliminazione di fatti per rendere la KB dinamica.
Per sfruttare la dinamicità del programma è stato necessario definire le procedure in maniera dinamica.