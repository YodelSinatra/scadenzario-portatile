# Scadenzario portatile

Un registro delle scadenze in un solo file HTML. Si apre con un doppio clic, funziona offline e non invia nulla a nessun server: i dati restano nel tuo browser.

## Funzioni

- Registro di scadenze con mese, causale, importo, data di scadenza, data promemoria ed email dei destinatari
- Evidenziazione automatica: giallo entro 7 giorni, rosso se scaduta
- Promemoria manuale: nel giorno stabilito compare il link "Invia ora" che apre la tua app di posta con messaggio già pronto
- Modifica ed eliminazione delle voci
- Esportazione e importazione dell'archivio in JSON
- Creazione di una copia HTML portatile con le scadenze incorporate

## Come si usa

1. Scarica il file `index.html`
2. Aprilo con un browser (Chrome, Firefox, Edge, Safari)
3. Compila il modulo e premi "Aggiungi"

Nessuna installazione, nessuna dipendenza.

## Dove sono i miei dati?

Nel localStorage del browser che stai usando. Se cambi browser o computer non li ritrovi: usa "Esporta JSON" per fare un backup o "Crea HTML con dati incorporati" per spostarli.

## Privacy

L'app non comunica con nessun server. Attenzione: le copie HTML portatili e i file JSON contengono le email che hai inserito, quindi non pubblicarli online.

## Limiti noti

- Il link di invio compare solo nel giorno esatto del promemoria
- L'invio usa il client di posta predefinito del sistema (mailto)
- I dati sono legati al singolo browser

## Licenza

MIT
