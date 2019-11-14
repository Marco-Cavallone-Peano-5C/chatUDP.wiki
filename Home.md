# **Teoria sulla chat**
## LATO SERVER
***
Il server rimane sempre in ascolto, come nell'esempio del client e del server; un cambiamento importante è il funzionamento generale del server: un client invia un qualsiasi messaggio e il server si occupa di inoltrarlo a tutti i client connessi in quella stessa chat.
***
## LATO CLIENT
Il client, a differenza del server, riceve modifiche più significative: come il server, anche ora il client rimane sempre in ascolto, nell'eventualità di ricevere pacchetti. Infatti, ora il client dopo che ha ricevuto un qualsiasi pacchetto non chiude subito la connessione, ma resta sempre in attesa.
***
## Tabella Riassuntiva
![ServerUDP](https://i.imgur.com/Aw8h94I.jpg)