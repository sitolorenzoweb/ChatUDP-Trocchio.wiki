# ChatUDP
Trocchio Lorenzo 5^Ci

- Iniziamo dicendo che l' UDP è un protocollo che utilizza datagrams, ossia parti di pacchetti segmentati, che contengono un messaggio, una lunghezza, un IP e una porta: la combinazione tra IP e porta è denominata Socket, ossia una coppia che permette l' identificazione di un Host, dispositivo destinatario, e di una porta logica, porta di accesso che offre un tipo di servizio specifico in base al numero, da 0 a 65535.


- Per creare una chat UDP ho bisogno di due progetti separati: uno per il server e uno per il client, ognuno composto da più classi e ho bisogno di implementare una GUI (JFrame) per ognuno di essi.

# Codice e spiegazione righe principali

## Client
Iniziando dal client, dobbiamo creare inizialmente un DatagramSocket:

`DatagramSocket socketClient = new DatagramSocket();`
***

Dichiariamo anche un buffer, un indirizzo e una porta:

`byte[] buffer;`
`InetAddress indirizzo;`
`int porta;`
***

Dobbiamo poi creare un DatagramPacket con i rispettivi parametri:

`DatagramPacket packetClient = new DatagramPacket(buffer, buffer.length,indirizzo,porta);`
***

Inviamo il datagram:

`socketClient.send(clientPacket);`
***

Creiamo un altro datagram per la risposta:

`DatagramPacket risposta = new DatagramPacket(buf, buf.length);`
***

Lo riceviamo:

`socketClient.recieve(packet);`
***

Questa è la parte principale per il Client.

## Server
Per il server dobbiamo anche creare inizialmente un DatagramSocket:

`DatagramSocket socketServer = new DatagramSocket();`
***

Dichiariamo un buffer:

`byte[] buffer = new byte[8192];`
***

Creiamo un packet per la ricezione:

`DatagramPacket richiesta = new DatagramPacket(buf,buf.length);`
***

Riceviamo la richiesta dal client:

`socketServer.recieve(richiesta);`
***

Dichiariamo un indirizzo e una porta prendendo i valori dal pacchetto ricevuto:

`InetAddress indirizzo = richiesta.getAddress();`
`int porta = richiesta.getPort();`
***
Dobbiamo creare un DatagramPacket di risposta con i rispettivi parametri:

`DatagramPacket packetServer = new DatagramPacket(buffer, buffer.length,indirizzo,porta);`
***

Inviamo il datagram:

`socketClient.send(packetServer);`
***

Creiamo un altro datagram per la risposta:
`DatagramPacket risposta = new DatagramPacket(buf, buf.length);`

Lo riceviamo:

`socketServer.recieve(packet);`
***

Questa è la parte principale per il Server.


## Codice Aggiuntivo
