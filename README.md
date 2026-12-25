# Tempio DIB — prototipo web

Questo repository contiene due prototipi di interfaccia chat in italiano, basati su HTML, CSS e JavaScript. **Non è una versione pronta per la produzione.**

## Contenuto

| File | Funzione rilevata |
| --- | --- |
| `index.html` | Interfaccia di chat testuale con Nea. |
| `chat.js` | Tentativo di integrazione con l'API di chat e sintesi vocale del browser. |
| `config.js` | Configurazione del prototipo. |
| `style.css` | Stile dell'interfaccia. |
| `tempio_chat_voce_DIB.html` | Demo autonoma: simula una risposta testuale e usa la sintesi vocale del browser; non richiama un modello AI. |
| `.github/workflows/azure-webapps-node.yml` | Modello di workflow Azure da configurare e verificare. |
| `deno.yml` | Configurazione di esempio per lint e test; non si trova in `.github/workflows/`. |

## Stato e verifiche necessarie

- `index.html` punta alle cartelle `css/` e `js/`, ma i file corrispondenti sono nella radice; l'avvio della chat non è quindi documentato come funzionante.
- La demo autonoma può essere ispezionata nel browser, ma la sintesi vocale dipende da browser, dispositivo e voci disponibili.
- L'integrazione API non va pubblicata così com'è: le credenziali devono risiedere sul server e il testo non fidato deve essere inserito nel DOM come testo, non come HTML.
- Il workflow Azure è un modello con un nome app segnaposto e comandi npm; manca un manifest `package.json` nella radice. La distribuzione non è stata verificata.
- La policy in [SECURITY.md](SECURITY.md) è ancora un modello; nessun livello di supporto è attestato.

Nessun test di esecuzione, chiamata API o deploy è stato effettuato per questa documentazione.

## English summary

Italian-language web chat prototypes. The standalone voice demo is a local simulated response, not an AI integration. The main entry point currently has missing asset paths, and its browser-side credentials and unsafe HTML rendering require correction before deployment. No runtime tests have been performed.
