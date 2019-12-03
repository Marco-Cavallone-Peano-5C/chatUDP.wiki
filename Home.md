# **Funzionamento Client-Server**
## LATO SERVER
***
Il server è un dispositivo che rimane sempre in ascolto, ed ha il compito di ospitare un processo. Il processo ha sempre una porta, questo perchè un server può offrire più di un servizio, quindi ha bisogno di avere un identificativo del servizio, detto appunto porta. In Java per implementare il server si usa la classe _ServerSocket_.
![Server](http://i.imgur.com/t2QYF1c.jpg) 
***
## LATO CLIENT
Il client è un qualsiasi dispositivo che inoltra richieste al server. Il client si identifica in un server grazie al suo indirizzo IP + la porta che corrisponde al servizio desiderato. In Java per implementare il Client si usa la classe _Socket_.
![Server](http://i.imgur.com/X2Damfbg.png)
***
## Architettura Client-Server
Per garantire il funzionamento tra il client e il server, quest'ultimi devono avere un modello chiamato _Architettura Client-Server_. Nella vita quotidiana questo avviene molte volte: infatti, reti locali aziendali (LAN), la rete Internet, i sistemi informatici e i sistemi operativi sono organizzati sotto forma di una tipica architettura client-server per la fruizione dei rispettivi servizi.
![Client-Server](http://i.imgur.com/fSqYSjI.png)
***
## Protocollo TCP
Per implementare l'Architettura Client-Server (TCP) in java, esiste una libreria chiamata _java.net_ che consente l'utilizzo di diversi oggetti, come _java.net.Socket_ e _java.net.ServerSocket_.

_java.net.Socket_ viene implementato in java per costruire una classe che simula un client. Il costruttore è composto da indirizzo IP + porta.

Ecco un esempio:

![ServerUDP](http://i.imgur.com/5VrED98.png)

_java.net.ServerSocket_ viene implementato in java per costruire una classe che simula un server. Il costruttore è composto solamente dalla porta. 

Ecco un esempio:

![ServerUDP](http://i.imgur.com/8psfLlj.png)
## Protocollo UDP
Per garantire la comunicazione tra un client e server si può anche fare uso del protocollo UDP. L'utilizzo del protocollo UDP è implementato diversamente in java rispetto al protocollo TCP. La libreria è sempre la stessa, ovvero _java.net_, ma ha degli oggetti diversi (_java.net.datagramPacket_, _java.net.datagramSocket_).

La **chatUDP** è basata sul protocollo UDP, un protocollo a livello di trasporto che garantisce comunicazioni a bassa latenza (ideali per videochat, ad esempio), a discapito dell'affidabilità dei dati. Non esiste, infatti, controllo di flusso (ordinamento dei datagrammi e controllo degli errori).

Ci sono diversi step per creare una connessione UDP:

### 1. **Creazione dei socket**

Il client e il server creano i loro rispettivi socket, e il server lo pone in ascolto su una porta. Il socket del server, stavolta, non ha bisogno di una coda, in quanto i dati in entrata e in uscita non devono essere circoscritti all'interno di una connessione, quindi la comunicazione con diversi client si svolge sulla stessa interfaccia.

### 2. **Invio dei dati**

Il client invia direttamente i datagrammi al server. Anche in questo caso vale quanto detto in precedenza riguardo i numeri di porta.

### 3. **Risposta del server**

Il server manda al client un eventuale risposta. La comunicazione è quindi, costituita da un loop che dura finchè ci sono dati da inviare e, ovviamente, finchè gli host sono raggiungibili.

***
# DatagramSocket

Il _DatagramSocket_, come citato in precedenza, ci permette di usare una connessione "Connection-less" per mandare e ricevere pachetti. In Java, ciò si traduce usando l'oggetto _DatagramSocket_, che si implementa in questa maniera:

`DatagramSocket socket = new DatagramSocket(5555);`

In questa maniera viene creato un socket ad una porta prestabilita (5555), perchè è stata passata come parametro.

Posso inoltre generare una porta casuale in questo seguente modo: 

`DatagramSocket socket = new DatagramSocket();`

Lasciando il costruttore vuoto, il sistema operativo si occuperà automaticamente di assegnare la porta casusale, come già detto in precedenza.

***
# DatagramPacket

Il _DatagramPacket_, come citato precedentemente, permette di creare pacchetti da inviare/ricevere tramite un _DatagramSocket_. Un _DatagramPacket_ contiene un buffer di byte(contenente i dati), l'InetAddress (l'indirizzo IP) e la porta del mittente/destinatario.

`byte[] buffer = new byte[100];`

Creo prima un buffer di dimensione pari a 100 byte.

`DatagramPacket packet = new DatagramPacket(buffer, buffer.length);`

Creo un pacchetto capace di ricevere.

***
# **Funzionamento della chatUDP**

A differenza dell'architettura client-server, il client riceve modifiche più sostanziali. Infatti il ClientEcho dopo l'invio del messaggio non rimaneva più in ascolto mentre il Client della Chat rimane sempre in ascolto anche se non invia nulla perché può ricevere altri messaggi da diversi client connessi. Partendo dal progetto fornito dal professore, ho aggiunto nel client una stringa contenente l'username.

![UsernameChatUDP](http://i.imgur.com/bwlfpXT.png)

Successivamente ho creato una interfaccia grafica che va a sostituire la console dell'IDE.

![UsernameGUI](http://i.imgur.com/2qKS858.png)



## Tabella Riassuntiva Funzionamento
![ServerUDP](https://i.imgur.com/Aw8h94I.jpg)