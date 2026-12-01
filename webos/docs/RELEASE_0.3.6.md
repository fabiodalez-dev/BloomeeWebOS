# Bloomee per LG webOS 0.3.6

Tutti gli album di un artista si raggiungono con il telecomando, senza tornare al titolo della fila.

## Cosa cambia

- **«Vedi tutti» in fondo alle file.** Nella pagina di un artista YouTube Music manda solo i primi elementi di ogni fila, per esempio 10 album. Arrivati all'ultimo il cursore si fermava, e l'elenco completo si apriva solo salendo su «Album ›». Ora ogni fila che ha un elenco completo finisce con una card «Vedi tutti»: un'ultima pressione a destra e OK aprono tutte le uscite. Vale per album, singoli, video, artisti simili e brani più famosi.

## Installazione

Scarica `org.bloomee.webos_0.3.6_all.ipk` e installalo con webOS Dev Manager o `ares-install`, come per le versioni precedenti.

## Verifiche

34 test JavaScript e 21 test Python del bridge superati. L'audit del focus da telecomando non trova blocchi in 33 schermate. Provata su una LG 43UN70006LA con webOS 5: nella pagina di Matia Bazar l'elenco completo degli album mostra 34 uscite invece delle 10 della fila.

## Limiti noti

Restano validi i limiti della 0.3.0.

Licenza GPL-2.0; Bloomee originale di HemantKArya.
