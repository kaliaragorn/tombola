# Tombola in TV

Il tabellone della tombola sulla smart TV, comandato dal telefono. Un solo file HTML: niente app da installare, niente account, niente server da gestire.

**[Apri la tombola](https://kaliaragorn.github.io/tombola/)**

![Il tabellone sulla TV](schermata-tv.png)

## Come si gioca

1. Apri il link qui sopra nel browser della TV: compaiono un QR e un codice di 8 caratteri.
2. Inquadra il QR con il telefono, che diventa il telecomando. In alternativa apri lo stesso link sul telefono e scrivi il codice.
3. Premi **Estrai**.

TV e telefono non devono essere sulla stessa rete: basta che entrambi siano su internet.

<img src="schermata-telefono.png" alt="I comandi sul telefono" width="280">

## Cosa fa

- **Estrazione** dall'app, anche automatica, oppure a mano: se peschi dal sacchetto, tocchi il numero sul tabellone.
- **Smorfia napoletana** per tutti i 90 numeri, con la traduzione italiana. Si può nascondere.
- **Voce** dalla TV o dal telefono, con annuncio componibile, per esempio "47. quattro, sette. Il morto. 47".
- **Premi**: ambo, terna, quaterna, cinquina, tombola e tombolino, con montepremi, quote e vincitori.
- **Controllo delle vincite**: scrivi i numeri chiamati e vedi se sono usciti davvero.
- **Messaggi a tutto schermo**, temi e colori, conto alla rovescia con etichetta, data e ora a scelta.
- **Ripresa**: la partita resta salvata anche se ricarichi la pagina o cade la connessione.

## Come funziona

La pagina aperta sulla TV e quella sul telefono si scambiano messaggi con MQTT su WebSocket, attraverso due server pubblici gratuiti (HiveMQ ed EMQX) usati insieme: ne basta uno attivo.

I messaggi sono cifrati nel browser con AES-GCM, con una chiave ricavata dal codice della stanza. Chi conosce il codice può entrare nella partita, quindi condividilo solo con chi gioca. La partita è salvata nella memoria locale dei browser.

## Usarla dal proprio indirizzo

1. Fai un fork del repository, oppure copia `index.html` in un tuo repository.
2. In **Settings → Pages** pubblica il branch `main`, cartella `/ (root)`.

Va bene qualsiasi hosting statico, purché in **HTTPS**: senza, la cifratura del browser non è disponibile. Non c'è nulla da compilare.

## Limiti noti

- I server MQTT pubblici non offrono garanzie di servizio.
- Alcune smart TV non riescono a usare la sintesi vocale del browser: in quel caso scegli la voce dal telefono.
- Sui browser di TV più vecchie il tabellone potrebbe non apparire bene.
- Per lo schermo intero, la TV può chiedere una conferma con il telecomando.
- La voce legge il napoletano con pronuncia italiana.

## Licenza

Il codice della tombola è distribuito con licenza [MIT](LICENSE).

`index.html` include anche componenti di terzi, che mantengono la propria licenza:

| Componente | Licenza |
|---|---|
| [Eclipse Paho JavaScript Client](https://github.com/eclipse-paho/paho.mqtt.javascript) 1.1.0 | EPL 1.0 / EDL 1.0 |
| [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 | MIT |
| Caratteri Rubik e Alfa Slab One | SIL Open Font License 1.1 |
