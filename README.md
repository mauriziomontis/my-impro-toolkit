# Improv Toolkit - Progressive Web App

## 🎭 Cos'è

Una Progressive Web App per improvvisazione teatrale con tecniche creative, esercizi pratici e un generatore casuale di suggerimenti.

## 📱 Come Installare sul Telefono

### Android (Chrome/Edge/Firefox)

1. **Apri il file `index.html` nel browser del telefono**
   - Puoi caricare i file su un servizio di hosting gratuito (vedi sotto)
   - Oppure usa un server locale se hai accesso al computer

2. **Installa l'app:**
   - Chrome/Edge: Clicca sul menu (⋮) → "Installa app" o "Aggiungi a schermata Home"
   - Firefox: Clicca sul menu (⋮) → "Installa"
   - Apparirà un banner in basso con il pulsante "Installa"

3. **L'icona apparirà nella home screen** e l'app funzionerà come un'app nativa!

### iOS (Safari)

1. Apri il file `index.html` in Safari

2. Tocca il pulsante di condivisione (quadrato con freccia)

3. Scorri e seleziona "Aggiungi a schermata Home"

4. Conferma il nome e tocca "Aggiungi"

## 🌐 Hosting Gratuito (Opzioni Facili)

Per usare la PWA sul telefono, devi hostare i file online. Ecco alcune opzioni gratuite:

### Opzione 1: GitHub Pages (Consigliata)
1. Crea un account su github.com
2. Crea un nuovo repository pubblico
3. Carica tutti i file della cartella `improv-pwa`
4. Vai su Settings → Pages → seleziona "main branch"
5. L'URL sarà: `https://tuo-username.github.io/nome-repository`

### Opzione 2: Netlify Drop
1. Vai su netlify.com
2. Trascina l'intera cartella `improv-pwa` nella pagina
3. Ottieni un URL istantaneo tipo `https://random-name.netlify.app`

### Opzione 3: Vercel
1. Vai su vercel.com
2. Crea un account
3. Importa il progetto o trascina la cartella
4. Deploy automatico!

### Opzione 4: Server Locale (Solo per Test)
```bash
# Se hai Python installato sul computer:
cd improv-pwa
python3 -m http.server 8000

# Poi apri sul telefono (stessa rete WiFi):
# http://indirizzo-ip-computer:8000
```

## ✨ Caratteristiche

- ✅ Funziona offline dopo la prima visita
- ✅ Installabile come app nativa
- ✅ 6 categorie di tecniche (40+ tecniche totali)
- ✅ Generatore casuale per suggerimenti veloci
- ✅ Design mobile-first ottimizzato
- ✅ Nessuna registrazione richiesta
- ✅ Completamente gratuita

## 📂 Struttura File

```
improv-pwa/
├── index.html          # App principale
├── manifest.json       # Configurazione PWA
├── service-worker.js   # Cache e funzionalità offline
├── icon-192.png        # Icona piccola
├── icon-512.png        # Icona grande
└── README.md          # Questo file
```

## 🎯 Categorie Incluse

1. **Rompere gli Schemi** - Tecniche per uscire dai pattern abituali
2. **Personaggi Alternativi** - Nuovi modi di costruire personaggi
3. **Modi di Interagire** - Approcci diversi con i partner
4. **Approcci ai Game** - Strategie per i game strutturati
5. **Esplorare le Emozioni** - Emozioni sottili e complesse
6. **Ascolto & Generosità** - Make your partner look good

## 🔧 Risoluzione Problemi

**L'app non si installa:**
- Assicurati di usare HTTPS (non HTTP)
- Prova a ricaricare la pagina
- Controlla che il browser supporti PWA (Chrome/Edge/Safari)

**L'app non funziona offline:**
- Visita l'app online almeno una volta
- Controlla che il service worker sia registrato (console del browser)

**Le icone non appaiono:**
- Verifica che `icon-192.png` e `icon-512.png` siano nella stessa cartella
- Ricarica la cache del browser

## 📝 Note

- **Privacy:** Tutto funziona localmente, nessun dato viene inviato online
- **Aggiornamenti:** Per aggiornare l'app, cambia il numero di versione in `service-worker.js` (riga 1)
- **Personalizzazione:** Puoi modificare colori e contenuti direttamente in `index.html`

## 🎉 Buon Improv!

Usa il generatore casuale prima di ogni sessione per provare una nuova tecnica!
