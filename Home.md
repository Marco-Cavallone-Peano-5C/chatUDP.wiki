# **Funzionamento Client-Server (TCP)**
## LATO SERVER
***
Il server è un dispositivo che rimane sempre in ascolto, ed ha il compito di ospitare un processo. Il processo ha sempre una porta, questo perchè un server può offrire più di un servizio, quindi ha bisogno di avere un identificativo del servizio, detto appunto porta. In Java per implementare il server si usa la classe _ServerSocket_.
![Server](http://i.imgur.com/t2QYF1c.jpg) 
***
## LATO CLIENT
Il client è un qualsiasi dispositivo che inoltra richieste al server. Il client si identifica in un server grazie al suo indirizzo IP + la porta che corrisponde al servizio desiderato. In Java per implementare il Client si usa la classe _Socket_.
![Server](http://i.imgur.com/X2Damfbg.png)
***
Per garantire il funzionamento tra il client e il server, quest'ultimi devono essere in grado di comunicare secondo _l'architettura client server_.
## Tabella Riassuntiva
![ServerUDP](https://i.imgur.com/Aw8h94I.jpg)