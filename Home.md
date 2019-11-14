# ChatUDP
Trocchio Lorenzo 5^Ci

- Iniziamo dicendo che l' UDP è un protocollo che utilizza datagrams, ossia pezzi di pacchetti segmentati, che contengono un messaggio, una lunghezza, un IP e una porta: la combinazione tra IP e porta è denominata Socket, una coppia che permette l' identificazione di un Host, dispositivo destinatario, e di una porta logica, parte informatica che offre un tipo di servizio specifico in base il numero, da 0 a 65535.


- Per creare una chat UDP ho bisogno di due progetti separati: uno per il server e uno per il client, ognuno composto da 2 o più classi e ho bisogno di implementare una GUI per ognuno di essi.

# Codice

## Client
Iniziando dal client, dobbiamo creare inizialmente un DatagramSocket:

`DatagramSocket clientSocket = new DatagramSocket();`

Dobbiamo poi creare un DatagramPacket:

`DatagramPacket clientPacket = new DatagramPacket();`


